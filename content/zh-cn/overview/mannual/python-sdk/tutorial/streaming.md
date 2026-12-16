---
aliases:
    - /zh/docs3-v2/python-sdk/streaming/
    - /zh-cn/docs3-v2/python-sdk/streaming/
    - /zh-cn/overview/mannual/python-sdk/streaming/
description: 通过 Triple 协议发送和接收消息流。
linkTitle: 流式调用
title: 流式调用
type: docs
weight: 2
---

普通调用发送一个请求，得到一个响应。但有些场景并不适合这种方式：大语言模型的回答最好边生成边展示，大文件最好分块上传，聊天则需要双方都能随时发送消息。为此，Triple 支持在一次调用中传输一连串消息，与 gRPC 相同。下面的例子使用 [IDL 模式](../service-definition/#protobuf)，[非 IDL 模式](#python-types)同样支持。

流式调用分为三种：

| 类型 | 消费者发送 | 提供者发送 | 典型场景 |
|---|---|---|---|
| 服务端流 | 一条消息 | 多条消息 | 大语言模型的输出、进度、实时更新 |
| 客户端流 | 多条消息 | 一条消息 | 上传文件、批量上报数据 |
| 双向流 | 多条消息 | 多条消息 | 聊天、交互式会话 |

## 定义流式方法 {#define}

在 `greeter.proto` 中，哪一侧会有多条消息，就在哪一侧的消息前写上 `stream`：

```protobuf
syntax = "proto3";

package org.apache.dubbo.samples;

service StreamGreeter {
  // 服务端流：stream 写在响应一侧
  rpc GreetManyTimes (HelloRequest) returns (stream HelloReply);
  // 客户端流：stream 写在请求一侧
  rpc GreetEveryone (stream HelloRequest) returns (HelloReply);
  // 双向流：两侧都有 stream
  rpc Chat (stream HelloRequest) returns (stream HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

按照[服务定义](../service-definition/#protobuf)中的步骤生成 Python 代码。

## 编写提供者 {#provider}

对于每个流式方法，Dubbo 会把一个 `stream` 对象传给你的实现，用来发送或接收消息：

```python
import dubbo

from greeter_dubbo import StreamGreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


class StreamGreeterImpl(StreamGreeterServicer):
    # 服务端流：可以发送任意多条响应，方法返回时调用结束
    async def greet_many_times(
        self, request: HelloRequest, stream: dubbo.SendStream[HelloReply]
    ) -> None:
        for count in range(1, 4):
            await stream.send(HelloReply(message=f"Hello #{count}, {request.name}!"))

    # 客户端流：逐条读取请求，直到调用方结束发送，再返回一条响应
    async def greet_everyone(self, stream: dubbo.ReceiveStream[HelloRequest]) -> HelloReply:
        names = [request.name async for request in stream]
        return HelloReply(message=f"Hello, {', '.join(names)}!")

    # 双向流：同一个流既接收也发送
    async def chat(self, stream: dubbo.Stream[HelloReply, HelloRequest]) -> None:
        async for request in stream:
            await stream.send(HelloReply(message=f"Nice to meet you, {request.name}"))
```

与其他服务一样，使用 `app.export(StreamGreeterImpl())` 导出实现。

## 编写消费者 {#consumer}

像往常一样引用生成的 `StreamGreeter`：

```python
greeter = app.refer(StreamGreeter, url="tri://127.0.0.1:50051")
```

流式调用会持续一段时间，因此要放在 `async with` 代码块中。如果提前离开代码块，例如执行了 `break` 或发生异常，调用会被取消，提供者也会随之停止。

**服务端流：** 遍历响应。

```python
# 代码块保持调用打开；提供者发送完毕后，循环结束
async with greeter.greet_many_times(HelloRequest(name="Alice")) as replies:
    async for reply in replies:
        print(reply.message)
```

**客户端流：** 发送请求，声明发送完毕，再接收响应。

```python
async with greeter.greet_everyone() as stream:
    for name in ["Alice", "Bob", "Carol"]:
        await stream.send(HelloRequest(name=name))
    # 告诉提供者：请求已全部发送
    await stream.end()
    # 然后等待唯一的一条响应
    reply = await stream.receive()
    print(reply.message)
```

**双向流：** 以任意顺序发送和接收。

```python
async with greeter.chat() as stream:
    for name in ["Alice", "Bob"]:
        # 发送一条请求，并等待它的响应
        await stream.send(HelloRequest(name=name))
        reply = await stream.receive()
        print(reply.message)
    await stream.end()
```

这个例子中，每条请求都等待对应的响应。但两个方向其实互相独立，也可以用一个任务发送，用另一个任务接收。

## 用 Python 类型定义流 {#python-types}

[非 IDL 模式](../service-definition/#python-types)同样支持流式调用，例如逐段发送大语言模型的回答。流的两侧写法不同，因此各有一份定义，并使用相同的服务名：

```python
import asyncio
import dataclasses
import typing

import dubbo
from dubbo import Dubbo
from dubbo.config import ProviderConfig, ReferenceConfig


@dataclasses.dataclass
class Token:
    text: str


# 供消费者调用
@dubbo.service("org.apache.dubbo.samples.Model")
class Model(typing.Protocol):
    def generate(self, prompt: str) -> dubbo.ServerStream[Token]: ...


# 由提供者实现
@dubbo.service("org.apache.dubbo.samples.Model")
class ModelServicer(typing.Protocol):
    async def generate(self, prompt: str, stream: dubbo.SendStream[Token]) -> None: ...


class ModelImpl(ModelServicer):
    async def generate(self, prompt: str, stream: dubbo.SendStream[Token]) -> None:
        for word in ["Hello", "from", "the", "model"]:
            await stream.send(Token(word))


async def main() -> None:
    server = Dubbo(provider=ProviderConfig(serialization="json"))
    server.export(ModelImpl())
    client = Dubbo()
    model = client.refer(
        Model,
        url="tri://127.0.0.1:50051",
        config=ReferenceConfig(serialization="json"),
    )

    async with server, client:
        async with model.generate("Say hello") as tokens:
            async for token in tokens:
                print(token.text)


asyncio.run(main())
```

与上面生成的类一样，提供者实现 `ModelServicer`，消费者引用 `Model`。流式调用需要使用 Triple，并为 Python 类型选择[序列化方式](../service-definition/#serialization)，这里使用 `json`。

## 流式调用的配置 {#governance}

流式调用与一元调用一样，会经过服务发现、路由、负载均衡和过滤器。不同之处在于它会持续一段时间，因此部分配置的含义有所变化：

| 配置 | 对于流式调用 |
|---|---|
| 负载均衡 | 在打开流时选择提供者，之后的所有消息都发往它 |
| `timeout` | 不生效，因为流可能本来就需要打开几个小时。如需限制时间，参见[限制流式调用的时间](../errors-and-timeouts/#stream-timeout) |
| `retries` | 不生效，因为部分消息可能已经处理过。如果可以安全地重复执行，请在代码中重新打开流 |
| `executes` | 在提供者处理完之前，流会一直计入 |
| `actives`、`leastactive` | 只在流打开之前计入，不反映已打开的流。在 `actives` 中排队的流最多等待 `timeout`。要限制已打开的流，请使用 `executes` |
| `filters` | 对整个流执行一次，而不是对每条消息执行 |

如果一方的读取速度慢于另一方的发送速度，`send()` 会等待。因此，发送较快的一方不会占满接收方的内存，你也不需要自己控制速度。

## 完整示例 {#samples}

[03_streaming](https://github.com/apache/dubbo-python/tree/main/samples/basics/03_streaming)
