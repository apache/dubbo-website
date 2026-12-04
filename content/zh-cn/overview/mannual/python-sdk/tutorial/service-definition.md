---
aliases:
    - /zh/docs3-v2/python-sdk/custom-serialization/
    - /zh-cn/docs3-v2/python-sdk/custom-serialization/
    - /zh-cn/overview/mannual/python-sdk/custom-serialization/
description: 用 Python 类型或 Protobuf 定义服务，并选择消息的序列化方式。
linkTitle: 定义服务
title: 定义服务
type: docs
weight: 1
---

两个应用要互相调用，先要约定好能调用什么：服务叫什么名字、有哪些方法、传入和返回什么类型。这份约定就是服务定义，相当于 Dubbo Java 中的接口，或 gRPC 中的 `.proto` 文件。

编写服务定义有两种模式。**IDL 模式**用接口定义语言（IDL），也就是 Protobuf 描述服务，再由它生成代码；**非 IDL 模式**直接用带类型注解的 Python 类编写服务定义：

| | IDL 模式（推荐） | 非 IDL 模式 |
|---|---|---|
| 需要编写 | `.proto` 文件，再由它生成代码 | 带类型注解的 Python 类 |
| 适用场景 | 多种语言共用一个服务，有 gRPC 客户端调用，或者以后可能如此 | 只有 Python 应用调用，或服务已经由 Java 接口定义 |
| 方法参数 | 一个消息 | 任意多个 |
| 通过 Triple 调用 | 标准的 gRPC 调用，传输 Protobuf 消息 | 需要为 Python 类型选择[序列化方式](#serialization)，例如 JSON |

下面用两种模式定义同一个服务，它用来查询用户。

## IDL 模式：Protobuf {#protobuf}

如果你用过 gRPC，对这些步骤会很熟悉。

1. 在 `users.proto` 中描述服务：

   ```protobuf
   syntax = "proto3";

   // 服务名由 package 和 service 组成：org.apache.dubbo.samples.UserService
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

2. 安装并运行代码生成工具。请在安装了 Dubbo 的虚拟环境中执行，这样 `protoc` 才能找到 Dubbo 插件：

   ```shell
   pip install "apache-dubbo[protoc]"
   python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. users.proto
   ```

   你会得到两个 Python 模块：

   - `users_pb2.py` 包含消息，与 gRPC 使用的文件相同。
   - `users_dubbo.py` 包含服务，分为两个类：`UserServiceServicer` 由提供者实现，`UserService` 供消费者调用。

3. 在提供者中实现 `UserServiceServicer`：

   ```python
   from users_dubbo import UserServiceServicer
   from users_pb2 import FindUsersReply, FindUsersRequest, GetUserRequest, User


   class UserServiceImpl(UserServiceServicer):
       # .proto 中的 GetUser 在 Python 中是 get_user
       async def get_user(self, request: GetUserRequest) -> User:
           return User(id=request.id, name="Alice")

       async def find_users(self, request: FindUsersRequest) -> FindUsersReply:
           return FindUsersReply(users=[User(id=1, name="Alice")])


   app.export(UserServiceImpl())
   ```

4. 在消费者中引用 `UserService`：

   ```python
   from users_dubbo import UserService
   from users_pb2 import GetUserRequest

   users = app.refer(UserService)

   async with app:
       user = await users.get_user(GetUserRequest(id=1))
       print(user.name)
   ```

由于 Triple 兼容 gRPC，gRPC 客户端也可以调用这个提供者，参见 [gRPC](../../interoperability/grpc/)。

## 非 IDL 模式：Python 类型 {#python-types}

这种模式下，服务定义是一个 `typing.Protocol`，即只列出方法、不包含实现的类。它不需要生成代码，方法可以直接接收和返回你自己的类。

```python
import dataclasses
import typing

import dubbo


@dataclasses.dataclass
class User:
    id: int
    name: str


# 其他应用通过这个名称找到服务
@dubbo.service("org.apache.dubbo.samples.UserService")
class UserService(typing.Protocol):
    # 方法在其他语言中的名称。不设置时使用 Python 方法名
    @dubbo.method("getUser")
    async def get_user(self, user_id: int) -> User: ...

    # 每个参数和返回值都要标注类型，Dubbo 据此转换数据
    @dubbo.method("findUsers")
    async def find_users(self, prefix: str, limit: int = 10) -> list[User]: ...
```

提供者实现这些方法，并导出实现对象：

```python
from dubbo import Dubbo
from dubbo.config import ProviderConfig


# 继承服务定义，编辑器和类型检查器就能帮你发现错误
class UserServiceImpl(UserService):
    async def get_user(self, user_id: int) -> User:
        return User(id=user_id, name="Alice")

    async def find_users(self, prefix: str, limit: int = 10) -> list[User]:
        return [User(id=1, name="Alice")]


# Triple 默认传输 Protobuf 消息。传输 Python 类型需要换一种序列化方式，例如 JSON
app = Dubbo(provider=ProviderConfig(serialization="json"))
app.export(UserServiceImpl())
```

如果漏掉了某个方法，`app.export()` 会抛出 `TypeError`，在应用启动之前就能发现错误。

消费者调用 `await users.get_user(1)`，得到一个 `User`。如果通过 `url` 直连，消费者也需要[设置序列化方式](#serialization)。如果对方是 Java 接口，类型如何对应参见 [Java](../../interoperability/java/#java-interface)。

## 调用阻塞的代码 {#blocking}

服务方法都是 `async def`，一个应用的所有调用共用一个事件循环。**如果某个方法执行了阻塞的代码，例如同步的数据库驱动，其他调用都会停下来等待。** 请把它放到线程中执行，这里以 IDL 模式的服务为例：

```python
import anyio


# UserServiceImpl 中的方法
async def get_user(self, request: GetUserRequest) -> User:
    # load_user 是普通函数，会等待数据库返回
    return await anyio.to_thread.run_sync(load_user, request.id)
```

线程工作期间，应用可以处理其他调用。线程无法取消，因此即使调用已经超时，它也会执行到结束。纯 Python 的长时间计算请使用 `anyio.to_process.run_sync()`，它在单独的进程中执行。

## 测试服务 {#test}

服务的实现就是普通的类，因此大多数测试可以直接调用它的方法：`await UserServiceImpl().get_user(GetUserRequest(id=1))`。如果还要测试网络传输的过程，可以在测试中启动应用，这里同样使用 IDL 模式的服务。端口 0 表示由系统选择一个空闲端口：

```python
import asyncio

from dubbo import Dubbo
from dubbo.config import ProtocolConfig


async def check_get_user() -> None:
    server = Dubbo(protocols={"tri": ProtocolConfig(host="127.0.0.1", port=0)})
    server.export(UserServiceImpl())

    async with server:
        # 服务的地址，包含系统选择的端口
        address = server.exported_urls[0].address
        client = Dubbo()
        users = client.refer(UserService, url=f"tri://{address}")
        async with client:
            user = await users.get_user(GetUserRequest(id=1))
            assert user.name == "Alice"


def test_get_user() -> None:
    asyncio.run(check_get_user())
```

## 选择协议 {#protocol}

服务定义与传输调用的协议无关。Dubbo 支持两种协议，**新服务推荐使用 Triple**；Dubbo 协议用于对接已经在使用它的应用：

| | Triple（默认，推荐） | Dubbo |
|---|---|---|
| 适用场景 | 新服务 | 已经使用 Dubbo 协议的应用，主要是 Java 应用 |
| 传输层 | HTTP/2 或 [HTTP/3](../http/#http3)，普通的 HTTP 网关和代理都可以转发 | TCP，使用专用的二进制格式 |
| 调用方 | Dubbo 应用和 [gRPC](../../interoperability/grpc/) 应用；声明[路由](../http/)后，还包括浏览器和 `curl` | Dubbo 应用 |
| 调用方式 | 一元调用和[流式调用](../streaming/) | 一元调用 |
| 错误 | [状态码](../errors-and-timeouts/#handle)保持不变 | 部分状态码到达时变为 `UNKNOWN` |
| 序列化 | Protobuf（默认）、JSON、MessagePack、Hessian2 | Hessian2 |

如果多种语言的应用共用一个服务，推荐把 Triple 与 [IDL 模式](#protobuf)结合使用。这时的调用就是标准的 gRPC 调用，传输 Protobuf 消息，各种语言都能理解。

一个应用也可以[同时提供两种协议](../../interoperability/java/#both-protocols)，各用一个端口。

## 选择序列化方式 {#serialization}

序列化负责把参数和返回值转换成字节。Triple 默认使用 Protobuf，适合 IDL 模式；非 IDL 模式需要另选一种：

| 名称 | 适用协议 | 可以传输 | 适用场景 |
|---|---|---|---|
| `protobuf` | Triple（默认） | Protobuf 消息 | 使用 IDL 模式 |
| `json` | Triple | Python 值、dataclass、pydantic 模型、Protobuf 消息 | 使用非 IDL 模式，且不涉及 Java 接口 |
| `msgpack` | Triple | 与 `json` 相同 | 与 `json` 用途相同，但希望使用更紧凑的二进制格式 |
| `hessian2` | Dubbo（默认）、Triple | Python 值，以及带有 `@hessian2.java_class` 的类 | 与[由 Java 接口定义](../../interoperability/java/#java-interface)的现有服务互通 |

例如，使用 JSON：

```python
from dubbo.config import ProviderConfig, ReferenceConfig

# 提供者：本应用的所有服务都使用 JSON
app = Dubbo(provider=ProviderConfig(serialization="json"))

# 通过 url 直连的消费者：调用这个服务时使用 JSON
users = app.refer(
    UserService,
    url="tri://127.0.0.1:50051",
    config=ReferenceConfig(serialization="json"),
)
```

双方必须使用相同的序列化方式。只有通过 `url` 直连时，才需要在消费者上设置；通过注册中心发现提供者时，消费者会从注册中心得知该用哪一种。

如果以上都不合适，你也可以增加自己的序列化方式，参见[过滤器与扩展](../extensibility/)。

## 完整示例 {#samples}

[02_protobuf](https://github.com/apache/dubbo-python/tree/main/samples/basics/02_protobuf)、[18_rest](https://github.com/apache/dubbo-python/tree/main/samples/basics/18_rest)，以及使用 Dubbo 协议的 [01_hello_world](https://github.com/apache/dubbo-python/tree/main/samples/basics/01_hello_world)
