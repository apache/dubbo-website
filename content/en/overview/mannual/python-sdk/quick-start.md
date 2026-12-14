---
aliases:
    - /en/docs3-v2/python-sdk/quick-start/
    - /en/overview/quickstart/python/
description: Make a local RPC with asyncio and the Dubbo protocol
linkTitle: Quick start
title: Publish and call a service in Python
type: docs
weight: 1
---

Run two Python processes on one machine. They call `example.Greeter` directly over the Dubbo protocol with the built-in Hessian 2 serializer. No registry is required.

## Install the SDK

This manual describes the beta API on [dubbo-python main](https://github.com/apache/dubbo-python/tree/main). Use Python 3.11 or later. Install from source as shown to get the configuration and Triple features used here. If installing `apache-dubbo` from PyPI, check which APIs your release includes.

```sh
git clone --branch main https://github.com/apache/dubbo-python.git
cd dubbo-python
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
```

## Define a contract

Save the three files in the same directory. Both processes import `greeter.py`. The fully qualified name identifies the remote interface and the type hints describe the arguments and result.

```python
import typing
import dubbo

@dubbo.service("example.Greeter")
class Greeter(typing.Protocol):
    async def greet(self, name: str) -> str: ...
```

## Start the provider

Register the implementation in `server.py`. Entering `async with` starts the application. Press Ctrl+C to leave the context and release the listener and other resources.

```python
import asyncio
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig
from greeter import Greeter

class Hello(Greeter):
    async def greet(self, name: str) -> str:
        return f"Hello, {name}!"

async def main():
    app = Dubbo(
        application=ApplicationConfig(name="greeter-provider"),
        protocols={"dubbo": ProtocolConfig(host="127.0.0.1", port=20880)},
    )
    app.export(Hello())
    async with app:
        await app.serve_forever()

asyncio.run(main())
```

Run `python server.py` and leave it running. This listener binds only to loopback.

## Call the service

Save the following as `client.py`. In another terminal, activate the same virtual environment in the same directory and run `python client.py`.

```python
import asyncio
from dubbo import Dubbo
from greeter import Greeter

async def main():
    app = Dubbo()
    greeter = app.refer(Greeter, url="dubbo://127.0.0.1:20880")
    async with app:
        print(await greeter.greet("Ada"))

asyncio.run(main())
```

Expect `Hello, Ada!`. If the connection is refused, check the server process and port 20880. If the service cannot be found, compare the fully qualified interface name, protocol, group and version.

## Migrate earlier examples

- Declare a typed contract, register an instance with `app.export(implementation)` and get a proxy with `app.refer(Contract)`. Declare both before startup and `await` calls inside the application context. In a web framework, manage one instance in the existing event loop during startup and shutdown.
- Regenerate older stubs from the original IDL using the [new Protobuf plugin](../streaming/). A `tri://` URL also requires a Triple listener on the provider.
- Replace the direct URL with [registry discovery](../service-discovery/) or [select different Triple representations](../custom-serialization/) on the same port.

[Complete two-process example](https://github.com/apache/dubbo-python/tree/main/samples/basics/01_hello_world)
