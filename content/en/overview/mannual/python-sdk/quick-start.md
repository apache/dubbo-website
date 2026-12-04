---
aliases:
    - /en/docs3-v2/python-sdk/quick-start/
    - /en/overview/quickstart/python/
description: Write a provider and a consumer in Python, then connect them through a registry.
linkTitle: Quick Start
title: Quick Start
type: docs
weight: 2
---

In this guide you write a small service and call it from another program. There are three parts, which have the same names in every Dubbo language:

- The **service definition** states which methods a service has. Both sides share it, as they share an interface in Java or a `.proto` file in gRPC.
- The **provider** implements the service and serves it.
- The **consumer** calls it.

At first the consumer knows the address of the provider. Then you add a registry, so that it finds the provider by itself.

You need Python 3.11 or later, and Docker for the part with the registry.

## Install Dubbo {#install}

```shell
pip install "apache-dubbo[protoc]"
```

The `protoc` extra adds the tool that generates code from a `.proto` file.

## Define the service {#define}

Create `greeter.proto`. It says that the service `Greeter` has one method, `SayHello`, which takes a name and returns a message:

```protobuf
syntax = "proto3";

// Other applications find the service by the name org.apache.dubbo.samples.Greeter
package org.apache.dubbo.samples;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

Generate the Python code from it:

```shell
python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. greeter.proto
```

You get the messages in `greeter_pb2.py`, with their types for your editor in `greeter_pb2.pyi`, and the service in `greeter_dubbo.py`. The service consists of two classes: `GreeterServicer`, which the provider implements, and `Greeter`, which the consumer calls.

## Write the provider {#provider}

Create `server.py` in the same directory. It implements the method, which is called `say_hello` in Python, and hands the implementation to a Dubbo application, which serves it:

```python
import asyncio

from dubbo import Dubbo
from dubbo.config import ApplicationConfig

from greeter_dubbo import GreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


# The implementation of the service
class GreeterImpl(GreeterServicer):
    async def say_hello(self, request: HelloRequest) -> HelloReply:
        return HelloReply(message=f"Hello, {request.name}!")


async def main() -> None:
    # Create the application and name it. It serves port 50051 by default.
    app = Dubbo(application=ApplicationConfig(name="greeter-server"))
    # Choose the implementation to serve
    app.export(GreeterImpl())

    # Entering the block starts the application, and leaving it stops it
    async with app:
        print("Serving on port 50051; press Ctrl+C to stop")
        # Wait here until Ctrl+C
        await app.serve_forever()


if __name__ == "__main__":
    asyncio.run(main())
```

## Write the consumer {#consumer}

Create `client.py`. The consumer is a Dubbo application too. It exports nothing, and refers to the service instead:

```python
import asyncio

from dubbo import Dubbo

from greeter_dubbo import Greeter
from greeter_pb2 import HelloRequest


async def main() -> None:
    app = Dubbo()
    # An object with the methods of Greeter, which calls the provider at this address
    greeter = app.refer(Greeter, url="tri://127.0.0.1:50051")

    async with app:
        # Looks like a local call, and runs in the provider
        reply = await greeter.say_hello(HelloRequest(name="Dubbo"))
        print(reply.message)


if __name__ == "__main__":
    asyncio.run(main())
```

## Run it {#run}

Start the provider, and leave it running:

```console
$ python server.py
Serving on port 50051; press Ctrl+C to stop
```

In another terminal, run the consumer:

```console
$ python client.py
Hello, Dubbo!
```

The consumer sent the name `Dubbo` over the network, the provider ran `say_hello`, and the result came back. The call used Triple, the protocol that Dubbo recommends. It runs over HTTP/2 and is compatible with gRPC.

## Find the provider through a registry {#registry}

An address in the code is fine for a first try. In production, providers run on many machines and come and go with each deployment. A registry keeps track of them: each provider registers its address when it starts, and consumers look up the addresses by the name of the service. The calls themselves go directly from consumer to provider, not through the registry:

![The provider registers its address, the consumer gets it from the registry, and then calls the provider directly.](/imgs/python/en/registry.svg)

1. Stop the provider with Ctrl+C, and install support for ZooKeeper:

   ```shell
   pip install "apache-dubbo[zookeeper]"
   ```

   Start a ZooKeeper server in another terminal, and leave it running:

   ```shell
   docker run --rm -p 127.0.0.1:2181:2181 zookeeper:3.9.5
   ```

2. In `server.py`, replace the import from `dubbo.config` and the `app = Dubbo(...)` statement:

   ```python
   from dubbo.config import ApplicationConfig, RegistryConfig

   app = Dubbo(
       application=ApplicationConfig(name="greeter-server"),
       # New: on start, register the services of this application here
       registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
   )
   ```

3. In `client.py`, add the import, and replace the `app` and `greeter` statements:

   ```python
   from dubbo.config import ApplicationConfig, RegistryConfig

   app = Dubbo(
       # New: an application that uses a registry needs a name
       application=ApplicationConfig(name="greeter-client"),
       # New: the same registry as the provider
       registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
   )
   # Changed: no url, so the address comes from the registry
   greeter = app.refer(Greeter)
   ```

Run `server.py` and `client.py` again as before. The greeting is the same, but now the consumer found the provider through ZooKeeper. If you start more providers on other ports, its calls are spread across them.

When you stop the provider on Linux or macOS, it now takes about 3 seconds longer. It leaves the registry first, and keeps serving for a moment so that consumers have time to move to other providers.

## Next steps {#next}

You now have a provider, a consumer and a registry. From here, take it step by step:

1. [Define services](../tutorial/service-definition/): more methods and types, definitions in plain Python, and tests.
2. [Tutorial](../tutorial/): streaming, errors and timeouts, configuration, and the other topics one by one.
3. [Interoperability](../interoperability/) and [Integrations](../integrations/): connect to Java, Go and gRPC, or call services from a web application or an agent.
