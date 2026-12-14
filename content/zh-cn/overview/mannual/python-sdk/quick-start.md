---
aliases:
    - /zh/docs3-v2/python-sdk/quick-start/
    - /zh-cn/docs3-v2/python-sdk/quick-start/
    - /zh/overview/quickstart/python/
    - /zh-cn/overview/quickstart/python/
description: 使用 asyncio 和 Dubbo 协议在本机完成第一次 RPC
linkTitle: 快速开始
title: 用 Python 发布和调用第一个服务
type: docs
weight: 1
---

用两个 Python 进程在本机调用 `example.Greeter`。本例用 Dubbo 协议和内置的 Hessian 2，直接连接提供者，无需注册中心。

## 安装

本手册对应 [dubbo-python main](https://github.com/apache/dubbo-python/tree/main) 的新版 Beta API，要求 Python 3.11 或更高版本。使用以下源码安装方式可获得本手册使用的配置和 Triple 功能。若从 PyPI 安装 `apache-dubbo`，请先核对版本是否包含这些 API。

```sh
git clone --branch main https://github.com/apache/dubbo-python.git
cd dubbo-python
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
```

## 定义服务

在同一目录保存以下三个文件。`greeter.py` 是双方共享的契约。装饰器中的全限定名标识远端接口，类型标注描述参数和返回值。

```python
import typing
import dubbo

@dubbo.service("example.Greeter")
class Greeter(typing.Protocol):
    async def greet(self, name: str) -> str: ...
```

## 启动提供者

在 `server.py` 中注册实现。进入 `async with` 时启动应用，按 Ctrl+C 退出时由应用关闭监听并清理资源。

```python
import asyncio
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig
from greeter import Greeter

class Hello(Greeter):
    async def greet(self, name: str) -> str:
        return f"Hello, {name}!"

async def main():
    app = Dubbo(
        application=ApplicationConfig(name="greeter-provider"),
        protocols={"dubbo": ProtocolConfig(host="127.0.0.1", port=20880)},
    )
    app.export(Hello())
    async with app:
        await app.serve_forever()

asyncio.run(main())
```

执行 `python server.py`，保持这个终端运行。这里只监听本机回环地址。

## 发起调用

将以下代码保存为 `client.py`。在第二个终端进入同一目录，激活同一个虚拟环境，执行 `python client.py`。

```python
import asyncio
from dubbo import Dubbo
from greeter import Greeter

async def main():
    app = Dubbo()
    greeter = app.refer(Greeter, url="dubbo://127.0.0.1:20880")
    async with app:
        print(await greeter.greet("Ada"))

asyncio.run(main())
```

看到 `Hello, Ada!` 即完成一次 RPC。连接被拒绝时检查提供者是否仍在运行、20880 端口是否被占用。找不到服务时核对接口全名、协议、分组和版本。

## 从早期示例迁移

- 用带类型的契约和 `app.export(实现对象)` 注册服务，用 `app.refer(契约)` 获取代理。先声明再进入应用上下文，在上下文内 `await` 调用。已有事件循环的 Web 应用可以在其启动和关闭阶段管理一个应用实例。
- 旧版生成的 stub 需用新的 [Protobuf 插件](../streaming/) 从原始 IDL 重新生成。使用 `tri://` 时也要在提供者启用 Triple。
- 将直连改为[注册中心发现](../service-discovery/)，或在同一个端口上[选择不同的 Triple 编码](../custom-serialization/)。

[完整的双进程示例](https://github.com/apache/dubbo-python/tree/main/samples/basics/01_hello_world)
