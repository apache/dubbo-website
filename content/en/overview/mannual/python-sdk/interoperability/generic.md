---
description: "Call a service without its definition."
linkTitle: Generic Calls
title: Generic Calls
type: docs
weight: 4
---

A gateway, an admin console or a test tool calls services that it didn't know when it was written. It can't have a definition for each of them. A generic call takes the names as text instead, and the data as plain Python values.

**A generic call is needed only where the service isn't known in advance.** If it is, a service definition is the better choice:

| | With a service definition | Generic call |
|---|---|---|
| Suits | Applications that call certain services | Gateways, consoles, test tools |
| Names and types | Checked by your editor, and when the application starts | Checked by the provider, when the call arrives |
| Data | Your own classes | Dicts, lists and simple values |
| Calls | Unary and streaming | Unary |

**Generic calls are for services in [non-IDL mode](../../tutorial/service-definition/#python-types)** that use Hessian2, such as those defined by a Java interface. Services of a Python provider that have a `.proto` file don't accept them. For these, gRPC tools can [read the definition from the provider](../grpc/#tools).

Everything else is the same. A generic reference finds its providers through the registry, takes the same settings, and raises the same errors.

## Generic calls {#call}

Name the service, the method and the types:

```python
# Only the name of the service, and no definition. This Java provider serves the Dubbo protocol.
users = app.refer_generic(
    "org.apache.dubbo.samples.UserService",
    url="dubbo://127.0.0.1:20880",
)

async with app:
    # Method name, arguments, and the Java types of the parameters
    user = await users.call("getUser", 1, types=["long"])
```

The types are those of the Java method, such as `long`, `java.lang.String`, `java.util.List` or the full name of a class. Java needs them to choose between methods with the same name. If there is only one method with this name, you can leave them out.

## Objects {#objects}

The result is plain data too, here a dict with the fields of the user, under their Java names, and the Java class under `class`. To pass an object, write it as a dict:

```python
await users.call(
    "updateUser",
    # An object is a dict; "class" names its Java class
    {"class": "org.apache.dubbo.samples.User", "id": 1, "name": "Alice"},
    types=["org.apache.dubbo.samples.User"],
)
```

Python providers accept generic calls as well: over the Dubbo protocol, and over Triple if the service uses `hessian2`.

## Example: a command-line console {#console}

This program calls any method of any service in the registry. Service, method and arguments come from the command line, so it never has to be changed for a new service:

```python
import asyncio
import json
import sys

from dubbo import Dubbo, RpcError
from dubbo.config import ApplicationConfig, RegistryConfig


async def main(service: str, method: str, arguments: str) -> None:
    app = Dubbo(
        application=ApplicationConfig(name="dubbo-console"),
        registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    )
    # The service is only known when the program runs
    target = app.refer_generic(service)

    async with app:
        try:
            result = await target.call(method, *json.loads(arguments))
        except RpcError as error:
            print(f"{error.status.name}: {error.message}")
        else:
            print(json.dumps(result, ensure_ascii=False, indent=2, default=str))


# python console.py org.apache.dubbo.samples.UserService getUser '[1]'
asyncio.run(main(*sys.argv[1:]))
```

A gateway or an admin console works in the same way, and takes these names from an HTTP request or a form. Because such a program can reach every service, control who may use it, and which services it may call.

## Full sample {#samples}

[17_generic](https://github.com/apache/dubbo-python/tree/main/samples/basics/17_generic)
