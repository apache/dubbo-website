---
description: "Call Dubbo Go services from Python, and Python services from Go."
linkTitle: Go
title: Go
type: docs
weight: 2
---

Dubbo Go and Dubbo for Python both use Triple with Protobuf by default. So the two only need to share the `.proto` file and the registry.

The rest works as between two Go applications:

| Between Go and Python | |
|---|---|
| Discovery | Both register at the [application level](../../tutorial/service-discovery/#mode), in ZooKeeper or Nacos |
| Service | Found by the name in the `.proto` file, together with [group and version](../../tutorial/service-discovery/#version-group) |
| Calls | Unary and [streaming](../../tutorial/streaming/) |
| Attachments | [Readable on both sides](../../interoperability/#attachments), so a trace ID passes through |
| Errors | [The same statuses](#errors) |

## Share the definition {#definition}

Copy the `.proto` file of the Go service, and [generate the Python code](../../tutorial/service-definition/#protobuf) from it. The name of the service is the `package` and `service` in the file. The option `go_package` only says where the Go code goes, so Python doesn't mind it.

## Call a Go service {#call}

```python
from dubbo import Dubbo, RpcError
from dubbo.config import ApplicationConfig, RegistryConfig

from greeter_dubbo import Greeter
from greeter_pb2 import HelloRequest

app = Dubbo(
    application=ApplicationConfig(name="python-client"),
    # The registry that the Go provider uses
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
)
greeter = app.refer(Greeter)

async with app:
    try:
        # Runs in the Go provider
        reply = await greeter.say_hello(HelloRequest(name="Alice"))
    except RpcError as error:
        # CodeInvalidArgument in Go is INVALID_ARGUMENT here
        print(error.status.name, error.message)
```

Dubbo Go registers at the [application level](../../tutorial/service-discovery/#mode) by default. Dubbo for Python finds such providers without any setting.

## Let Go call a Python service {#serve}

Implement the service as usual, serve it over Triple, and register it in the same registry:

```python
app = Dubbo(
    application=ApplicationConfig(name="python-server"),
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
    protocols={"tri": ProtocolConfig(port=50051)},
)
app.export(GreeterImpl())

async with app:
    await app.serve_forever()
```

The Go consumer finds it by its name, and needs no change.

## What to know about errors {#errors}

Statuses stay the same in both directions, so an `RpcError` with `NOT_FOUND` in Python is an error with `CodeNotFound` in Go.

Retries differ. Dubbo Go tries a failed call again whatever its status is, twice by default. Python does so only for `UNAVAILABLE`. If a method of your Python service must not run twice, set the retries in the Go consumer.

## Full sample {#samples}

[interop/go](https://github.com/apache/dubbo-python/tree/main/samples/interop/go)
