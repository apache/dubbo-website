---
aliases:
    - /en/docs3-v2/python-sdk/streaming/
    - /en/overview/mannual/python-sdk/streaming/
description: Send and receive streams of messages over Triple.
linkTitle: Streaming
title: Streaming
type: docs
weight: 2
---

An ordinary call sends one request and gets one response. That doesn't suit every case: the answer of a language model is better shown as it is produced, a large upload is better sent in pieces, and a chat goes both ways. For these, Triple can carry a stream of messages within a single call, as gRPC does. The examples use [IDL mode](../service-definition/#protobuf), and [non-IDL mode](#python-types) works as well.

There are three kinds:

| Kind | The consumer sends | The provider sends | Typical use |
|---|---|---|---|
| Server streaming | One message | Many | The output of a language model, progress, live updates |
| Client streaming | Many | One message | Uploads, batches of measurements |
| Bidirectional streaming | Many | Many | Chat, interactive sessions |

## Define streaming methods {#define}

In `greeter.proto`, write `stream` in front of the message that there are many of:

```protobuf
syntax = "proto3";

package org.apache.dubbo.samples;

service StreamGreeter {
  // Server streaming: "stream" is on the response
  rpc GreetManyTimes (HelloRequest) returns (stream HelloReply);
  // Client streaming: "stream" is on the request
  rpc GreetEveryone (stream HelloRequest) returns (HelloReply);
  // Bidirectional streaming: "stream" is on both
  rpc Chat (stream HelloRequest) returns (stream HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

Generate the Python code as described in [Service definition](../service-definition/#protobuf).

## Write the provider {#provider}

For each streaming method, Dubbo passes a `stream` object to your implementation. Use it to send or receive messages:

```python
import dubbo

from greeter_dubbo import StreamGreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


class StreamGreeterImpl(StreamGreeterServicer):
    # Server streaming: send as many replies as you like; returning ends the call
    async def greet_many_times(
        self, request: HelloRequest, stream: dubbo.SendStream[HelloReply]
    ) -> None:
        for count in range(1, 4):
            await stream.send(HelloReply(message=f"Hello #{count}, {request.name}!"))

    # Client streaming: read requests until the caller ends them, then return one reply
    async def greet_everyone(self, stream: dubbo.ReceiveStream[HelloRequest]) -> HelloReply:
        names = [request.name async for request in stream]
        return HelloReply(message=f"Hello, {', '.join(names)}!")

    # Bidirectional streaming: one stream both receives and sends
    async def chat(self, stream: dubbo.Stream[HelloReply, HelloRequest]) -> None:
        async for request in stream:
            await stream.send(HelloReply(message=f"Nice to meet you, {request.name}"))
```

Export the implementation with `app.export(StreamGreeterImpl())`, as for any other service.

## Write the consumer {#consumer}

Refer to the generated `StreamGreeter` as usual:

```python
greeter = app.refer(StreamGreeter, url="tri://127.0.0.1:50051")
```

A streaming call lasts for a while, so you hold it in an `async with` block. When you leave the block early, for example with `break` or because of an exception, the call is cancelled and the provider stops too.

**Server streaming:** loop over the replies.

```python
# The block holds the call open; the loop ends when the provider has sent everything
async with greeter.greet_many_times(HelloRequest(name="Alice")) as replies:
    async for reply in replies:
        print(reply.message)
```

**Client streaming:** send the requests, say that you are done, then receive the reply.

```python
async with greeter.greet_everyone() as stream:
    for name in ["Alice", "Bob", "Carol"]:
        await stream.send(HelloRequest(name=name))
    # Tell the provider that no more requests follow
    await stream.end()
    # Then wait for its one reply
    reply = await stream.receive()
    print(reply.message)
```

**Bidirectional streaming:** send and receive in any order.

```python
async with greeter.chat() as stream:
    for name in ["Alice", "Bob"]:
        # Send one request, and wait for the reply to it
        await stream.send(HelloRequest(name=name))
        reply = await stream.receive()
        print(reply.message)
    await stream.end()
```

In this example, each request waits for its reply. The two directions are independent, though, so one task can send while another receives.

## Define streams in plain Python {#python-types}

Streams work in [non-IDL mode](../service-definition/#python-types) as well, for example to send the answer of a language model piece by piece. The two sides of a stream look different, so each has a definition of its own, under the same name:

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


# What the consumer calls
@dubbo.service("org.apache.dubbo.samples.Model")
class Model(typing.Protocol):
    def generate(self, prompt: str) -> dubbo.ServerStream[Token]: ...


# What the provider implements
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

The provider implements `ModelServicer` and the consumer refers to `Model`, as with the generated classes above. Streams need Triple, and a [serialization](../service-definition/#serialization) for Python types, here `json`.

## Settings for streams {#governance}

A stream goes through the same discovery, routing, load balancing and filters as a unary call. It differs in that it lasts, and this changes what some settings mean:

| Setting | For a stream |
|---|---|
| Load balancing | Chooses a provider when the stream opens. All messages go to this one |
| `timeout` | Doesn't apply, because a stream may rightly stay open for hours. To set a limit, see [Limit a streaming call](../errors-and-timeouts/#stream-timeout) |
| `retries` | Don't apply, because messages may already have been handled. Open the stream again in your code if this is safe |
| `executes` | Counts the stream until the provider has finished it |
| `actives`, `leastactive` | Count the stream only until it opens, so they don't see open streams. A stream that waits in the queue of `actives` waits at most `timeout`. To limit open streams, use `executes` |
| `filters` | Run once for the whole stream, not for each message |

If one side reads more slowly than the other sends, `send()` waits. A fast sender therefore doesn't fill the memory of a slow receiver, and you don't have to limit the speed yourself.

## Full sample {#samples}

[03_streaming](https://github.com/apache/dubbo-python/tree/main/samples/basics/03_streaming)
