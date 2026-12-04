---
description: Control what Dubbo logs, open resources with the application, and stop without failing running calls.
linkTitle: Logging and Graceful Shutdown
title: Logging and Graceful Shutdown
type: docs
weight: 11
---

Once an application runs in production, three things matter that play no part while you write it: seeing what it does, opening and closing its resources at the right time, and replacing it with a new version while calls are running.

| If you want to | See |
|---|---|
| See what Dubbo is doing | [See what Dubbo does](#logging) |
| Know which calls are served, and how long they take | [Log every call](#accesslog) |
| Find everything that was logged for one request | [Find all log lines of one request](#trace-id) |
| Open a database before the first call, and close it after the last | [Open a database with the application](#lifespan) |
| Release a new version without failed calls | [Stop without failing calls](#shutdown) |

## See what Dubbo does {#logging}

Dubbo uses the `logging` module of Python, and leaves its setup to you. If your application already configures logging, the messages of Dubbo appear there. If not, this is enough:

```python
import logging

# Show what Dubbo and your application do
logging.basicConfig(level=logging.INFO)
# Show more about one part, here registration and discovery
logging.getLogger("dubbo.registry").setLevel(logging.DEBUG)
```

All loggers of Dubbo start with `dubbo`, so you can set their level separately from yours.

## Log every call {#accesslog}

To see which calls a provider serves, and how long they take, turn on the access log:

```python
from dubbo.config import ProviderConfig

app = Dubbo(provider=ProviderConfig(accesslog=True))
```

Each call is then one line:

```text
INFO dubbo.accesslog: org.apache.dubbo.samples.Greeter SayHello OK 0.1ms
```

The line is written to the logger `dubbo.accesslog`. If your logs are structured, for example as JSON, use the fields that each record has: `service`, `group`, `version`, `method`, `status` and `duration_ms`.

## Find all log lines of one request {#trace-id}

When many calls run at once, their log lines are mixed. If callers send a trace ID as an [attachment](../context/), you can add it to every line that is logged while the call is served, and then search for it:

```python
import logging

import dubbo


# Adds the trace ID of the current call to each log record
class TraceIdFilter(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        try:
            record.trace_id = dubbo.incoming().attachments.get("trace-id")
        except LookupError:
            # Logged outside a call, for example at startup
            record.trace_id = None
        return True


handler = logging.StreamHandler()
# On the handler, the filter also sees the records of Dubbo itself
handler.addFilter(TraceIdFilter())
handler.setFormatter(logging.Formatter("%(levelname)s [%(trace_id)s] %(name)s: %(message)s"))
logging.basicConfig(level=logging.INFO, handlers=[handler])
```

Now each line shows the trace ID of its call, including the lines that Dubbo writes. The [06_logging](https://github.com/apache/dubbo-python/tree/main/samples/basics/06_logging) sample goes further: it writes JSON, uses a separate thread so that slow output doesn't delay calls, and shows the same with structlog and loguru.

## Open a database with the application {#lifespan}

Services often need something that must be opened first and closed at the end, such as a pool of database connections. Give the application a `lifespan`, which works as in FastAPI: the code before `yield` runs at startup, and the code after it when the application stops.

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from dubbo import Dubbo
from dubbo.config import ApplicationConfig


class GreeterImpl(GreeterServicer):
    database: Database

    async def say_hello(self, request: HelloRequest) -> HelloReply:
        title = await self.database.find_title(request.name)
        return HelloReply(message=f"Hello, {title} {request.name}!")


greeter = GreeterImpl()


@asynccontextmanager
async def lifespan(app: Dubbo) -> AsyncIterator[None]:
    # Before the first call arrives
    greeter.database = await Database.connect()
    try:
        # The application serves calls here
        yield
    finally:
        # After the last call has finished
        await greeter.database.close()


app = Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    lifespan=lifespan,
)
app.export(greeter)
```

Dubbo makes sure of the order. The database is open before the first call arrives, and closes after the last one has finished.

## Stop without failing calls {#shutdown}

With each release, you stop a provider while consumers are still calling it. If it just exited, its running calls would fail, and so would new ones from consumers that don't know yet. So Dubbo stops step by step:

![Stopping: leave the registry, keep serving for 3 seconds, finish the running calls, then close connections. All within 10 seconds by default.](/imgs/python/en/shutdown.svg)

Stopping begins when the process receives SIGINT, which Ctrl+C sends, or SIGTERM, which platforms such as Kubernetes send:

1. The provider leaves the registry, and tells the connected consumers that it is stopping.
2. It serves calls for another 3 seconds, so that consumers have time to switch to other providers. Without a registry, this step is skipped. You can change the time with `unregister_wait`.
3. It accepts no new calls, and finishes those that are running.
4. It leaves `lifespan`, and closes its connections.

You get this by using `serve_forever()` inside `async with app`, as in the [quick start](../../quick-start/#provider). There is nothing to configure, unless your calls take long. In total, stopping may take 10 seconds, after which Dubbo cancels the calls that still run. To allow more:

```python
from dubbo.config import ShutdownConfig

# Calls may run for up to a minute, so allow more time than the default 10 seconds
app = Dubbo(shutdown=ShutdownConfig(grace=70))
```

If something else stops your processes, such as Kubernetes, make sure that it waits longer than `grace` before it kills them. In Kubernetes, the setting is `terminationGracePeriodSeconds`, and a [gRPC health check](../../interoperability/grpc/) can tell it when a provider is ready. While you develop, press Ctrl+C a second time to stop at once.

On Windows, `serve_forever()` doesn't handle these two signals. There, the application runs until its task is cancelled, and then stops at once.

## Full samples {#samples}

[06_logging](https://github.com/apache/dubbo-python/tree/main/samples/basics/06_logging), [07_graceful_shutdown](https://github.com/apache/dubbo-python/tree/main/samples/basics/07_graceful_shutdown)
