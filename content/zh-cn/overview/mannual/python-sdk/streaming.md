---
aliases:
    - /zh/docs3-v2/python-sdk/streaming/
    - /zh-cn/docs3-v2/python-sdk/streaming/
description: 生成 Python 客户端和服务端契约，管理三种流式调用的收发和关闭
linkTitle: Protobuf 和流式 RPC
title: 生成 Protobuf 契约并调用 Triple 流
type: docs
weight: 3
---

从[快速开始](../quick-start/)的仓库根目录运行。先在当前终端激活虚拟环境，让 `protoc` 找到 `protoc-gen-python-dubbo`。示例附带生成文件，只有修改 IDL 后才需要重新生成。

```sh
python -m pip install '.[protoc]'
cd samples/basics/03_streaming
python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. greeter.proto
python server.py
```

`greeter_pb2.py` 提供消息，`greeter_dubbo.py` 提供客户端契约 `StreamGreeter` 和服务端基类 `StreamGreeterServicer`。在另一个终端进入相同目录并执行 `python client.py`。如果只需要一元方法，使用 [02_protobuf](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/02_protobuf)，调用方式为 `await greeter.say_hello(HelloRequest(name="Ada"))`。

## 收发与关闭

下面的客户端可直接配合 [03_streaming 的服务端](https://github.com/apache/dubbo-python/blob/v3.0.0/samples/basics/03_streaming/server.py) 运行。

```python
import asyncio
from dubbo import Dubbo
from greeter_dubbo import StreamGreeter
from greeter_pb2 import HelloRequest

async def main():
    app = Dubbo()
    greeter = app.refer(StreamGreeter, url="tri://127.0.0.1:50051")
    async with app:
        async with greeter.greet_many_times(HelloRequest(name="Ada")) as replies:
            async for reply in replies:
                print(reply.message)

        async with greeter.greet_everyone() as stream:
            for name in ("Ada", "Bob"):
                await stream.send(HelloRequest(name=name))
            await stream.end()
            print((await stream.receive()).message)

        async with greeter.chat() as stream:
            await stream.send(HelloRequest(name="Ada"))
            print((await stream.receive()).message)
            await stream.end()

asyncio.run(main())
```

| RPC | 服务端处理方式 | 验证结果 |
| --- | --- | --- |
| 服务端流 | `SendStream` 每次 `await stream.send(reply)` 发送一条结果，方法返回后结束 | 客户端收到三次问候 |
| 客户端流 | 用 `async for` 读取 `ReceiveStream`，收到请求结束后返回一个结果 | 输出同时包含 Ada 和 Bob |
| 双向流 | 在 `Stream` 上独立读写，每次收到请求便可回复 | 客户端结束发送之前已收到回复 |

`end()` 只结束请求方向。若服务端等待所有请求后才回复，务必先 `end()` 再 `receive()`。离开内层 `async with` 结束本次 RPC，离开外层才关闭应用。需要并行收发时用两个任务共享同一个流，并在退出流之前完成或取消任务。流式 RPC 需要分帧传输，普通 HTTP 一元编码无法承载流。
