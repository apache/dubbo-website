---
aliases:
    - /en/docs3-v2/python-sdk/custom-serialization/
    - /en/overview/mannual/python-sdk/custom-serialization/
description: Define services with Python types or Protobuf, and choose how their messages are serialized.
linkTitle: Define Services
title: Define Services
type: docs
weight: 1
---

Before two applications can call each other, they must agree on what can be called: the name of the service, its methods, and the types that go in and out. This agreement is the service definition. It plays the part of an interface in Dubbo Java, or of a `.proto` file in gRPC.

There are two ways to write it. In **IDL mode**, you describe the service in an interface definition language, which is Protobuf, and generate code from it. In **non-IDL mode**, you write it directly as a Python class with type hints:

| | IDL mode (recommended) | Non-IDL mode |
|---|---|---|
| You write | A `.proto` file, from which code is generated | A Python class with type hints |
| Choose it when | Several languages share the service, gRPC clients call it, or this may come later | Only Python applications call it, or it already exists as a Java interface |
| Methods take | One message | Any number of parameters |
| A call over Triple | An ordinary gRPC call with a Protobuf message | Needs a [serialization](#serialization) for Python types, such as JSON |

The examples define the same service in both modes: it finds users.

## IDL mode: Protobuf {#protobuf}

If you have used gRPC, you know these steps from there.

1. Describe the service in `users.proto`:

   ```protobuf
   syntax = "proto3";

   // The service is named org.apache.dubbo.samples.UserService: the package and the service
   package org.apache.dubbo.samples;

   service UserService {
     rpc GetUser (GetUserRequest) returns (User);
     rpc FindUsers (FindUsersRequest) returns (FindUsersReply);
   }

   message GetUserRequest {
     int64 id = 1;
   }

   message User {
     int64 id = 1;
     string name = 2;
   }

   message FindUsersRequest {
     string prefix = 1;
     int32 limit = 2;
   }

   message FindUsersReply {
     repeated User users = 1;
   }
   ```

2. Install the generator and run it. Use the virtual environment that Dubbo is installed in, so that `protoc` finds the Dubbo plugin:

   ```shell
   pip install "apache-dubbo[protoc]"
   python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. users.proto
   ```

   You get two Python modules:

   - `users_pb2.py` holds the messages. It is the same file that gRPC uses.
   - `users_dubbo.py` holds the service as two classes: `UserServiceServicer` for the provider to implement, and `UserService` for the consumer to call.

3. In the provider, implement `UserServiceServicer`:

   ```python
   from users_dubbo import UserServiceServicer
   from users_pb2 import FindUsersReply, FindUsersRequest, GetUserRequest, User


   class UserServiceImpl(UserServiceServicer):
       # GetUser in the .proto file is get_user in Python
       async def get_user(self, request: GetUserRequest) -> User:
           return User(id=request.id, name="Alice")

       async def find_users(self, request: FindUsersRequest) -> FindUsersReply:
           return FindUsersReply(users=[User(id=1, name="Alice")])


   app.export(UserServiceImpl())
   ```

4. In the consumer, refer to `UserService`:

   ```python
   from users_dubbo import UserService
   from users_pb2 import GetUserRequest

   users = app.refer(UserService)

   async with app:
       user = await users.get_user(GetUserRequest(id=1))
       print(user.name)
   ```

Because Triple is compatible with gRPC, a gRPC client can call this provider as well. See [gRPC](../../interoperability/grpc/).

## Non-IDL mode: Python types {#python-types}

Here the definition is a `typing.Protocol`: a class that lists methods without implementing them. Nothing has to be generated, and the methods take and return your own classes.

```python
import dataclasses
import typing

import dubbo


@dataclasses.dataclass
class User:
    id: int
    name: str


# The name that other applications find the service by
@dubbo.service("org.apache.dubbo.samples.UserService")
class UserService(typing.Protocol):
    # The name of the method for other languages. Without it, the Python name is used.
    @dubbo.method("getUser")
    async def get_user(self, user_id: int) -> User: ...

    # Every parameter and result has a type, which tells Dubbo how to convert it
    @dubbo.method("findUsers")
    async def find_users(self, prefix: str, limit: int = 10) -> list[User]: ...
```

The provider implements the methods and exports the object:

```python
from dubbo import Dubbo
from dubbo.config import ProviderConfig


# Subclassing the definition lets your editor and type checker find mistakes
class UserServiceImpl(UserService):
    async def get_user(self, user_id: int) -> User:
        return User(id=user_id, name="Alice")

    async def find_users(self, prefix: str, limit: int = 10) -> list[User]:
        return [User(id=1, name="Alice")]


# Triple carries Protobuf messages by default. Python types need another serialization, such as JSON.
app = Dubbo(provider=ProviderConfig(serialization="json"))
app.export(UserServiceImpl())
```

If a method is missing, `app.export()` raises `TypeError`, so you notice the mistake before the application starts.

The consumer calls `await users.get_user(1)` and gets a `User`. If it calls by `url`, it must also [set the serialization](#serialization). If the other side is a Java interface, see [Java](../../interoperability/java/#java-interface) for how the types correspond.

## Call blocking code {#blocking}

Service methods are always `async def`, and all calls of an application share one event loop. **Code that blocks, such as a synchronous database driver, holds up every other call.** Run it in a thread, here for the service from IDL mode:

```python
import anyio


# A method of UserServiceImpl
async def get_user(self, request: GetUserRequest) -> User:
    # load_user is an ordinary function, which waits for the database
    return await anyio.to_thread.run_sync(load_user, request.id)
```

While the thread works, the application handles other calls. A thread can't be cancelled, so it runs to its end even if the call has timed out. For long computations in pure Python, use `anyio.to_process.run_sync()`, which runs them in a separate process.

## Test a service {#test}

The implementation is an ordinary class, so most tests call its methods directly: `await UserServiceImpl().get_user(GetUserRequest(id=1))`. To test the way over the network as well, start the application in the test, again with the service from IDL mode. Port 0 lets the system choose a free port:

```python
import asyncio

from dubbo import Dubbo
from dubbo.config import ProtocolConfig


async def check_get_user() -> None:
    server = Dubbo(protocols={"tri": ProtocolConfig(host="127.0.0.1", port=0)})
    server.export(UserServiceImpl())

    async with server:
        # The address, with the port that the system has chosen
        address = server.exported_urls[0].address
        client = Dubbo()
        users = client.refer(UserService, url=f"tri://{address}")
        async with client:
            user = await users.get_user(GetUserRequest(id=1))
            assert user.name == "Alice"


def test_get_user() -> None:
    asyncio.run(check_get_user())
```

## Choose a protocol {#protocol}

The definition of a service doesn't depend on the protocol that carries the calls. There are two, and **Triple is the right one for new services**. The Dubbo protocol is there for applications that already use it:

| | Triple (default, recommended) | Dubbo |
|---|---|---|
| Use it for | New services | Existing applications that use the Dubbo protocol, mainly in Java |
| Runs over | HTTP/2 or [HTTP/3](../http/#http3), so ordinary HTTP gateways and proxies can forward it | TCP, in a binary format of its own |
| Who can call | Dubbo and [gRPC](../../interoperability/grpc/) applications, and with [routes](../http/) also browsers and `curl` | Dubbo applications |
| Kinds of calls | Unary and [streaming](../streaming/) | Unary |
| Errors | [Status codes](../errors-and-timeouts/#handle) arrive unchanged | Some status codes arrive as `UNKNOWN` |
| Serialization | Protobuf (default), JSON, MessagePack, Hessian2 | Hessian2 |

If applications in several languages share a service, combine Triple with [IDL mode](#protobuf). The calls are then ordinary gRPC calls with Protobuf messages, which every language understands.

An application can also [serve both protocols](../../interoperability/java/#both-protocols), each on its own port.

## Choose a serialization {#serialization}

Serialization turns arguments and results into bytes. The default of Triple, Protobuf, fits IDL mode. In non-IDL mode, choose another one:

| Name | Available over | Carries | Choose it when |
|---|---|---|---|
| `protobuf` | Triple (default) | Protobuf messages | You use IDL mode |
| `json` | Triple | Python values, dataclasses, pydantic models, Protobuf messages | You use non-IDL mode, and no Java interface is involved |
| `msgpack` | Triple | The same as `json` | You want the same in a smaller, binary form |
| `hessian2` | Dubbo (default), Triple | Python values, and classes with `@hessian2.java_class` | You exchange data with services that are [defined by a Java interface](../../interoperability/java/#java-interface) |

For example, to use JSON:

```python
from dubbo.config import ProviderConfig, ReferenceConfig

# In the provider: all services of this application use JSON
app = Dubbo(provider=ProviderConfig(serialization="json"))

# In a consumer that calls by url: use JSON for this service
users = app.refer(
    UserService,
    url="tri://127.0.0.1:50051",
    config=ReferenceConfig(serialization="json"),
)
```

Both sides must use the same serialization. You only set it in the consumer when it calls by `url`. A consumer that finds the provider through a registry learns the serialization from there.

If none of these fits, you can add your own. See [Filters and extensions](../extensibility/).

## Full samples {#samples}

[02_protobuf](https://github.com/apache/dubbo-python/tree/main/samples/basics/02_protobuf), [18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest), and [01_hello_world](https://github.com/apache/dubbo-python/tree/main/samples/basics/01_hello_world) over the Dubbo protocol
