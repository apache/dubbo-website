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

`.proto` 文件已经用两种语言都能理解的方式说明了一切。复制这个文件，[生成 Python 代码](../../tutorial/service-definition/#protobuf)，再使用默认的 Triple 协议即可。

只有一点需要检查：Dubbo Java 以 Java 接口的名称注册服务，它以 `java_package` 开头，而 Python 使用 `package`。**编写新文件时，请让两者相同，或者省略 `java_package`。**

如果现有文件中两者不同，请把 Python 这份文件中的 `package` 改成 `java_package` 的值。这也会改变消息在 Python 中的全名：普通调用不受影响，但放在 `google.protobuf.Any` 中的消息，以及使用原文件的 Go 和 gRPC 应用会受到影响。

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

{{% alert title="通过 Triple 提供的 Java 接口" color="primary" %}}
有些 Java 应用没有 `.proto` 文件，而是直接通过 Triple 提供 Java 接口。为了兼容这种情况，Dubbo Python 也支持这种方式，只需要设置序列化方式：消费者使用 `ReferenceConfig(serialization="hessian2")`，提供者使用 `ProviderConfig(serialization="hessian2")`。
{{% /alert %}}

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
