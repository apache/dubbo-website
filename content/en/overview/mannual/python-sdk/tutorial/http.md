---
description: Serve methods as JSON over plain HTTP, and run Triple over HTTP/3.
linkTitle: HTTP Access
title: HTTP Access
type: docs
weight: 8
---

Not every caller uses Dubbo. A web page, a script with `curl`, or a partner's system usually speaks HTTP and JSON. Often you would write a gateway for them, with one endpoint for each method. With Dubbo for Python, you can instead add routes to the service itself. **The port that serves Dubbo consumers then answers HTTP requests as well.**

This is close to writing endpoints in FastAPI: you declare paths on methods, and the type hints say where each parameter comes from and how it is checked.

| If you want to | See |
|---|---|
| Give a method a path, and say where its parameters come from | [Declare routes](#routes) |
| Call the service with `curl` or from a browser | [Turn on HTTP access](#enable) |
| Answer with a certain HTTP status | [Return errors](#errors) |
| Offer an OpenAPI document and Swagger UI | [Offer documentation, and allow browsers](#openapi) |
| Use HTTP with services in IDL mode | [Declare routes in a `.proto` file](#proto) |
| Make calls over unreliable networks faster | [Use HTTP/3](#http3) |

## Declare routes {#routes}

Add the routes to the service definition. This service manages a list of todos:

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
# All routes of this service start with /todos
@dubbo.route("/todos")
class Todos(typing.Protocol):
    # GET /todos/1: id comes from the path
    @dubbo.get("/{id}")
    async def get(self, id: int) -> Todo: ...

    # GET /todos?done=false&limit=5: simple values come from the query
    @dubbo.get("/")
    async def find(
        self,
        done: bool | None = None,
        # Must be between 1 and 100
        limit: typing.Annotated[int, dubbo.Query(ge=1, le=100)] = 20,
    ) -> list[Todo]: ...

    # POST /todos: an object comes from the JSON body
    @dubbo.post("/", status_code=201)
    async def add(self, todo: NewTodo) -> Todo: ...
```

There is a decorator for each HTTP method: `@dubbo.get`, `@dubbo.post`, `@dubbo.put`, `@dubbo.patch` and `@dubbo.delete`. Dubbo takes each parameter from the place that its type suggests:

| Parameter | Taken from |
|---|---|
| Its name is in the path, such as `{id}` | The path |
| Simple value: `int`, `str`, `bool`, an enum and so on | The query |
| Anything else, such as a dataclass | The JSON body |

To take a parameter from elsewhere, say so in its type, as `limit` does above: `dubbo.Path`, `dubbo.Query`, `dubbo.Header`, `dubbo.Cookie`, `dubbo.Body` or `dubbo.Form`. They also accept rules such as `ge` (at least) and `max_length`. The rules are only checked for plain HTTP requests, and not for calls from Dubbo consumers.

Two more details:

- A unary method without a route is still reachable, at `/todos/{method}` in this example, or at `/{interface}/{method}` if the class has no `@dubbo.route`.
- Streaming methods can't have routes, and can't be called over plain HTTP.

## Turn on HTTP access {#enable}

HTTP access is off by default, so services don't become public by accident. Turn it on in the provider:

```python
from dubbo import Dubbo
from dubbo.config import (
    ApplicationConfig,
    ProtocolConfig,
    ProviderConfig,
    RestConfig,
    TripleConfig,
)

# Answer plain HTTP requests
rest = RestConfig(enabled=True)
app = Dubbo(
    application=ApplicationConfig(name="rest-server"),
    # on the same port as Triple
    protocols={"tri": ProtocolConfig(port=50051, triple=TripleConfig(rest=rest))},
    # Let Dubbo consumers send the same Python types, as JSON
    provider=ProviderConfig(serialization="json"),
)
app.export(TodosImpl())
```

`TodosImpl` implements the service as usual. Now call it with `curl`:

```console
$ curl localhost:50051/todos/1
{"id":1,"title":"Read the samples","done":true}
$ curl -X POST localhost:50051/todos -H 'content-type: application/json' -d '{"title":"Try curl"}'
{"id":2,"title":"Try curl","done":false}
$ curl 'localhost:50051/todos?done=false'
[{"id":2,"title":"Try curl","done":false}]
```

Dubbo consumers keep calling the same service over Triple with `app.refer(Todos, ...)`.

## Return errors {#errors}

Raise `RpcError`, [as in any service](../errors-and-timeouts/#fail). HTTP callers get the matching HTTP status, such as 404 for `NOT_FOUND`, and a JSON body with the message: `{"detail": "..."}`. If a parameter is missing or invalid, Dubbo answers with 422 by itself.

When you need a particular HTTP status, body or header, raise `HTTPError` instead:

```python
raise dubbo.HTTPError(409, detail="already done", headers={"retry-after": "5"})
```

Dubbo and gRPC callers receive it as an `RpcError`, so one implementation serves both kinds of callers. Most HTTP statuses have no counterpart there: 409 becomes `UNKNOWN`, for example. If these callers need to tell failures apart, raise `RpcError`.

## Offer documentation, and allow browsers {#openapi}

Dubbo can generate an OpenAPI document from the routes and types. Extend the `RestConfig` from above:

```python
from dubbo.config import CorsConfig, OpenAPIConfig

rest = RestConfig(
    enabled=True,
    # Serve the OpenAPI document and Swagger UI
    openapi=OpenAPIConfig(enabled=True, info_title="Todos"),
    # Let pages from this site call the service in a browser
    cors=CorsConfig(allowed_origins=("https://app.example",)),
)
```

Open `http://localhost:50051/dubbo/openapi/swagger-ui/` to read the documentation and try the methods. The document itself is at `/dubbo/openapi/openapi.json`, for example to generate clients from it.

The `cors` setting is only needed if pages from another site call the service. Browsers block such calls unless the service allows them. By default, they may use `GET`, `HEAD` and `POST`. For other methods, set `allowed_methods`.

## Declare routes in a `.proto` file {#proto}

In [IDL mode](../service-definition/#protobuf), write the routes in the `.proto` file, with the same `google.api.http` option that gRPC gateways use:

```protobuf
rpc SayHello(HelloRequest) returns (HelloReply) {
  option (google.api.http) = {
    // GET /v1/greetings/Alice: name comes from the path
    get: "/v1/greetings/{name}"
    additional_bindings {
      // POST /v1/greetings: the whole message comes from the JSON body
      post: "/v1/greetings"
      body: "*"
    }
  };
}
```

The file must import `google/api/annotations.proto`. The [18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest) sample has the complete file and the command that generates the code.

## Use HTTP/3 {#http3}

Triple normally runs over HTTP/2. It can also run over HTTP/3, which is based on QUIC. With HTTP/3, a lost packet delays only the call that it belongs to, not all calls on the connection, which helps on unreliable networks.

Install the extra in the provider and in the consumer:

```shell
pip install "apache-dubbo[http3]"
```

Turn HTTP/3 on in the provider, with a certificate as described in [TLS](../security/#tls):

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, Http3Config, ProtocolConfig, TLSConfig, TripleConfig

http3 = Http3Config(enabled=True)
app = Dubbo(
    application=ApplicationConfig(name="http3-server"),
    # HTTP/2 on TCP port 50051, and HTTP/3 on UDP port 50051
    protocols={"tri": ProtocolConfig(port=50051, triple=TripleConfig(http3=http3))},
    # HTTP/3 is always encrypted, so it needs a certificate
    tls=TLSConfig(certfile="server.pem", keyfile="server.key"),
)
```

Turn it on in the consumer too:

```python
from dubbo import Dubbo
from dubbo.config import ConsumerConfig, Http3Config, TLSConfig, TripleConfig

app = Dubbo(
    # The authority that issued the certificate of the provider
    tls=TLSConfig(cafile="ca.pem"),
    consumer=ConsumerConfig(triple=TripleConfig(http3=Http3Config(enabled=True))),
)
```

The consumer starts with HTTP/2. When the provider says that it offers HTTP/3, the consumer connects in the background and uses it for new calls. If HTTP/3 doesn't get through, for example because a firewall blocks UDP, calls stay on HTTP/2.

## Full samples {#samples}

[18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest), [19_http3](https://github.com/apache/dubbo-python/tree/main/samples/basics/19_http3)
