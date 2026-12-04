---
description: 用状态码表示调用失败、处理失败，以及设置超时和重试。
linkTitle: 错误、超时与重试
title: 错误、超时与重试
type: docs
weight: 3
---

本地函数要么返回，要么抛出异常。远程调用失败的情况则更多：提供者拒绝请求、处理太慢，或者根本连接不上。

| 你想要 | 参见 |
|---|---|
| 告诉调用方哪里出了错 | [在提供者中报告失败](#fail) |
| 捕获失败并作出处理 | [在消费者中处理失败](#handle) |
| 避免一直等待缓慢的提供者 | [限制调用时间](#timeouts) |
| 让多次调用在总时间内完成 | [限制多次调用的总时间](#deadline) |
| 让流在一定时间后结束 | [限制流式调用的时间](#stream-timeout) |
| 失败后重试，或确保不会重复执行 | [失败后重试](#retries) |

## 在提供者中报告失败 {#fail}

要告诉调用方哪里出了问题，请抛出 `RpcError`，并带上状态码和消息。状态码采用 [gRPC 状态码](https://grpc.io/docs/guides/status-codes/)，例如 `NOT_FOUND` 和 `INVALID_ARGUMENT`，作用类似于 HTTP 中的 404 和 400：

```python
from dubbo import RpcError, Status


class UsersImpl(UsersServicer):
    async def get_user(self, request: GetUserRequest) -> User:
        if request.id not in USERS:
            # 状态码供调用方的程序判断，消息供人阅读
            raise RpcError(Status.NOT_FOUND, f"no user has ID {request.id}")
        return User(id=request.id, name=USERS[request.id])
```

如果代码抛出了其他异常，提供者会把异常和调用栈写入日志，调用方得到的状态码是 `UNKNOWN`。

## 在消费者中处理失败 {#handle}

调用方会得到状态码和消息都相同的 `RpcError`：

```python
try:
    user = await users.get_user(GetUserRequest(id=42))
except RpcError as error:
    if error.status == Status.NOT_FOUND:
        print("No such user")
    else:
        # 其他情况，例如没有可用的提供者或调用超时
        print(f"Failed: {error.status.name}: {error.message}")
```

除了提供者抛出的状态码，Dubbo 自身也会产生以下状态码：

| 状态码 | 发生了什么 |
|---|---|
| `UNAVAILABLE` | 没有提供者处理这次调用：找不到提供者、连接失败，或达到了[限制](../traffic-management/#limits) |
| `DEADLINE_EXCEEDED` | 调用时间超过了超时时间 |
| `PERMISSION_DENIED` | 调用没有携带提供者要求的[令牌](../security/#token) |
| `UNIMPLEMENTED` | 提供者没有这个服务或方法 |
| `UNKNOWN` | 提供者抛出了不带状态码的异常 |

通过 Triple 传输时，这些状态码保持不变。Dubbo 协议自身的状态码较少：例如 `NOT_FOUND` 到达时会变成 `UNKNOWN`，消息仍会保留；服务或方法不存在时则是 `UNAVAILABLE`。如果调用方需要区分不同的失败，请使用 Triple 提供服务。

## 限制调用时间 {#timeouts}

如果没有时间限制，一个缓慢的提供者就可能让调用方一直等下去。因此**每次一元调用都有超时时间，默认为 1 秒**，与其他语言的 Dubbo 一致。超时后，调用方不再等待，并得到 `DEADLINE_EXCEEDED`。超时时间针对每一次尝试，因此[重试](#retries)的调用总共可能花费更长时间。限制总时间的方法参见[下文](#deadline)。

你可以在需要的位置设置 `timeout`，单位为秒。越具体的设置优先级越高：方法优先于服务，服务优先于整个应用。

```python
from dubbo.config import ConsumerConfig, MethodConfig, ReferenceConfig

# 本应用的所有调用最多 2 秒
app = Dubbo(consumer=ConsumerConfig(timeout=2))
users = app.refer(
    Users,
    url="tri://127.0.0.1:50051",
    # 但 ExportUsers 较慢，允许 5 秒
    config=ReferenceConfig(methods={"ExportUsers": MethodConfig(timeout=5)}),
)
```

这里的方法名是它在网络上使用的名称。对于 `.proto` 文件，就是文件中的名称，例如 `ExportUsers`。

提供者往往最清楚自己的方法需要多长时间，因此也可以用同样的方式设置 `timeout`。通过注册中心发现它的消费者，如果自己没有设置，就会采用这个值。

### 限制多次调用的总时间 {#deadline}

有时需要关注的是总时间：无论页面要发起多少次调用，都应该在 3 秒内加载完成。这时可以把这些调用放进 `anyio.fail_after()` 代码块。[AnyIO](https://anyio.readthedocs.io/) 是 Dubbo 所基于的异步库，已经随 Dubbo 一起安装，可以在任何 asyncio 程序中使用：

```python
import anyio

try:
    # 两次调用加起来最多 3 秒
    with anyio.fail_after(3):
        user = await users.get_user(GetUserRequest(id=1))
        orders = await order_service.list_orders(ListOrdersRequest(user_id=user.id))
except TimeoutError:
    print("The page took too long to load")
```

如果时间用完时代码块还没有结束，正在进行的调用会被取消，并抛出 `TimeoutError`。在代码块内，每次调用自身的 `timeout` 仍然有效，以较短的时间为准。

剩余时间会随调用一起发送给提供者。时间用完后，Python 提供者也会停止处理，不会继续计算已经没有人等待的结果。

### 限制流式调用的时间 {#stream-timeout}

`timeout` 对[流式调用](../streaming/)不生效。聊天或订阅可能需要持续几个小时，1 秒后就中断显然不合理。如果你的流应该在一定时间内结束，同样可以用 `anyio.fail_after()`，在读取流的代码块外层设置时间限制：

```python
import anyio

try:
    # 最多读取 30 秒
    with anyio.fail_after(30):
        async with greeter.greet_many_times(HelloRequest(name="Alice")) as replies:
            async for reply in replies:
                print(reply.message)
except TimeoutError:
    # 此时调用已取消，提供者也已停止发送
    print("The stream did not finish in time")
```

## 失败后重试 {#retries}

一个提供者连接不上时，往往可以由另一个提供者处理。因此，当一元调用以 `UNAVAILABLE` 失败时，Dubbo 会重试，如果有其他提供者就换一个，默认最多再试 2 次。

其他失败不会重试。例如超时之后，提供者可能已经完成了处理。

即使是 `UNAVAILABLE`，也可能是提供者收到请求之后连接才断开。如果某个方法重复执行会造成问题，请关闭重试：

```python
# 重复下单会出错，因此不重试
orders = app.refer(Orders, config=ReferenceConfig(retries=0))
```

重试只是应对调用失败的一种方式，其他方式参见[集群容错](../traffic-management/#cluster)。

## 完整示例 {#samples}

[08_errors_and_timeouts](https://github.com/apache/dubbo-python/tree/main/samples/basics/08_errors_and_timeouts)
