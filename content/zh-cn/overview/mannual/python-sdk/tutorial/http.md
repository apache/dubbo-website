---
description: 以普通 HTTP + JSON 提供方法，以及在 HTTP/3 上运行 Triple。
linkTitle: HTTP 接入
title: HTTP 接入
type: docs
weight: 8
---

并不是所有调用方都使用 Dubbo。网页、使用 `curl` 的脚本或合作方的系统，通常使用 HTTP 和 JSON。常见的做法是为它们编写网关，为每个方法提供一个接口。在 Dubbo Python 中，你可以直接为服务本身加上路由，**同一个端口既服务 Dubbo 消费者，也响应 HTTP 请求。**

这与在 FastAPI 中编写接口很相似：在方法上声明路径，由类型注解说明每个参数从哪里获取、如何校验。

| 你想要 | 参见 |
|---|---|
| 为方法设置路径，并说明参数从哪里获取 | [声明路由](#routes) |
| 用 `curl` 或浏览器调用服务 | [开启 HTTP 接入](#enable) |
| 返回指定的 HTTP 状态码 | [返回错误](#errors) |
| 提供 OpenAPI 文档和 Swagger UI | [提供文档，并允许浏览器访问](#openapi) |
| 在 IDL 模式下使用 HTTP 接入 | [在 `.proto` 文件中声明路由](#proto) |
| 在不稳定的网络上更快地调用 | [使用 HTTP/3](#http3) |

## 声明路由 {#routes}

把路由加到服务定义上。下面的服务用来管理待办事项：

```python
import dataclasses
import typing

import dubbo


@dataclasses.dataclass
class Todo:
    id: int
    title: str
    done: bool = False


@dataclasses.dataclass
class NewTodo:
    title: str


@dubbo.service("org.apache.dubbo.samples.Todos")
# 这个服务的所有路由都以 /todos 开头
@dubbo.route("/todos")
class Todos(typing.Protocol):
    # GET /todos/1：id 来自路径
    @dubbo.get("/{id}")
    async def get(self, id: int) -> Todo: ...

    # GET /todos?done=false&limit=5：简单类型的值来自查询参数
    @dubbo.get("/")
    async def find(
        self,
        done: bool | None = None,
        # 必须在 1 到 100 之间
        limit: typing.Annotated[int, dubbo.Query(ge=1, le=100)] = 20,
    ) -> list[Todo]: ...

    # POST /todos：对象来自 JSON 请求体
    @dubbo.post("/", status_code=201)
    async def add(self, todo: NewTodo) -> Todo: ...
```

每种 HTTP 方法都有对应的装饰器：`@dubbo.get`、`@dubbo.post`、`@dubbo.put`、`@dubbo.patch` 和 `@dubbo.delete`。Dubbo 会根据类型决定从哪里获取参数：

| 参数 | 来源 |
|---|---|
| 名称出现在路径中，例如 `{id}` | 路径 |
| 简单类型的值：`int`、`str`、`bool`、枚举等 | 查询参数 |
| 其他类型，例如 dataclass | JSON 请求体 |

如果要从其他位置获取参数，可以像上面的 `limit` 那样在类型中指定：`dubbo.Path`、`dubbo.Query`、`dubbo.Header`、`dubbo.Cookie`、`dubbo.Body` 或 `dubbo.Form`。它们还支持 `ge`（大于等于）、`max_length` 等校验规则。这些规则只对普通 HTTP 请求生效，不会校验来自 Dubbo 消费者的调用。

另外需要注意两点：

- 没有声明路由的一元方法仍然可以访问，本例中的路径是 `/todos/{方法名}`；如果类上没有 `@dubbo.route`，则是 `/{接口名}/{方法名}`。
- 流式方法不能声明路由，也不能通过普通 HTTP 调用。

## 开启 HTTP 接入 {#enable}

HTTP 接入默认关闭，避免服务在无意中对外开放。在提供者中开启：

```python
from dubbo import Dubbo
from dubbo.config import (
    ApplicationConfig,
    ProtocolConfig,
    ProviderConfig,
    RestConfig,
    TripleConfig,
)

# 响应普通 HTTP 请求
rest = RestConfig(enabled=True)
app = Dubbo(
    application=ApplicationConfig(name="rest-server"),
    # 与 Triple 使用同一个端口
    protocols={"tri": ProtocolConfig(port=50051, triple=TripleConfig(rest=rest))},
    # 让 Dubbo 消费者也能以 JSON 传输这些 Python 类型
    provider=ProviderConfig(serialization="json"),
)
app.export(TodosImpl())
```

`TodosImpl` 像普通服务一样实现即可。现在用 `curl` 调用它：

```console
$ curl localhost:50051/todos/1
{"id":1,"title":"Read the samples","done":true}
$ curl -X POST localhost:50051/todos -H 'content-type: application/json' -d '{"title":"Try curl"}'
{"id":2,"title":"Try curl","done":false}
$ curl 'localhost:50051/todos?done=false'
[{"id":2,"title":"Try curl","done":false}]
```

Dubbo 消费者仍然可以用 `app.refer(Todos, ...)`，通过 Triple 调用同一个服务。

## 返回错误 {#errors}

[与其他服务一样](../errors-and-timeouts/#fail)，抛出 `RpcError` 即可。HTTP 调用方会得到对应的 HTTP 状态码，例如 `NOT_FOUND` 对应 404，以及包含消息的 JSON 响应体：`{"detail": "..."}`。如果参数缺失或无效，Dubbo 会自动返回 422。

如果需要指定 HTTP 状态码、响应体或响应头，请改为抛出 `HTTPError`：

```python
raise dubbo.HTTPError(409, detail="already done", headers={"retry-after": "5"})
```

Dubbo 和 gRPC 调用方收到的是 `RpcError`，因此同一份实现可以同时服务两类调用方。但大多数 HTTP 状态码在那里没有对应，例如 409 会变成 `UNKNOWN`。如果这些调用方需要区分不同的失败，请抛出 `RpcError`。

## 提供文档，并允许浏览器访问 {#openapi}

Dubbo 可以根据路由和类型生成 OpenAPI 文档。扩展上面的 `RestConfig`：

```python
from dubbo.config import CorsConfig, OpenAPIConfig

rest = RestConfig(
    enabled=True,
    # 提供 OpenAPI 文档和 Swagger UI
    openapi=OpenAPIConfig(enabled=True, info_title="Todos"),
    # 允许来自该网站的页面在浏览器中调用
    cors=CorsConfig(allowed_origins=("https://app.example",)),
)
```

打开 `http://localhost:50051/dubbo/openapi/swagger-ui/`，就可以阅读文档并试用各个方法。文档本身位于 `/dubbo/openapi/openapi.json`，可以用来生成客户端等。

只有当其他网站的页面需要调用服务时，才需要设置 `cors`。如果服务没有允许，浏览器会拦截这类调用。默认允许 `GET`、`HEAD` 和 `POST`，其他方法需要设置 `allowed_methods`。

## 在 `.proto` 文件中声明路由 {#proto}

使用 [IDL 模式](../service-definition/#protobuf)时，可以把路由写在 `.proto` 文件中，使用与 gRPC 网关相同的 `google.api.http` 选项：

```protobuf
rpc SayHello(HelloRequest) returns (HelloReply) {
  option (google.api.http) = {
    // GET /v1/greetings/Alice：name 来自路径
    get: "/v1/greetings/{name}"
    additional_bindings {
      // POST /v1/greetings：整个消息来自 JSON 请求体
      post: "/v1/greetings"
      body: "*"
    }
  };
}
```

文件中必须导入 `google/api/annotations.proto`。完整的文件和生成代码的命令参见 [18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest) 示例。

## 使用 HTTP/3 {#http3}

Triple 通常运行在 HTTP/2 上，也可以运行在基于 QUIC 的 HTTP/3 上。使用 HTTP/3 时，丢失的数据包只会延迟它所属的调用，而不会影响同一连接上的所有调用，因此更适合不稳定的网络。

在提供者和消费者中都安装 extra：

```shell
pip install "apache-dubbo[http3]"
```

在提供者中开启 HTTP/3，并按照 [TLS](../security/#tls) 中的说明配置证书：

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, Http3Config, ProtocolConfig, TLSConfig, TripleConfig

http3 = Http3Config(enabled=True)
app = Dubbo(
    application=ApplicationConfig(name="http3-server"),
    # HTTP/2 使用 TCP 50051 端口，HTTP/3 使用 UDP 50051 端口
    protocols={"tri": ProtocolConfig(port=50051, triple=TripleConfig(http3=http3))},
    # HTTP/3 始终加密，因此需要证书
    tls=TLSConfig(certfile="server.pem", keyfile="server.key"),
)
```

在消费者中同样开启：

```python
from dubbo import Dubbo
from dubbo.config import ConsumerConfig, Http3Config, TLSConfig, TripleConfig

app = Dubbo(
    # 签发提供者证书的颁发机构
    tls=TLSConfig(cafile="ca.pem"),
    consumer=ConsumerConfig(triple=TripleConfig(http3=Http3Config(enabled=True))),
)
```

消费者一开始使用 HTTP/2。当提供者声明支持 HTTP/3 时，消费者会在后台建立连接，并用它处理新的调用。如果 HTTP/3 无法连通，例如防火墙拦截了 UDP，调用会继续使用 HTTP/2。

## 完整示例 {#samples}

[18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest)、[19_http3](https://github.com/apache/dubbo-python/tree/main/samples/basics/19_http3)
