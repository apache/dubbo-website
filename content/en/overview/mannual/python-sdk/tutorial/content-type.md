---
aliases:
    - /en/docs3-v2/python-sdk/custom-serialization/
    - /en/overview/mannual/python-sdk/custom-serialization/
description: Select a Content-Type per service, method or call and register a custom IDL codec
linkTitle: Triple Content-Type
title: Choose a Triple representation and implement a codec
type: docs
weight: 12
---

Follow the [quick start](../../quick-start/) with a Dubbo Python version that supports Content-Type. Save this as `orders.py`. Two applications share the process and communicate over a loopback port assigned by the OS. The first request uses a Hessian2 Wrapper. Only the second uses plain HTTP JSON. Run `python orders.py` and expect `order 42` followed by `order 43`.

```python
import asyncio
import dubbo
from dubbo.config import (
    ApplicationConfig, MethodConfig, ProtocolConfig, ReferenceConfig, ServiceConfig,
)

@dubbo.service("example.Orders")
class Orders:
    @dubbo.method("getOrder")
    async def get_order(self, number: str) -> str:
        return "order " + number

async def main():
    server = dubbo.Dubbo(
        application=ApplicationConfig(name="orders"),
        protocols={"tri": ProtocolConfig(host="127.0.0.1", port=0)},
    )
    server.export(Orders(), config=ServiceConfig(
        serialization="hessian2",
        content_types=("application/grpc+proto", "application/triple+wrapper", "application/json"),
    ))
    async with server:
        address = next(u for u in server.exported_urls if u.protocol == "tri")
        client = dubbo.Dubbo(application=ApplicationConfig(name="checkout"))
        orders = client.refer(Orders, url=str(address), config=ReferenceConfig(
            serialization="hessian2",
            content_type="application/triple+wrapper",
            methods={"getOrder": MethodConfig(timeout=0.25, retries=0)},
        ))
        async with client:
            print(await orders.get_order("42"))
            with dubbo.outgoing(content_type="application/json"):
                print(await orders.get_order("43"))

asyncio.run(main())
```

## Match the representation to the contract

| Content-Type | Body | Contract |
| --- | --- | --- |
| `application/grpc` or `application/grpc+proto` | Binary gRPC frames | Protobuf messages for IDL, legacy Wrapper for Java interfaces. The header alone cannot distinguish them |
| `application/grpc+json` | JSON inside gRPC frames | ProtoJSON for IDL or unambiguous unary Java methods |
| `application/json` | Unary HTTP POST | ProtoJSON for IDL or JSON arguments for Java methods |
| `application/proto` | Unary HTTP POST | Bare Protobuf messages for IDL |
| `application/triple+wrapper` | Wrapper carrying argument types and a serializer identifier | Unary Java interfaces with a shared serializer |
| `application/triple+hessian2` | Hessian2 Wrapper without media parameters | Unary Java interfaces. Advertise this type separately |
| `application/vnd.triple.<name>` | Custom unary HTTP POST | IDL with matching codecs installed on both peers |

For Java JSON, send `[]` for zero arguments, the value itself for one, or an ordered array for several. A void result is `null`. Use Wrapper to disambiguate overloads by parameter type. Python uses Hessian2 for explicit Wrappers and accepts the historical `hessian4` identifier. The native Java client requires unary Protobuf methods for bare HTTP calls.

## Restrict formats and roll out changes

- The provider intersects `content_types` on `TripleConfig` (under `ProtocolConfig.triple`), `ProviderConfig`, `ServiceConfig` and `MethodConfig` with the contract. An empty intersection fails export. Explicit plain HTTP formats enable default mappings. Disabling REST or its default mapping removes those formats.
- Consumers select `content_type` in descending priority from `dubbo.outgoing`, method, reference and consumer defaults. Key methods by wire name, here `getOrder`. The raw parameters are `tri.content-types` (comma-separated) and `tri.content-type`. Escape `+` as `%2B` in URL queries.
- HTTP/2 is the default. For a JSON endpoint limited to HTTP/1.1 use `ReferenceConfig(http_version="1.1", content_type="application/json")`. Framed calls need a multiplexed transport.
- Publish old and new formats together before switching callers. Discovery checks service, method and transport capabilities before balancing. Older instances without declarations can still serve default binary calls. Explicit Wrappers also require a Hessian2 declaration. No eligible instance results in a local `FAILED_PRECONDITION`. Direct URLs may lack metadata, so verify the peer first. There is no automatic resend in another format.

## Implement an IDL codec

Register this class on both peers before startup. Base64 makes the conversion of one Protobuf message easy to inspect. Use a unary method on a [generated IDL service](../service-definition/#protobuf). The Java interface above cannot use this extension.

```python
import base64
from dubbo.extension import extensions
from dubbo.protocol.triple import TripleCodec

class Base64Codec:
    content_type = "application/vnd.triple.base64"

    def encode(self, message):
        return base64.b64encode(message.SerializeToString())

    def decode(self, data, message_type):
        raw = base64.b64decode(data, validate=True)
        if base64.b64encode(raw) != data:
            raise ValueError("invalid Base64")
        return message_type.FromString(raw)

extensions.register(TripleCodec, "base64", Base64Codec)
```

Pass `ServiceConfig(content_types=("application/grpc+proto", Base64Codec.content_type))` on the provider and `ReferenceConfig(content_type=Base64Codec.content_type)` on the consumer. Packaged plugins use the `apache_dubbo.triple_codec` entry point group. The suffix must match `[a-z][a-z0-9-]{0,47}`. Allocate a new suffix for incompatible revisions. See [Java SPI](../../../java-sdk/tasks/protocols/triple/content-type/).
