---
description: Run code around every call with filters, and add your own extensions to the framework.
linkTitle: Filters and Extensions
title: Filters and Extensions
type: docs
weight: 10
---

Sooner or later, an application needs something that a framework doesn't do: checking signatures in your company's format, a special way of choosing providers, or a registry of your own. **In Dubbo, you add such things as extensions, and don't have to change the framework.**

Most applications need only one kind, the filter. The other kinds follow the same pattern.

| If you want to | See |
|---|---|
| Run your own code around every call | [Filters](#filters) |
| Refuse certain calls | [Refuse a call](#refuse) |
| Run a filter once per call, or once per try | [Choose where a filter runs](#where) |
| Share a connection or a counter between filters | [Scope](#share) |
| Add a file format, a registry or a load balancing strategy | [Extend other parts](#package) |
| Look up everything that can be extended | [All extension points](#extension-points) |

## Filters: run code around every call {#filters}

A filter wraps every call of a service. It can look at the request, stop it, and look at the result. Typical uses are authentication, metrics and logging. If you know middleware in FastAPI, interceptors in gRPC, or filters in another Dubbo language, this is the same idea.

![Filters wrap the service: a request passes through timing and api-key-check to the service, and the result passes back.](/imgs/python/en/filters.svg)

This filter logs how long each call takes:

```python
import logging
import time

from dubbo import Invocation, Invoke, Result
from dubbo.extension import extensions
from dubbo.filter import Filter
from dubbo.url import URL

logger = logging.getLogger(__name__)


class TimingFilter(Filter):
    # Created with the URL of the service, which carries its name and settings
    def __init__(self, url: URL) -> None:
        self.service = url.path

    # Runs for every call
    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        start = time.perf_counter()
        # Continue with the next filter, and in the end with the service
        result = await call_next(invocation)
        elapsed = (time.perf_counter() - start) * 1000
        logger.info("%s.%s took %.1f ms", self.service, invocation.method, elapsed)
        return result


# Give the filter a name, so that configuration can refer to it
extensions.register(Filter, "timing", TimingFilter)
```

Switch it on by its name:

```python
from dubbo.config import ProviderConfig

# Run the filter around every service of this application
app = Dubbo(provider=ProviderConfig(filters=("timing",)))
```

### Refuse a call {#refuse}

A filter decides whether a call goes on. This one lets only callers through that send the right API key as an [attachment](../context/#send):

```python
from dubbo import RpcError, Status


class ApiKeyCheckFilter(Filter):
    def __init__(self, url: URL) -> None:
        # The setting "api-key" of the service, see below
        self.key = url.parameters["api-key"]

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        if invocation.attachments.get("api-key") != self.key:
            # Return an error without calling call_next: the service never runs
            error = RpcError(Status.PERMISSION_DENIED, "a valid API key is required")
            return Result(error=error)
        return await call_next(invocation)


extensions.register(Filter, "api-key-check", ApiKeyCheckFilter)
```

Put both filters in the order in which they should run, and set the key:

```python
ProviderConfig(
    # Outermost first: timing also measures the time of the check
    filters=("timing", "api-key-check"),
    # Settings of your own, which filters read from the URL
    parameters={"api-key": "s3cret"},
)
```

### Choose where a filter runs {#where}

Filters work on both sides. On the consumer side, a call may be [tried more than once](../errors-and-timeouts/#retries), so there are two layers: `filters` run once for the call as a whole, and `attempt_filters` run again for each try, when the provider has been chosen:

![In the consumer, filters run once for each call, before the cluster. Attempt filters run for each try, after a provider is chosen. The provider runs its own filters for each call that arrives.](/imgs/python/en/filter-layers.svg)

For example, measure in `filters` how long your code waits in total, and in `attempt_filters` how long each provider takes. If you know Dubbo Java, they correspond to `ClusterFilter` and the `Filter` of the consumer.

| Set on | Setting | Runs |
|---|---|---|
| The provider: `ProviderConfig`, `ServiceConfig` | `filters` | Once for each call received |
| The consumer: `ConsumerConfig`, `ReferenceConfig` | `filters` | Once for each call, however often it is tried |
| The consumer: `ConsumerConfig`, `ReferenceConfig` | `attempt_filters` | Once for each try |

Dubbo creates a filter for each service and, in the consumer, for each provider, and creates it again when a rule changes the settings. To keep something for longer, or to use it in several filters, [put it in the scope](#share).

### Filters that come with Dubbo {#built-in}

Some features are filters that a setting turns on, so you don't have to write them: [`token`](../security/#token), [`executes`, `tps` and `actives`](../traffic-management/#limits), and [`accesslog`](../logging-and-shutdown/#accesslog).

## Scope: share data and connections {#share}

Extensions often need something that lives longer than they do. A filter that asks a permission system should reuse one HTTP client, instead of connecting for each call. A filter that counts calls needs one counter, although there are many filters.

In Python, you might reach for a global variable. But a process can run [several applications](../../architecture/#scope), and a connection belongs to the event loop in which it was opened. What you share should therefore belong to the application. Each application has a scope for this, which every extension reaches as `url.scope`. The scope opens before everything else in the application, and closes after everything else.

It offers two places, for two kinds of things:

| What you share | Use | Who closes it |
|---|---|---|
| Plain data, such as counters and caches | `url.scope.state`, a dictionary | Nobody; there is nothing to close |
| Anything with `async with`, such as clients, connection pools and background tasks | `await url.scope.share(key, factory)` | The scope, when the application stops |

### Share data with `state` {#state}

This filter counts the calls of each method in the whole application. Dubbo creates one filter for each service, so the filters take their counter from `state` instead of each creating its own:

```python
from collections import Counter


class CountFilter(Filter):
    def __init__(self, url: URL) -> None:
        # The first filter creates the counter, and all others get the same one
        self.calls = url.scope.state.setdefault((CountFilter,), Counter())

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        self.calls[invocation.method] += 1
        return await call_next(invocation)
```

The key starts with the class of the extension, so that two extensions never use the same one by accident. Entries stay until the application stops. So don't let them grow without limit, for example with one entry for each user.

### Share connections with `share()` {#shared-resources}

This filter asks a permission system over HTTP whether the user may call the method. All calls use one client, so its connections are reused:

```python
import httpx


def open_client() -> httpx.AsyncClient:
    return httpx.AsyncClient(base_url="http://permissions.example.com")


class PermissionFilter(Filter):
    def __init__(self, url: URL) -> None:
        self.scope = url.scope

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        # Opened by the first call, and the same client for all calls after it
        client = await self.scope.share((PermissionFilter,), open_client)

        user = invocation.attachments.get("user", "")
        response = await client.get("/permissions", params={"user": user})
        response.raise_for_status()
        if invocation.method not in response.json():
            error = RpcError(Status.PERMISSION_DENIED, f"{user} may not call {invocation.method}")
            return Result(error=error)
        return await call_next(invocation)
```

`share()` takes a key and a function that returns an async context manager. On the first request for the key, the scope enters it in a task of its own. Requests that arrive in the meantime wait, and then get the same object. If opening fails, the caller gets the exception, and the next request tries again. Resources close in the reverse order of opening, so one that uses another can do so until its end.

### Open resources only through `share()` {#why-share}

It may seem simpler to enter a resource yourself and store it in `state`. But `state` only stores objects, and doesn't know that one of them is open:

```python
# Don't do this
if "client" not in self.scope.state:
    client = httpx.AsyncClient(base_url="http://permissions.example.com")
    self.scope.state["client"] = await client.__aenter__()
```

This seems to work with a single call, and fails in three ways:

| What goes wrong | Why | With `share()` |
|---|---|---|
| Several clients are opened, and all but one are lost | While the first call waits in `__aenter__`, others find no client either, and open their own | One opens it, and the others wait |
| It is never closed | Nobody calls `__aexit__` on what is in a dictionary | The scope closes it |
| With some resources, calls fail or hang | See below | It is opened and closed in a task of the scope |

The third one is the least obvious. Many async resources run tasks in the background, for example to read from a connection or to send heartbeats, and use an AnyIO task group for that. A task group belongs to the task that enters it, and must be left in the same task. If a call enters it, the resource is tied to that call: when the call ends or times out, the resource is cancelled with it, or the call can't end properly. A resource that serves all calls must be held by a task that outlives them. That is what the scope provides.

For what belongs to your own code, such as the database of a service, you don't need the scope. Use [`lifespan`](../logging-and-shutdown/#lifespan), where you write `async with` yourself.

## Extend other parts {#package}

Everything that you choose by name in the configuration is an extension: `zookeeper://`, `loadbalance="random"`, `serialization="json"`, and even the protocol `tri`. You add your own in the same two steps: implement the class that Dubbo defines for that part, and give it a name.

For example, Dubbo reads YAML and JSON files, but not TOML. This class adds it:

```python
"""dubbo_toml.py"""

import tomllib

from dubbo.config import ConfigData, ConfigParseError, ConfigParser


class TomlParser(ConfigParser):
    # Turn the text of a file into a dict
    def loads(self, text: str, /) -> ConfigData:
        try:
            return tomllib.loads(text)
        except tomllib.TOMLDecodeError as error:
            raise ConfigParseError("invalid TOML configuration") from error
```

You could name it with `extensions.register`, as above, which is enough within one application. To use it in several applications, make it a Python package, and state the name in its `pyproject.toml`:

```toml
# The extension point: parsers of configuration files
[project.entry-points."apache_dubbo.config.parser"]
# The name, here the suffix of the file, and the class
toml = "dubbo_toml:TomlParser"
```

That is all. Wherever the package is installed, `Dubbo("server.toml")` works, without an import. Dubbo finds the package through the [entry points](https://packaging.python.org/en/latest/specifications/entry-points/) of Python, and loads it when the name is first used.

## All extension points {#extension-points}

| To add | Implement | Entry point group | Chosen by |
|---|---|---|---|
| A filter | `dubbo.filter.Filter` | `apache_dubbo.filter` | `filters`, `attempt_filters` |
| A load balancing strategy | `dubbo.cluster.LoadBalance` | `apache_dubbo.loadbalance` | `loadbalance` |
| A cluster fault tolerance strategy | `dubbo.cluster.Cluster` | `apache_dubbo.cluster` | `cluster` |
| A kind of routing | `dubbo.cluster.Router` | `apache_dubbo.router` | `routers` |
| A registry | `dubbo.registry.InterfaceRegistry`, `dubbo.registry.InstanceRegistry` | `apache_dubbo.interface_registry`, `apache_dubbo.instance_registry` | The start of the registry address |
| A configuration center | `dubbo.config_center.ConfigCenter` | `apache_dubbo.config_center` | The start of its address |
| A metadata center | `dubbo.metadata.MetadataReport` | `apache_dubbo.metadata_report` | The start of its address |
| A protocol | `dubbo.protocol.Protocol` | `apache_dubbo.protocol` | The name of the protocol |
| A serialization | `dubbo.serialization.Serialization` | `apache_dubbo.serialization` | `serialization` |
| A compression | `dubbo.compression.Compressor` | `apache_dubbo.compression` | `compressor` |
| A configuration file format | `dubbo.config.ConfigParser` | `apache_dubbo.config.parser` | The suffix of the file |

The docstring of each class says what an implementation must do. For the ideas behind extensions, see [Architecture](../../architecture/#microkernel).

## Full samples {#samples}

[14_filters](https://github.com/apache/dubbo-python/tree/main/samples/basics/14_filters), [15_extensions](https://github.com/apache/dubbo-python/tree/main/samples/basics/15_extensions)
