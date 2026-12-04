---
description: "The ideas behind Dubbo for Python: a microkernel with extensions, a small core, URLs, application scope and structured concurrency."
linkTitle: Architecture
title: Architecture
type: docs
weight: 7
---

An RPC framework has to do many things that change independently of each other: new protocols appear, companies use different registries, and each application has rules of its own. The ideas below keep these changes apart. Knowing them helps you to predict how the framework behaves, and to write extensions that fit in.

Some of them are common to Dubbo in all languages. Others come from Python:

| Idea | From | What you gain |
|---|---|---|
| [Microkernel and extensions](#microkernel) | Dubbo | You can replace or add any part |
| [URL as the bus](#url) | Dubbo | All parts, in all languages, share one form of settings |
| [Small core](#small-core) | Python | You install only what you use |
| [Application scope](#scope) | Python | An application is an ordinary object, without global singletons |
| [Structured concurrency](#structured-concurrency) | Python | Nothing is left behind when an application stops |
| [Dubbo on the wire, Python in code](#pythonic) | Both | Interoperability, with an API that follows Python |

## Microkernel and extensions {#microkernel}

The framework consists of a small kernel and the extensions around it. The kernel specifies **what** has to happen, and in which order. **How** each thing is done is up to an extension:

![Three layers. At the top, your code: service definitions, implementations and configuration. In the middle, extensions: traffic management, registration and configuration, communication, and filters or your own. At the bottom, the microkernel: call model, lifecycle, extension lookup and application scope.](/imgs/python/en/microkernel.svg)

| Step | The kernel specifies | An extension decides |
|---|---|---|
| Serving | A service is registered only once it can be called. On stopping, it is unregistered first, and finishes its calls afterwards | How to listen, and how to write to ZooKeeper or Nacos |
| Discovery | A consumer always has the current list of providers | Where the list comes from, and how changes are noticed |
| Choosing | Routing narrows the list down, load balancing picks one, and the cluster decides what happens if it fails | By which rule to pick, and whether to try again |
| Communication | A call has a method, arguments and attachments, and ends in a value or an error | Which bytes are sent, and over which connection |

So the kernel requires that services are registered, but not where. It requires that a call reaches the provider, but not over which protocol. This division is what makes a part replaceable: a new registry has to fulfill what the kernel specifies, and everything else keeps working.

### How an extension is found {#lookup}

Each kind of extension has an interface, and each implementation has a name. Wherever the framework needs one, it does the same thing:

```python
# The name comes from the URL: ...?loadbalance=roundrobin
name = url.parameters.get("loadbalance", "random")
# Find the class registered under this name, import it if needed, and create it from the URL
balancer = extensions.get(LoadBalance, name)(url)
```

The built-in implementations are registered in the same way as those that you write. `random` and `zookeeper` are entries in the package of Dubbo, as yours are entries in your package. There is no separate, internal way. Whatever a built-in extension can do, yours can do as well.

### How a call passes through them {#call}

A request goes down through the layers of the consumer, crosses the network, and goes up through those of the provider. The response takes the same way back:

![A request goes down the layers of the consumer: your call, filters, cluster with routing and load balancing, attempt filters, protocol, serialization, transport. It crosses the network and goes up the layers of the provider to your service. The response takes the same way back.](/imgs/python/en/call-path.svg)

From the filters to the protocol, every layer has the same form. It takes an `Invocation`, which holds the method, the arguments and the attachments, and returns a `Result`, which holds the value or the error. Between the two, it calls the next layer. Because all layers look alike from the outside, they can be combined freely:

- A filter works with every protocol, because it sees an `Invocation`, and not bytes.
- The cluster can try again by calling the layer below once more, with another provider.
- A new protocol only has to send an `Invocation` and return a `Result`. Load balancing, retries and filters lie above it, and work without a change.

To write an extension, see [Filters and extensions](../tutorial/extensibility/).

## URL as the bus {#url}

The parts of the framework must learn their settings from somewhere. If each had its own configuration class, the kernel would have to know all of them, including those of extensions that don't exist yet. Dubbo uses one form for everything instead, the URL. This one says that the service `Greeter`, version 1.0.0, is available over Triple at this address, with a timeout of 1000 milliseconds and a weight of 200:

```text
tri://10.0.0.5:50051/Greeter?version=1.0.0&timeout=1000&weight=200
```

Configuration turns into URLs when the application starts. From then on, the parts exchange only URLs, and each reads the parameters that concern it:

![The configuration of the provider becomes its URL, which the registry passes to consumers. There, the configuration of the consumer and the rules are merged into it, and extensions read their settings from the result.](/imgs/python/en/url-flow.svg)

This has consequences that you can use:

- **Settings travel.** A provider sets its weight, and the load balancing of a consumer on another machine reads it. Common parameters such as `timeout` and `weight` have the same names in all languages, so it doesn't matter if one side is written in Java.
- **Settings of your own need no change to the framework.** Put them in `parameters`, and your extension finds them in its URL. See [Refuse a call](../tutorial/extensibility/#refuse).
- **Rules work at runtime.** A [rule](../tutorial/configuration/#override-rules) changes the parameters of a URL, and the extensions that depend on it are created again. No extension needs code for this.

A few things can't be written as text, such as the scope of the application. They accompany the URL as attributes, and never leave the process.

## Small core {#small-core}

A framework that supports many systems tends to bring the libraries of all of them. Here, the core contains what nearly every application needs: the two protocols and the common serializations. Support for ZooKeeper, Nacos or HTTP/3 needs further libraries, so each is an extra that you install if you use it.

This follows from the way in which extensions are found. The kernel knows only names. An implementation is imported when its name is first used, so an application without Nacos never loads the code for Nacos, and starts faster. The same holds for your extensions: their dependencies belong to your package, and concern only those who install it.

## Application scope instead of singletons {#scope}

Dubbo Java and Dubbo Go are usually used with one application in each process, and share many objects across it. In Java, for example, `DubboBootstrap.getInstance()` returns the one instance that the whole process uses. This suits these languages, where a process is started for an application and belongs to it.

Python programs are put together differently. Dubbo often runs inside another program, such as a web application, a notebook or a test, which has its own life cycle and may need more than one application. Dubbo for Python therefore differs from the other implementations here: **there are no global singletons**. An application is an ordinary object, and what it opens belongs to it:

```python
orders = Dubbo("orders.yaml")
billing = Dubbo("billing.yaml")

# Two applications in one process, each with its own connections and settings
async with orders, billing:
    ...
```

![Two applications in one Python process. Each has its own scope with its own registry connection, clients and state.](/imgs/python/en/application-scope.svg)

You can create an application for each test, run several side by side, or start and stop one together with a web framework. What the process does share is the table of extension names, which only holds classes, and no connections or settings.

Within an application, sharing is still useful. The registry and the configuration center can use the same ZooKeeper connection, and all references to one provider the same HTTP/2 connection. This is the task of the **application scope**. An extension asks it for a connection. The first request opens it, all others get the same one, and the scope closes it when the application stops.

The scope travels with the URL, as `url.scope`. This is why an extension needs only its URL: the settings are in the parameters, and what it shares with others is in the scope. For how to use it in an extension, see [Scope: share data and connections](../tutorial/extensibility/#share).

## Structured concurrency {#structured-concurrency}

An RPC framework does many things in the background: it watches the registry, keeps connections alive, and serves calls. With `asyncio.create_task()`, each of these tasks runs on its own. Somebody has to remember to stop it, wait until it has ended, and look at its error. What is forgotten shows up later, as a connection that stays open or an error that nobody sees.

Dubbo for Python follows one rule instead: **whoever opens something closes it, and nothing outlives its owner.** This is called structured concurrency. A task is started within a block, and the block ends only when the task has ended. What the block is for ordinary code, it becomes for concurrent code: you see where something begins, and where it is over.

In your code, this block is `async with`:

```python
async with app:
    # Everything that the application needs is open here
    await app.serve_forever()
# Everything is closed here: no task or connection is left behind
```

Inside, the application opens its parts one after another, and closes them in reverse. Each bar in the diagram lies within the one above it, and can rely on it for its whole life:

![The scope opens first and closes last. Within it are the references, then lifespan, the servers and the registration, which opens last and closes first.](/imgs/python/en/lifetimes.svg)

The order has reasons that you can notice in your own services:

- **The registration is innermost.** A provider is announced only when it can answer, and is withdrawn before it stops answering.
- **[`lifespan`](../tutorial/logging-and-shutdown/#lifespan), where you open your own resources, encloses the servers.** Your database is open before the first call, and until the last one has finished.
- **References enclose `lifespan`.** A service can call other services up to its last call, and so can your code in `lifespan`.

The rule also decides what happens when something goes wrong:

- **Starting is all or nothing.** If the registry can't be reached, everything opened before is closed again, and you get the exception.
- **You can't forget to stop.** There are no `start()` and `stop()` methods. An exception in the block closes the application as well.
- **Leaving and cancelling differ.** Leaving the block means to [stop gracefully](../tutorial/logging-and-shutdown/#shutdown). Cancelling its task means to stop now.

Dubbo runs on asyncio, and uses [AnyIO](https://anyio.readthedocs.io/) for its task groups. The model comes from [Trio](https://trio.readthedocs.io/), and is described in [Notes on structured concurrency](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/) by Nathaniel J. Smith.

## Dubbo on the wire, Python in code {#pythonic}

A framework that exists in many languages has to decide what should be the same everywhere. Dubbo for Python draws the line at the boundary of the process:

| Area | Follows | Examples |
|---|---|---|
| What other applications see | Dubbo | The bytes of the protocols, the data in the registry, the names of parameters, the format of rules |
| What you write | Python | Type hints, `async with`, exceptions, `logging`, names according to PEP 8 |

Where this line isn't drawn, the habits of one language end up in all of them. gRPC for Python is an example. Its generated code keeps the style of the `.proto` file and of the other languages. Here is the same service in both:

{{< tabpane text=true persist=disabled >}}
{{% tab header="gRPC for Python" %}}
```python
import asyncio

import grpc

import greeter_pb2
import greeter_pb2_grpc


class Greeter(greeter_pb2_grpc.GreeterServicer):
    # The name is that of the .proto file, and the types are unknown to the editor
    async def SayHello(self, request, context):
        if not request.name:
            await context.abort(grpc.StatusCode.INVALID_ARGUMENT, "a name is required")
        return greeter_pb2.HelloReply(message=f"Hello, {request.name}!")


async def main():
    server = grpc.aio.server()
    # Each service has its own generated function to register it
    greeter_pb2_grpc.add_GreeterServicer_to_server(Greeter(), server)
    server.add_insecure_port("127.0.0.1:50051")
    await server.start()
    try:
        await server.wait_for_termination()
    finally:
        await server.stop(grace=10)


asyncio.run(main())
```
{{% /tab %}}
{{% tab header="Dubbo for Python" %}}
```python
import asyncio

from dubbo import Dubbo, RpcError, Status

from greeter_dubbo import GreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


class GreeterImpl(GreeterServicer):
    # A Python name, and types that the editor checks
    async def say_hello(self, request: HelloRequest) -> HelloReply:
        if not request.name:
            raise RpcError(Status.INVALID_ARGUMENT, "a name is required")
        return HelloReply(message=f"Hello, {request.name}!")


async def main() -> None:
    app = Dubbo()
    # The same method for every service
    app.export(GreeterImpl())

    async with app:
        await app.serve_forever()


asyncio.run(main())
```
{{% /tab %}}
{{< /tabpane >}}

On the wire, the two can't be told apart: a gRPC client can call either of them. The differences are in what you write, and in when you learn of a mistake:

| Aspect | gRPC for Python | Dubbo for Python |
|---|---|---|
| Method names | As in the `.proto` file, `SayHello` | As in Python, `say_hello` |
| Types in the generated service | None, so the editor can't complete or check `request` | Type hints for requests and responses |
| A method that you forgot to implement | Fails with `UNIMPLEMENTED` when somebody calls it | `TypeError` when you create the object |
| Registering a service | A generated function for each service | `app.export()` |
| Reporting an error | `await context.abort(...)` | `raise RpcError(...)` |
| Starting and stopping | `start()`, `wait_for_termination()`, `stop()` | `async with` |

The comparison uses the code that `grpcio-tools` 1.86 generates.

The same line applies to Dubbo in other languages. Names such as group, version and cluster mean the same, because they are visible from outside. The classes and their structure differ, because they follow Python.

## Learn more {#more}

- [Filters and extensions](../tutorial/extensibility/): apply these ideas in an extension of your own.
- [Source code](https://github.com/apache/dubbo-python): start with the class `Dubbo`, which shows in which order an application opens its parts.
- [CONTRIBUTING.md](https://github.com/apache/dubbo-python/blob/main/CONTRIBUTING.md): set up a development environment and contribute.
