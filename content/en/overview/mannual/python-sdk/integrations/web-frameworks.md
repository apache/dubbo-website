---
description: "Call Dubbo services from FastAPI, Starlette, Litestar and other ASGI applications."
linkTitle: Web Frameworks
title: Web Frameworks
type: docs
weight: 1
---

A web framework is good at serving browsers and apps over HTTP. The data that they need often comes from several services behind it. The two share the work: the web framework handles the HTTP interface and the login, and Dubbo handles the calls to the services, with discovery, load balancing, timeouts and retries:

![The browser talks HTTP to a web application, which contains a Dubbo consumer that calls the user and recommendation services.](/imgs/python/en/fastapi.svg)

Most asynchronous web frameworks in Python follow [ASGI](https://asgi.readthedocs.io/), the standard interface between a framework and the server that runs it, such as Uvicorn. ASGI also covers startup and shutdown, which it calls the lifespan. Dubbo therefore connects to all of them at the same points:

| In the web framework | Use it to |
|---|---|
| [Lifespan](#call) | Start and stop Dubbo |
| Endpoint | [Call services](#call), and [combine their results](#combine) |
| [Middleware](#identity) | Tell the services who is signed in, and the trace ID |
| [Exception handler](#errors) | Turn a failed call into an HTTP response |

The examples use FastAPI. For the others, see [Other web frameworks](#others).

## Call services from endpoints {#call}

Run Dubbo in the lifespan, and call the services in your endpoints:

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from dubbo import Dubbo
from dubbo.config import ApplicationConfig
from fastapi import FastAPI

from shop import REGISTRIES, User, Users

# Created once, and shared by all requests
dubbo_app = Dubbo(application=ApplicationConfig(name="shop-gateway"), registries=REGISTRIES)
users = dubbo_app.refer(Users)


# FastAPI runs this when the server starts and stops
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    # Dubbo starts before the first request, and stops after the last
    async with dubbo_app:
        yield


app = FastAPI(lifespan=lifespan)


@app.get("/users/{user_id}")
async def get_user(user_id: int) -> User:
    # An ordinary Dubbo call
    return await users.get_user(user_id)
```

The `Dubbo` object belongs to the process, not to a request. Starting one connects to the registry and the providers, which takes far longer than a call. Once it runs, all requests share its connections, and can make calls at the same time.

Write the endpoints as `async def`, because the calls run in the event loop. If a service is defined in a `.proto` file, its methods return Protobuf messages, which FastAPI can't turn into JSON. Return your own type, or a dict from `google.protobuf.json_format.MessageToDict()`.

If the server starts several worker processes, each has its own `Dubbo` object, and appears in the registry as a consumer of its own.

## Combine several services {#combine}

A page often needs data from several services. Called one after another, their times add up. Called at the same time, the page takes only as long as the slowest of them.

The parts of a page also differ in importance. Without the user, there is no page. Without recommendations, it is still useful. The settings of each reference express this:

```python
import asyncio

from dubbo.config import ReferenceConfig

from shop import Recommendations

# The page is useful without recommendations: if they fail, get None instead of an error, and start without them
recommendations = dubbo_app.refer(Recommendations, config=ReferenceConfig(cluster="failsafe", check=False))


@app.get("/home/{user_id}")
async def home(user_id: int) -> dict[str, object]:
    # Both calls run at the same time
    user, items = await asyncio.gather(
        users.get_user(user_id),
        recommendations.for_user(user_id),
    )
    return {"user": user, "recommendations": items or []}
```

A timeout for each service keeps a slow one from holding up the page. For more on this, see [Errors, timeouts and retries](../../tutorial/errors-and-timeouts/) and [Cluster fault tolerance](../../tutorial/traffic-management/#cluster).

## Pass on who is signed in {#identity}

The web application knows who is signed in, and the services behind it need to know it too, for example to check permissions. Set it once in a middleware, and you don't have to pass it to every call:

```python
import uuid
from collections.abc import Awaitable, Callable

import dubbo
from fastapi import Request, Response


@app.middleware("http")
async def identify(request: Request, call_next: Callable[[Request], Awaitable[Response]]) -> Response:
    # Find the logs of this request in every service
    attachments = {"trace-id": uuid.uuid4().hex}
    # Your own function, which checks the session or the access token, and returns the user ID
    if user := signed_in_user(request):
        attachments["user"] = user
    # All Dubbo calls that are made for this request carry them
    with dubbo.outgoing(attachments):
        return await call_next(request)
```

The services read it with [`dubbo.incoming()`](../../tutorial/context/#read), and Python services pass it on to the services that they call. Take the user from the verified login, and never from a header that the browser can set freely. The services trust what your application tells them.

## Turn failures into HTTP responses {#errors}

When a Dubbo call fails, it raises `RpcError`, and FastAPI would answer with 500. The client then can't tell a wrong ID from a service that is down. Translate the status once for all endpoints:

```python
from dubbo import RpcError, Status
from fastapi import Request
from fastapi.responses import JSONResponse

# Which HTTP status to answer with when a Dubbo call fails
HTTP_STATUSES = {
    Status.INVALID_ARGUMENT: 400,
    Status.UNAUTHENTICATED: 401,
    Status.PERMISSION_DENIED: 403,
    Status.NOT_FOUND: 404,
    Status.ALREADY_EXISTS: 409,
    Status.FAILED_PRECONDITION: 409,
    Status.RESOURCE_EXHAUSTED: 429,
    Status.UNAVAILABLE: 503,
    Status.DEADLINE_EXCEEDED: 504,
}


@app.exception_handler(RpcError)
async def rpc_error(request: Request, error: RpcError) -> JSONResponse:
    if error.status in HTTP_STATUSES:
        return JSONResponse({"detail": error.message}, status_code=HTTP_STATUSES[error.status])
    # The message of any other error may contain internal details, so don't show it
    return JSONResponse({"detail": "The service failed"}, status_code=502)
```

The mapping tells clients what they can do: correct the request after a 4xx status, or try again later after 503 and 504. A failed service becomes 502, because the web application itself is working.

## Other web frameworks {#others}

Calls, attachments and errors work in the same way everywhere. What differs is where the framework lets you run code around its lifetime:

{{< tabpane text=true persist=disabled >}}
{{% tab header="Starlette" %}}
```python
@asynccontextmanager
async def lifespan(app: Starlette) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


app = Starlette(routes=routes, lifespan=lifespan)
```
{{% /tab %}}
{{% tab header="Litestar" %}}
```python
@asynccontextmanager
async def lifespan(app: Litestar) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


# A list, because Litestar accepts several
app = Litestar(route_handlers, lifespan=[lifespan])
```
{{% /tab %}}
{{% tab header="Quart" %}}
```python
app = Quart(__name__)


@app.while_serving
async def run_dubbo() -> AsyncIterator[None]:
    async with dubbo_app:
        yield
```
{{% /tab %}}
{{% tab header="aiohttp" %}}
```python
# aiohttp has its own server instead of ASGI, and the same kind of hook
async def run_dubbo(app: web.Application) -> AsyncIterator[None]:
    async with dubbo_app:
        yield


app = web.Application()
app.cleanup_ctx.append(run_dubbo)
```
{{% /tab %}}
{{< /tabpane >}}

For a framework that isn't listed, look for the place where its documentation opens a database pool. Dubbo belongs in the same place.

## Serve HTTP without a web framework {#without}

If your endpoints would only pass requests on to a service, you may not need a web application in between. Dubbo can [serve the methods over HTTP](../../tutorial/http/) itself:

| You need | Use |
|---|---|
| JSON access to the methods of a service, with OpenAPI | [Dubbo alone](../../tutorial/http/) |
| Pages, logins, file uploads, or answers put together from several services | A web framework in front of Dubbo |

## Full sample {#samples}

[integrations/fastapi](https://github.com/apache/dubbo-python/tree/main/samples/integrations/fastapi)
