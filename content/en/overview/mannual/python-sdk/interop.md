---
description: Call overloads, test both Java directions and expose HTTP routes
linkTitle: Interoperability
title: Connect Python to Java, gRPC and HTTP
type: docs
weight: 6
---

## Test both directions with Java

The [Java sample](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/interop/java) discovers two services through Nacos. `Greeter` uses shared Protobuf IDL. `UserService` maps a Java interface. Install JDK 17 or newer, Maven and Docker Compose. Run these commands from the [source checkout](../quick-start/).

```sh
python -m pip install '.[nacos]'
docker compose -f samples/compose.yaml up -d --wait
cd samples/interop/java
mvn -q -f java/pom.xml compile exec:java -Dexec.mainClass=org.apache.dubbo.samples.JavaServer
```

1. In a second terminal in `samples/interop/java`, run `python python_client.py`. Look for `Hello, Alice, from Java!` and distinct `int 7` and `long 7` results. User 42 deliberately raises an exception to demonstrate error mapping.
2. Stop the Java provider and run `python python_server.py`. In another terminal run `mvn -q -f java/pom.xml compile exec:java -Dexec.mainClass=org.apache.dubbo.samples.JavaClient` and look for `Hello, Alice, from Python!`. Stop both processes and run `docker compose -f samples/compose.yaml down` from the repository root.

## Map overloads and objects

Give each overload its own Python name and map both to the same remote name with `@dubbo.method`. Use the Dubbo protocol or [Triple Wrapper](../custom-serialization/) to carry the parameter types.

```python
import typing
import dubbo
import hessian2

@dubbo.service("org.apache.dubbo.samples.UserService")
class Users(typing.Protocol):
    @dubbo.method("pick")
    async def pick_int(self, value: int) -> str: ...

    @dubbo.method("pick")
    async def pick_long(self, value: hessian2.Long) -> str: ...
```

Pass `7` and `hessian2.Long(7)` respectively. In this example `int | None` maps a boxed integer. `list[str]` and `tuple[str, ...]` distinguish lists from arrays. Annotate a dataclass with `@hessian2.java_class("org.apache.dubbo.samples.User")` and match its fields to the Java type. See the [full contract](https://github.com/apache/dubbo-python/blob/v3.0.0/samples/interop/java/users.py). Tools without a local contract can use [`app.refer_generic`](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/17_generic) to look up a service by name and run `await users.call("get_user", 1)` inside the application context.

## Expose HTTP and gRPC

- **gRPC** supports [unary and streaming calls](../streaming/) with shared IDL. Compare full service names and method paths with the [gRPC example](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/interop/grpc). Use `health_enabled` and `reflection_enabled` on `TripleConfig` to control health checks and reflection.
- **HTTP JSON**. Run `python server.py` in [18_rest](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/18_rest). The requests below should return 200, 404 and the OpenAPI document, respectively. Configure `triple=TripleConfig(rest=RestConfig(enabled=True, openapi=OpenAPIConfig(enabled=True)))` on `ProtocolConfig` and declare routes on the contract. Restrict browser origins with `CorsConfig` as needed.

```sh
curl -i http://127.0.0.1:50051/todos/1
curl -i http://127.0.0.1:50051/todos/9
curl -i http://127.0.0.1:50051/dubbo/openapi/openapi.json
```

- **HTTP/3** requires the `.[http3]` extra, TLS and UDP connectivity. [19_http3](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/19_http3) sets `TripleConfig(http3=Http3Config(enabled=True))`. Clients start with HTTP/2, discover HTTP/3 through `alt-svc` and can use HTTP/2 while QUIC is unavailable.
