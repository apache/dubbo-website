---
description: 控制 Dubbo 的日志输出、随应用打开和关闭资源，以及在停止时不影响正在执行的调用。
linkTitle: 日志与优雅停机
title: 日志与优雅停机
type: docs
weight: 11
---

应用上线之后，有三件事变得重要，而它们在编写代码时并不明显：了解应用正在做什么，在正确的时间打开和关闭资源，以及在有调用正在处理时替换为新版本。

| 你想要 | 参见 |
|---|---|
| 查看 Dubbo 正在做什么 | [了解 Dubbo 在做什么](#logging) |
| 了解处理了哪些调用、各花费多长时间 | [记录每次调用](#accesslog) |
| 找到某个请求的所有日志 | [找出同一个请求的全部日志](#trace-id) |
| 在第一次调用前打开数据库，在最后一次调用后关闭 | [随应用打开数据库](#lifespan) |
| 发布新版本时不让调用失败 | [停机时不影响调用](#shutdown) |

## 了解 Dubbo 在做什么 {#logging}

Dubbo 使用 Python 的 `logging` 模块，并把日志的设置交给你。如果你的应用已经配置了日志，Dubbo 的日志会一并输出；如果没有，这样就可以：

```python
import logging

# 显示 Dubbo 和应用的运行情况
logging.basicConfig(level=logging.INFO)
# 显示某一部分的更多细节，这里是服务注册与发现
logging.getLogger("dubbo.registry").setLevel(logging.DEBUG)
```

Dubbo 的所有 logger 都以 `dubbo` 开头，因此你可以为它们单独设置级别。

## 记录每次调用 {#accesslog}

如果想了解提供者处理了哪些调用、各花费多长时间，可以开启访问日志：

```python
from dubbo.config import ProviderConfig

app = Dubbo(provider=ProviderConfig(accesslog=True))
```

之后每次调用会输出一行：

```text
INFO dubbo.accesslog: org.apache.dubbo.samples.Greeter SayHello OK 0.1ms
```

日志写入名为 `dubbo.accesslog` 的 logger。如果你使用 JSON 等结构化日志，可以直接使用每条记录自带的字段：`service`、`group`、`version`、`method`、`status` 和 `duration_ms`。

## 找出同一个请求的全部日志 {#trace-id}

多个调用同时执行时，它们的日志会混在一起。如果调用方通过[附加参数](../context/)发送了追踪 ID，就可以把它加到处理该调用期间产生的每一行日志中，再按它搜索：

```python
import logging

import dubbo


# 为每条日志加上当前调用的追踪 ID
class TraceIdFilter(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        try:
            record.trace_id = dubbo.incoming().attachments.get("trace-id")
        except LookupError:
            # 不在处理调用时产生的日志，例如启动时
            record.trace_id = None
        return True


handler = logging.StreamHandler()
# 加在 handler 上，Dubbo 自身的日志也会经过这个过滤器
handler.addFilter(TraceIdFilter())
handler.setFormatter(logging.Formatter("%(levelname)s [%(trace_id)s] %(name)s: %(message)s"))
logging.basicConfig(level=logging.INFO, handlers=[handler])
```

现在，每一行日志都会显示所属调用的追踪 ID，包括 Dubbo 输出的日志。[06_logging](https://github.com/apache/dubbo-python/tree/main/samples/basics/06_logging) 示例更进一步：输出 JSON，用单独的线程写日志以免输出缓慢时拖慢调用，并演示了 structlog 和 loguru 的用法。

## 随应用打开数据库 {#lifespan}

服务往往需要一些必须先打开、最后关闭的资源，例如数据库连接池。可以为应用设置 `lifespan`，用法与 FastAPI 相同：`yield` 之前的代码在启动时执行，之后的代码在停止时执行。

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from dubbo import Dubbo
from dubbo.config import ApplicationConfig


class GreeterImpl(GreeterServicer):
    database: Database

    async def say_hello(self, request: HelloRequest) -> HelloReply:
        title = await self.database.find_title(request.name)
        return HelloReply(message=f"Hello, {title} {request.name}!")


greeter = GreeterImpl()


@asynccontextmanager
async def lifespan(app: Dubbo) -> AsyncIterator[None]:
    # 在第一次调用到达之前
    greeter.database = await Database.connect()
    try:
        # 应用在此期间处理调用
        yield
    finally:
        # 在最后一次调用结束之后
        await greeter.database.close()


app = Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    lifespan=lifespan,
)
app.export(greeter)
```

Dubbo 会保证顺序：数据库在第一次调用到达之前就已打开，在最后一次调用结束之后才关闭。

## 停机时不影响调用 {#shutdown}

每次发布时，都要在消费者仍在调用的情况下停止提供者。如果提供者直接退出，正在处理的调用会失败；还不知情的消费者发来的新调用也会失败。因此 Dubbo 会分步停止：

![停止过程：从注册中心注销，继续服务 3 秒，完成正在处理的调用，再关闭连接。默认总共不超过 10 秒。](/imgs/python/zh-cn/shutdown.svg)

进程收到 SIGINT（由 Ctrl+C 发出）或 SIGTERM（由 Kubernetes 等平台发出）时，开始停止：

1. 从注册中心注销，并告知已连接的消费者自己即将停止。
2. 继续处理调用 3 秒，让消费者有时间切换到其他提供者。没有使用注册中心时会跳过这一步。时间可以用 `unregister_wait` 调整。
3. 不再接受新的调用，并完成正在处理的调用。
4. 退出 `lifespan`，关闭连接。

只要像[快速开始](../../quick-start/#provider)那样，在 `async with app` 中使用 `serve_forever()`，就具备了这项能力。除非调用耗时很长，否则不需要任何配置。整个停止过程默认最多 10 秒，超过后 Dubbo 会取消仍在执行的调用。如需延长：

```python
from dubbo.config import ShutdownConfig

# 调用最长可能持续一分钟，因此把总时间从默认的 10 秒延长
app = Dubbo(shutdown=ShutdownConfig(grace=70))
```

如果由 Kubernetes 等平台停止进程，请确保平台在强制终止之前等待的时间比 `grace` 更长。在 Kubernetes 中，对应的配置项是 `terminationGracePeriodSeconds`；提供者是否就绪，可以通过 [gRPC 健康检查](../../interoperability/grpc/)得知。开发时，再按一次 Ctrl+C 可以立即停止。

在 Windows 上，`serve_forever()` 不处理这两个信号。应用会一直运行，直到所在的任务被取消，然后立即停止。

## 完整示例 {#samples}

[06_logging](https://github.com/apache/dubbo-python/tree/main/samples/basics/06_logging)、[07_graceful_shutdown](https://github.com/apache/dubbo-python/tree/main/samples/basics/07_graceful_shutdown)
