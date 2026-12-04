---
description: "在没有服务定义的情况下调用服务。"
linkTitle: 泛化调用
title: 泛化调用
type: docs
weight: 4
---

网关、管理后台和测试工具需要调用编写时还不知道的服务，不可能为每个服务都准备一份定义。泛化调用改用文本指定名称，并用普通的 Python 值传递数据。

**只有事先不知道要调用哪个服务时，才需要泛化调用**。如果已经知道，使用服务定义更合适：

| | 使用服务定义 | 泛化调用 |
|---|---|---|
| 适用场景 | 调用特定服务的应用 | 网关、管理后台、测试工具 |
| 名称和类型 | 由编辑器检查，并在应用启动时检查 | 调用到达后，由提供者检查 |
| 数据 | 你自己的类 | 字典、列表和简单类型的值 |
| 调用方式 | 一元调用和流式调用 | 一元调用 |

**泛化调用适用于[非 IDL 模式](../../tutorial/service-definition/#python-types)、使用 Hessian2 的服务**，例如由 Java 接口定义的服务。Python 提供者中由 `.proto` 文件定义的服务不接受泛化调用，可以改用 gRPC 工具[从提供者读取服务定义](../grpc/#tools)。

除此之外都相同：泛化引用同样通过注册中心发现提供者，使用同样的配置，并抛出同样的错误。

## 发起泛化调用 {#call}

指定服务、方法和参数类型：

```python
# 只需要服务名，不需要服务定义。这里的 Java 提供者使用 Dubbo 协议
users = app.refer_generic(
    "org.apache.dubbo.samples.UserService",
    url="dubbo://127.0.0.1:20880",
)

async with app:
    # 方法名、参数，以及参数的 Java 类型
    user = await users.call("getUser", 1, types=["long"])
```

参数类型是 Java 方法中的类型，例如 `long`、`java.lang.String`、`java.util.List`，或者类的全限定名。Java 需要根据它们区分同名的方法。如果这个名称只对应一个方法，可以省略。

## 对象的读取与传入 {#objects}

返回的也是普通数据，这里是包含用户各个字段的字典，键是 Java 中的字段名，`class` 是 Java 类名。如果要传入对象，同样写成字典：

```python
await users.call(
    "updateUser",
    # 用字典表示对象，"class" 指明 Java 类
    {"class": "org.apache.dubbo.samples.User", "id": 1, "name": "Alice"},
    types=["org.apache.dubbo.samples.User"],
)
```

Python 提供者也接受泛化调用：可以通过 Dubbo 协议；服务使用 `hessian2` 时，也可以通过 Triple。

## 示例：命令行控制台 {#console}

下面的程序可以调用注册中心里任意服务的任意方法。服务、方法和参数都来自命令行，因此新增服务时不需要修改它：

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
    # 程序运行时才知道要调用哪个服务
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

网关和管理后台的原理相同，只是从 HTTP 请求或表单中获取这些名称。由于这类程序可以访问所有服务，请控制谁可以使用它，以及它可以调用哪些服务。

## 完整示例 {#samples}

[17_generic](https://github.com/apache/dubbo-python/tree/main/samples/basics/17_generic)
