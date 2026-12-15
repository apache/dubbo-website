---
aliases:
    - /zh-cn/overview/mannual/python-sdk/interop/
description: "用 Python 调用 Dubbo Java 服务，以及让 Java 调用 Python 服务。"
linkTitle: Java
title: Java
type: docs
weight: 1
---

Dubbo Java 服务有两种定义方式。如果服务由 `.proto` 文件生成，使用 [IDL 模式](#shared-proto)；如果像许多现有应用那样只有 Java 接口，则使用[非 IDL 模式](#java-interface)。无论哪种方式，Java 一侧通常都不需要改动。

**对于 Java 和 Python 共用的新服务，推荐使用 `.proto` 文件和 Triple。** 双方由同一个文件生成代码，调用就是标准的 gRPC 调用。非 IDL 模式用于对接已有的服务。

## IDL 模式 {#shared-proto}

两端使用**同一份原始 `.proto` 文件**。[生成 Python 契约](../../tutorial/service-definition/#protobuf)时，生成器会保留 Protobuf 服务全名，并在 `java_package` 与 `package` 不同时额外记录 Java 接口名。这样可按 Java 接口名注册和发现，同时保留 gRPC 路径及 `google.protobuf.Any` 的类型名。

例如，`package api;`、`option java_package = "com.example";` 下的 `service Ping` 对应以下声明。手写同一契约时也可以这样标注，无需修改 `package`。

```python
import typing
import dubbo

@dubbo.service("api.Ping", java_interface="com.example.Ping")
class Ping(typing.Protocol):
    ...  # RPC methods
```

## 非 IDL 模式 {#java-interface}

假设某个 Java 应用提供了这样的服务：

```java
package org.apache.dubbo.samples;

public interface UserService {
    User getUser(long id);
}
```

在 Python 中，编写一个名称和类型都相同的服务。Java 看不到 Python 中的名称，只会看到装饰器中的名称：

```python
import dataclasses
import typing

import dubbo
import hessian2


# Java 类的全限定名。字段按名称对应，例如 user_id 对应 Java 的 userId
@hessian2.java_class("org.apache.dubbo.samples.User")
@dataclasses.dataclass
class User:
    # 以 Java long 类型发送的 int
    id: hessian2.Long
    name: str
    email: str


# Java 接口的全限定名
@dubbo.service("org.apache.dubbo.samples.UserService")
class UserService(typing.Protocol):
    # Java 方法名
    @dubbo.method("getUser")
    async def get_user(self, id: hessian2.Long) -> User: ...
```

现在就可以像调用 Python 服务一样，调用 Java 提供者：

```python
app = Dubbo(
    application=ApplicationConfig(name="python-client"),
    # Java 提供者使用的注册中心
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
)
users = app.refer(UserService)

async with app:
    # 在 Java 提供者中执行
    print(await users.get_user(1))
```

{{% alert title="整数类型" color="primary" %}}
Python 只有一种整数类型，而 Java 有多种。Java 按参数的确切类型查找方法，如果方法是 `getUser(long)`，按 `getUser(int)` 就找不到。因此，Java 中是 `long` 的位置要用 `hessian2.Long`，是 `int` 的位置用 `int`。
{{% /alert %}}

反过来也一样：如果 Python 应用实现了 `UserService`，并通过 Dubbo 协议提供服务，Java 消费者就可以用自己的接口调用它。

两个方向都使用 Hessian2，Dubbo Java 默认就支持它。如果 Java 提供者设置了 `serialization=fastjson2`，请改为 `hessian2`。

### 通过 Triple 调用 Java 接口 {#triple-interface}

沿用上面的 `UserService` 和 `getUser(long)`。即使没有 `.proto`，Java 接口也可以使用 Triple。若同一个服务同时暴露 Dubbo 和 Triple，消费者可用 `protocol="tri"` 选定 Triple，并指定 `serialization="hessian2"` 编码 Wrapper 中的参数和返回值。将上面的 `app.refer` 替换为以下代码。

```python
from dubbo.config import ReferenceConfig

users = app.refer(
    UserService,
    config=ReferenceConfig(protocol="tri", serialization="hessian2"),
)
```

反向调用时，在 Python 提供者上配置名为 `tri` 的协议，并在 `app.export` 中传入 `config=ServiceConfig(protocols=("tri",), serialization="hessian2")`。Java 消费者按同一接口、分组和版本调用。要指定请求或限制接收的 HTTP 消息格式，参见 [Triple Content-Type](../../tutorial/content-type/)。

### 异常 {#exceptions}

在非 IDL 模式下，Java 提供者抛出的异常，到达 Python 后是 `RemoteError`，它是 `RpcError` 的一种：

```python
from dubbo import RemoteError

try:
    await users.get_user(42)
except RemoteError as error:
    # java.lang.IllegalArgumentException no user has ID 42
    print(error.class_name, error.message)
```

如果希望 Java 调用方捕获到特定的异常，可以用异常的类名抛出 `RemoteError`：

```python
# Java 调用方会捕获到 IllegalArgumentException
raise RemoteError("java.lang.IllegalArgumentException", f"no user has ID {id}")
```

在 IDL 模式下，错误用[状态码](../../tutorial/errors-and-timeouts/#fail)表示，与 gRPC 相同。

## 同时提供两种服务 {#both-protocols}

一个 Python 应用可能同时有这两类调用方，或者既有 Java 消费者，又有 gRPC 客户端。它可以同时提供多种协议：新服务和由 `.proto` 文件定义的服务使用 Triple，已经在使用 Dubbo 协议的 Java 消费者则使用 Dubbo 协议：

```python
app = Dubbo(
    application=ApplicationConfig(name="python-server"),
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
    # 提供两种协议的服务，各用一个端口
    protocols={"tri": ProtocolConfig(port=50051), "dubbo": ProtocolConfig(port=20880)},
)
# 由 .proto 文件定义：通过 Triple 提供
app.export(GreeterImpl(), config=ServiceConfig(protocols=("tri",)))
# 由 Java 接口定义：通过 Dubbo 协议提供
app.export(UserServiceImpl(), config=ServiceConfig(protocols=("dubbo",)))
```

## 完整示例 {#samples}

[interop/java](https://github.com/apache/dubbo-python/tree/main/samples/interop/java)
