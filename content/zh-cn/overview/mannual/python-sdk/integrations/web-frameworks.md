---
description: "在 FastAPI、Starlette、Litestar 等 ASGI 应用中调用 Dubbo 服务。"
linkTitle: Web 框架
title: Web 框架
type: docs
weight: 1
---

Web 框架擅长通过 HTTP 为浏览器和 App 提供接口，而它们需要的数据往往来自后端的多个服务。两者可以分工：Web 框架负责 HTTP 接口和登录；Dubbo 负责对服务的调用，包括服务发现、负载均衡、超时和重试：

![浏览器通过 HTTP 访问 Web 应用，应用内的 Dubbo 消费者调用用户服务和推荐服务。](/imgs/python/zh-cn/fastapi.svg)

Python 的异步 Web 框架大多遵循 [ASGI](https://asgi.readthedocs.io/)，它是框架与运行框架的服务器（例如 Uvicorn）之间的标准接口。ASGI 也规定了启动和停止的过程，称为 lifespan。因此，Dubbo 与这些框架的连接点都相同：

| Web 框架中的位置 | 用来 |
|---|---|
| [lifespan](#call) | 启动和停止 Dubbo |
| 接口 | [调用服务](#call)，并[组合多个服务的结果](#combine) |
| [中间件](#identity) | 把登录用户和追踪 ID 告诉服务 |
| [异常处理器](#errors) | 把失败的调用转换为 HTTP 响应 |

下面以 FastAPI 为例，其他框架参见[其他 Web 框架](#others)。

## 在接口中调用服务 {#call}

在 lifespan 中运行 Dubbo，然后在接口中调用服务：

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from dubbo import Dubbo
from dubbo.config import ApplicationConfig
from fastapi import FastAPI

from shop import REGISTRIES, User, Users

# 只创建一次，由所有请求共用
dubbo_app = Dubbo(application=ApplicationConfig(name="shop-gateway"), registries=REGISTRIES)
users = dubbo_app.refer(Users)


# FastAPI 在服务器启动和停止时执行这里
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    # Dubbo 在第一个请求之前启动，在最后一个请求之后停止
    async with dubbo_app:
        yield


app = FastAPI(lifespan=lifespan)


@app.get("/users/{user_id}")
async def get_user(user_id: int) -> User:
    # 普通的 Dubbo 调用
    return await users.get_user(user_id)
```

`Dubbo` 对象属于整个进程，而不属于某个请求。启动它需要连接注册中心和提供者，花费的时间远远超过一次调用。启动之后，所有请求共用它的连接，并且可以同时发起调用。

接口要写成 `async def`，因为调用在事件循环中执行。如果服务由 `.proto` 文件定义，它的方法返回 Protobuf 消息，FastAPI 无法把它转换为 JSON。请返回你自己的类型，或者用 `google.protobuf.json_format.MessageToDict()` 转换成字典。

如果服务器启动了多个工作进程，每个进程都有自己的 `Dubbo` 对象，在注册中心中也是各自独立的消费者。

## 组合多个服务的结果 {#combine}

一个页面往往需要来自多个服务的数据。依次调用时，各个服务的耗时会累加；同时调用时，总时间只取决于其中最慢的一个。

页面各部分的重要程度也不相同：没有用户信息，页面就无法展示；没有推荐内容，页面仍然可用。这种区别可以通过每个引用的配置来表达：

```python
import asyncio

from dubbo.config import ReferenceConfig

from shop import Recommendations

# 没有推荐内容，页面仍然可用：调用失败时返回 None 而不是报错，启动时也不要求它可用
recommendations = dubbo_app.refer(Recommendations, config=ReferenceConfig(cluster="failsafe", check=False))


@app.get("/home/{user_id}")
async def home(user_id: int) -> dict[str, object]:
    # 两个调用同时执行
    user, items = await asyncio.gather(
        users.get_user(user_id),
        recommendations.for_user(user_id),
    )
    return {"user": user, "recommendations": items or []}
```

再为各个服务设置超时时间，缓慢的服务就不会拖住整个页面。更多内容参见[错误、超时与重试](../../tutorial/errors-and-timeouts/)和[集群容错](../../tutorial/traffic-management/#cluster)。

## 传递登录用户 {#identity}

Web 应用知道当前登录的是谁，它背后的服务同样需要知道，例如用来检查权限。在中间件中设置一次，就不必在每次调用时传递：

```python
import uuid
from collections.abc import Awaitable, Callable

import dubbo
from fastapi import Request, Response


@app.middleware("http")
async def identify(request: Request, call_next: Callable[[Request], Awaitable[Response]]) -> Response:
    # 用于在每个服务中找到这个请求的日志
    attachments = {"trace-id": uuid.uuid4().hex}
    # 你自己的函数，负责校验会话或访问令牌，并返回用户 ID
    if user := signed_in_user(request):
        attachments["user"] = user
    # 为这个请求发起的所有 Dubbo 调用都会携带它们
    with dubbo.outgoing(attachments):
        return await call_next(request)
```

服务通过 [`dubbo.incoming()`](../../tutorial/context/#read) 读取它，其中 Python 服务还会自动传递给自己调用的其他服务。用户信息应当来自校验过的登录状态，而不能来自浏览器可以随意设置的请求头，因为服务会相信你的应用所说的内容。

## 把调用失败转换为 HTTP 响应 {#errors}

Dubbo 调用失败时会抛出 `RpcError`，FastAPI 默认会返回 500，客户端因此无法区分是 ID 有误，还是服务不可用。可以统一为所有接口转换状态码：

```python
from dubbo import RpcError, Status
from fastapi import Request
from fastapi.responses import JSONResponse

# Dubbo 调用失败时，应该返回哪个 HTTP 状态码
HTTP_STATUSES = {
    Status.INVALID_ARGUMENT: 400,
    Status.UNAUTHENTICATED: 401,
    Status.PERMISSION_DENIED: 403,
    Status.NOT_FOUND: 404,
    Status.ALREADY_EXISTS: 409,
    Status.FAILED_PRECONDITION: 409,
    Status.RESOURCE_EXHAUSTED: 429,
    Status.UNAVAILABLE: 503,
    Status.DEADLINE_EXCEEDED: 504,
}


@app.exception_handler(RpcError)
async def rpc_error(request: Request, error: RpcError) -> JSONResponse:
    if error.status in HTTP_STATUSES:
        return JSONResponse({"detail": error.message}, status_code=HTTP_STATUSES[error.status])
    # 其他错误的消息可能包含内部细节，因此不返回给浏览器
    return JSONResponse({"detail": "The service failed"}, status_code=502)
```

这样的对应关系能让客户端知道下一步可以做什么：收到 4xx 时修正请求，收到 503 和 504 时稍后重试。服务自身出错时返回 502，因为 Web 应用本身是正常的。

## 其他 Web 框架 {#others}

调用、附加参数和错误的处理方式在各个框架中都相同，不同的只是在哪里放置随框架启动和停止的代码：

{{< tabpane text=true persist=disabled >}}
{{% tab header="Starlette" %}}
```python
@asynccontextmanager
async def lifespan(app: Starlette) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


app = Starlette(routes=routes, lifespan=lifespan)
```
{{% /tab %}}
{{% tab header="Litestar" %}}
```python
@asynccontextmanager
async def lifespan(app: Litestar) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


# 这里是列表，因为 Litestar 支持多个 lifespan
app = Litestar(route_handlers, lifespan=[lifespan])
```
{{% /tab %}}
{{% tab header="Quart" %}}
```python
app = Quart(__name__)


@app.while_serving
async def run_dubbo() -> AsyncIterator[None]:
    async with dubbo_app:
        yield
```
{{% /tab %}}
{{% tab header="aiohttp" %}}
```python
# aiohttp 使用自己的服务器而不是 ASGI，但有同样的机制
async def run_dubbo(app: web.Application) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


app = web.Application()
app.cleanup_ctx.append(run_dubbo)
```
{{% /tab %}}
{{< /tabpane >}}

如果你使用的框架不在其中，可以查看它的文档在哪里打开数据库连接池，Dubbo 也应该放在那里。

## 不使用 Web 框架提供 HTTP 接口 {#without}

如果你的接口只是把请求转发给服务，中间可能并不需要 Web 应用，Dubbo 自身就可以[通过 HTTP 提供这些方法](../../tutorial/http/)：

| 你需要 | 使用 |
|---|---|
| 用 JSON 访问服务的方法，并提供 OpenAPI 文档 | [只用 Dubbo](../../tutorial/http/) |
| 页面、登录、文件上传，或者把多个服务的数据组合后返回 | 在 Dubbo 前面使用 Web 框架 |

## 完整示例 {#samples}

[integrations/fastapi](https://github.com/apache/dubbo-python/tree/main/samples/integrations/fastapi)
