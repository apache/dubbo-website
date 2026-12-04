---
description: "Call Dubbo Java services from Python, and Python services from Java."
linkTitle: Java
title: Java
type: docs
weight: 1
---

Dubbo Java services are defined in one of two ways. If the service is generated from a `.proto` file, use [IDL mode](#shared-proto). If there is only a Java interface, as in many existing applications, use [non-IDL mode](#java-interface). Either way, the Java side normally stays as it is.

**For new services that Java and Python share, use a `.proto` file and Triple.** Both languages then generate their code from the same file, and the calls are standard gRPC calls. Non-IDL mode is for the services that already exist.

## IDL mode: services defined in a `.proto` file {#shared-proto}

The `.proto` file already states everything in a way that both languages understand. Copy it, [generate the Python code](../../tutorial/service-definition/#protobuf), and use Triple, which is the default.

There is one thing to check. Dubbo Java registers the service under the name of its Java interface, which begins with `java_package`, while Python uses `package`. **In a new file, give both the same value, or leave out `java_package`.**

If they differ in an existing file, change `package` in the Python copy to the value of `java_package`. This also changes the full names of the messages in Python. Ordinary calls aren't affected, but messages inside a `google.protobuf.Any` are, and so are Go and gRPC applications that use the original file.

## Non-IDL mode: services defined by a Java interface {#java-interface}

Suppose that a Java application provides this service:

```java
package org.apache.dubbo.samples;

public interface UserService {
    User getUser(long id);
}
```

In Python, write a service with the same names and types. Java doesn't see the Python names, only those in the decorators:

```python
import dataclasses
import typing

import dubbo
import hessian2


# The full name of the Java class. Fields correspond by name: user_id would be userId in Java.
@hessian2.java_class("org.apache.dubbo.samples.User")
@dataclasses.dataclass
class User:
    # An int that is sent as a Java long
    id: hessian2.Long
    name: str
    email: str


# The full name of the Java interface
@dubbo.service("org.apache.dubbo.samples.UserService")
class UserService(typing.Protocol):
    # The name of the Java method
    @dubbo.method("getUser")
    async def get_user(self, id: hessian2.Long) -> User: ...
```

Now call the Java provider as if it were written in Python:

```python
app = Dubbo(
    application=ApplicationConfig(name="python-client"),
    # The registry that the Java provider uses
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
)
users = app.refer(UserService)

async with app:
    # Runs in the Java provider
    print(await users.get_user(1))
```

{{% alert title="Integer types" color="primary" %}}
Python has one integer type, and Java has several. Java looks for the method by the exact types of its parameters, so `getUser(int)` isn't found when the method is `getUser(long)`. Use `hessian2.Long` wherever Java has `long`, and `int` where Java has `int`.
{{% /alert %}}

It works the other way around too. If a Python application implements `UserService` and serves it over the Dubbo protocol, Java consumers call it through their own interface.

Both directions use Hessian2, which Dubbo Java supports by default. If a Java provider is set to `serialization=fastjson2`, change it to `hessian2`.

{{% alert title="Java interfaces over Triple" color="primary" %}}
Some Java applications serve their interfaces over Triple without a `.proto` file. For compatibility, Dubbo for Python supports this too. Set the serialization in the consumer with `ReferenceConfig(serialization="hessian2")`, or in the provider with `ProviderConfig(serialization="hessian2")`.
{{% /alert %}}

### Exceptions {#exceptions}

In non-IDL mode, an exception that the Java provider throws arrives in Python as a `RemoteError`, which is a kind of `RpcError`:

```python
from dubbo import RemoteError

try:
    await users.get_user(42)
except RemoteError as error:
    # java.lang.IllegalArgumentException no user has ID 42
    print(error.class_name, error.message)
```

To let a Java caller catch a certain exception, raise `RemoteError` with its class name:

```python
# Java callers catch an IllegalArgumentException
raise RemoteError("java.lang.IllegalArgumentException", f"no user has ID {id}")
```

In IDL mode, errors are [status codes](../../tutorial/errors-and-timeouts/#fail), as in gRPC.

## Serve both kinds from one application {#both-protocols}

A Python application can have callers of both kinds, or gRPC clients next to Java consumers. It can serve several protocols at once. Use Triple for new services and those from a `.proto` file, and the Dubbo protocol for Java consumers that already use it:

```python
app = Dubbo(
    application=ApplicationConfig(name="python-server"),
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
    # Serve two protocols, each on its own port
    protocols={"tri": ProtocolConfig(port=50051), "dubbo": ProtocolConfig(port=20880)},
)
# Defined in a .proto file: serve it over Triple
app.export(GreeterImpl(), config=ServiceConfig(protocols=("tri",)))
# Defined by a Java interface: serve it over Dubbo
app.export(UserServiceImpl(), config=ServiceConfig(protocols=("dubbo",)))
```

## Full sample {#samples}

[interop/java](https://github.com/apache/dubbo-python/tree/main/samples/interop/java)
