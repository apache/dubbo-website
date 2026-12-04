---
description: "用 Python 调用 Dubbo Go 服务，以及让 Go 调用 Python 服务。"
linkTitle: Go
title: Go
type: docs
weight: 2
---

Dubbo Go 和 Dubbo Python 默认都使用 Triple 协议和 Protobuf，因此双方只需要共用 `.proto` 文件和注册中心。

其余部分与两个 Go 应用之间相同：

| Go 与 Python 之间 | |
|---|---|
| 服务发现 | 双方都使用[应用级](../../tutorial/service-discovery/#mode)注册，支持 ZooKeeper 和 Nacos |
| 服务标识 | `.proto` 文件中的服务名，以及[分组和版本](../../tutorial/service-discovery/#version-group) |
| 调用方式 | 一元调用和[流式调用](../../tutorial/streaming/) |
| 附加参数 | [双方都能读取](../../interoperability/#attachments)，因此可以传递追踪 ID |
| 错误 | [状态码相同](#errors) |

## 共用服务定义 {#definition}

复制 Go 服务的 `.proto` 文件，并由它[生成 Python 代码](../../tutorial/service-definition/#protobuf)。服务名由文件中的 `package` 和 `service` 组成。`go_package` 选项只决定 Go 代码放在哪里，对 Python 没有影响。

## 调用 Go 服务 {#call}

```python
from dubbo import Dubbo, RpcError
from dubbo.config import ApplicationConfig, RegistryConfig

from greeter_dubbo import Greeter
from greeter_pb2 import HelloRequest

app = Dubbo(
    application=ApplicationConfig(name="python-client"),
    # Go 提供者使用的注册中心
    registries={"default": RegistryConfig(address="nacos://127.0.0.1:8848")},
)
greeter = app.refer(Greeter)

async with app:
    try:
        # 在 Go 提供者中执行
        reply = await greeter.say_hello(HelloRequest(name="Alice"))
    except RpcError as error:
        # Go 中的 CodeInvalidArgument 在这里是 INVALID_ARGUMENT
        print(error.status.name, error.message)
```

Dubbo Go 默认使用[应用级](../../tutorial/service-discovery/#mode)注册。Dubbo Python 不需要任何配置，就能发现这样的提供者。

## 让 Go 调用 Python 服务 {#serve}

像往常一样实现服务，通过 Triple 提供，并注册到同一个注册中心：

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

Go 消费者会按服务名找到它，不需要改动。

## 错误处理的注意事项 {#errors}

状态码在两个方向上都保持不变。例如，Python 中状态码为 `NOT_FOUND` 的 `RpcError`，在 Go 中是 `CodeNotFound` 错误。

重试的规则则不同：无论失败的状态码是什么，Dubbo Go 都会重试，默认 2 次；Python 只在 `UNAVAILABLE` 时重试。如果 Python 服务的某个方法不能重复执行，请在 Go 消费者中设置重试次数。

## 完整示例 {#samples}

[interop/go](https://github.com/apache/dubbo-python/tree/main/samples/interop/go)
