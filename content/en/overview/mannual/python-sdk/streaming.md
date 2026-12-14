---
aliases:
    - /en/docs3-v2/python-sdk/streaming/
description: Generate Python contracts and manage the lifetime of three kinds of streaming RPC
linkTitle: Protobuf and streaming
title: Generate Protobuf contracts and use Triple streams
type: docs
weight: 3
---

Start in the [quick start](../quick-start/) checkout. Activate the virtual environment so that `protoc` finds `protoc-gen-python-dubbo`. The sample includes generated files. Regenerate them when you edit the IDL.

```sh
python -m pip install '.[protoc]'
cd samples/basics/03_streaming
python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. greeter.proto
python server.py
```

`greeter_pb2.py` supplies messages. `greeter_dubbo.py` supplies the client contract `StreamGreeter` and the provider base class `StreamGreeterServicer`. In another terminal, run `python client.py` in the same sample directory. For a unary call, see [02_protobuf](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/02_protobuf) and call `await greeter.say_hello(HelloRequest(name="Ada"))`.

## Send, receive and finish

Run this client against the [03_streaming server](https://github.com/apache/dubbo-python/blob/v3.0.0/samples/basics/03_streaming/server.py).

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

| RPC | Provider handler | Expected result |
| --- | --- | --- |
| Server streaming | Send each reply with `await stream.send(reply)` on a `SendStream` and return to finish | Three greetings |
| Client streaming | Iterate over a `ReceiveStream` with `async for`, then return one reply | One greeting for both Ada and Bob |
| Bidirectional | Read and write independently on a `Stream` | A reply arrives before the client finishes sending |

`end()` closes the request direction. Call it before `receive()` when the server waits for all inputs. Leaving the inner `async with` finishes one RPC. Leaving the outer context closes the application. For concurrent reads and writes, use two tasks and finish or cancel both before exiting the stream. Streaming requires a framed transport. Bare unary HTTP formats cannot carry streams.
