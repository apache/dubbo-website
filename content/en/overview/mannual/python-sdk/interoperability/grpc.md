---
description: "Call gRPC services from Dubbo, and Dubbo services from gRPC."
linkTitle: gRPC
title: gRPC
type: docs
weight: 3
---

Triple is compatible with gRPC, so **a gRPC application needs neither Dubbo nor a registry to take part.**

Both sides share the `.proto` file. In Python, [generate the code](../../tutorial/service-definition/#protobuf) for Dubbo from it.

This works for new systems as well as for existing ones. A team can move a gRPC server to Dubbo without touching its clients, or let Dubbo applications use gRPC servers that stay as they are.

## What carries over {#mapping}

The two are the same on the wire, so more than the messages carries over. These concepts of gRPC have a counterpart in Dubbo, and work in both directions:

| gRPC | Dubbo for Python |
|---|---|
| Unary, server, client and bidirectional streaming | [The same four kinds](../../tutorial/streaming/) |
| Status codes, messages and details | `RpcError` with the [same status](../../tutorial/errors-and-timeouts/#fail) and message. Details are in `TripleError.details`, from `dubbo.protocol.triple` |
| Deadline | [`timeout`](../../tutorial/errors-and-timeouts/#timeouts). The remaining time travels with the call, and when it is over, the other side stops too. For streams, see [Limit a streaming call](../../tutorial/errors-and-timeouts/#stream-timeout) |
| Metadata of the request | [Attachments](../../tutorial/context/) that are sent |
| Trailing metadata | Attachments that are sent back with the result |
| Interceptor | [Filter](../../tutorial/extensibility/#filters) |
| Channel and stub | [`app.refer()`](../../quick-start/#consumer) |
| Channel credentials | [`TLSConfig`](../../tutorial/security/#tls). The address still begins with `tri://` |

What doesn't carry over are the parts that gRPC leaves to its environment. A gRPC client doesn't know the registry of Dubbo, so it needs an address, for example that of a load balancer in front of the providers. Dubbo consumers of the same provider still use the registry, and choose among the providers themselves.

## Let gRPC clients call a Dubbo provider {#server}

Serve the service over Triple, which is the default. It needs no further setting for gRPC, and the client uses the address of the provider:

```python
# An ordinary gRPC client, without Dubbo
async with grpc.aio.insecure_channel("127.0.0.1:50051") as channel:
    stub = GreeterStub(channel)
    reply = await stub.SayHello(HelloRequest(name="gRPC"))
```

## Call a gRPC server {#client}

Give its address to the Dubbo consumer:

```python
# 127.0.0.1:50052 is an ordinary gRPC server
greeter = app.refer(Greeter, url="tri://127.0.0.1:50052")

async with app:
    reply = await greeter.say_hello(HelloRequest(name="Dubbo"))
```

The settings of a reference, such as `timeout`, `retries` and `filters`, apply as for any provider. For several servers, list their addresses, and Dubbo spreads the calls over them:

```python
from dubbo.config import ReferenceConfig

greeter = app.refer(
    Greeter,
    config=ReferenceConfig(urls=("tri://10.0.0.5:50052", "tri://10.0.0.6:50052")),
)
```

## Use gRPC tools {#tools}

Tools for gRPC work as well. Two services that they rely on are off by default, so turn them on if you need them:

```python
from dubbo.config import ProtocolConfig, TripleConfig

ProtocolConfig(
    port=50051,
    triple=TripleConfig(
        # Answer health probes, such as those of Kubernetes
        health_enabled=True,
        # Let tools list the services and their methods
        reflection_enabled=True,
    ),
)
```

For example, with [grpcurl](https://github.com/fullstorydev/grpcurl), list the services of the provider and check its health:

```shell
grpcurl -plaintext 127.0.0.1:50051 list
grpcurl -plaintext 127.0.0.1:50051 grpc.health.v1.Health/Check
```

## Full sample {#samples}

[interop/grpc](https://github.com/apache/dubbo-python/tree/main/samples/interop/grpc)
