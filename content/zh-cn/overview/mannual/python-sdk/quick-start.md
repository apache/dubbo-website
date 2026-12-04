---
aliases:
    - /zh/docs3-v2/python-sdk/quick-start/
    - /zh-cn/docs3-v2/python-sdk/quick-start/
    - /zh/overview/quickstart/python/
    - /zh-cn/overview/quickstart/python/
description: 用 Python 编写服务提供者和服务消费者，再通过注册中心把它们连接起来。
linkTitle: 快速开始
title: 快速开始
type: docs
weight: 2
---

本文带你编写一个小服务，再从另一个程序调用它。整个过程涉及三个部分，它们在各语言的 Dubbo 中名称相同：

- **服务定义**：说明服务有哪些方法，由双方共用，相当于 Java 的接口或 gRPC 的 `.proto` 文件。
- **提供者**：实现服务，并对外提供。
- **消费者**：调用服务。

一开始，消费者直接使用提供者的地址；随后加入注册中心，由消费者自行发现提供者。

你需要 Python 3.11 或更高版本。注册中心部分还需要 Docker。

## 安装 Dubbo {#install}

```shell
pip install "apache-dubbo[protoc]"
```

`protoc` 这个 extra 包含由 `.proto` 文件生成代码的工具。

## 定义服务 {#define}

创建 `greeter.proto`。它定义了服务 `Greeter`，其中只有一个方法 `SayHello`，接收名字，返回问候语：

```protobuf
syntax = "proto3";

// 其他应用通过 org.apache.dubbo.samples.Greeter 这个名称找到服务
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

由它生成 Python 代码：

```shell
python -m grpc_tools.protoc -I. --python_out=. --pyi_out=. --python-dubbo_out=. greeter.proto
```

消息生成在 `greeter_pb2.py` 中，供编辑器使用的类型信息在 `greeter_pb2.pyi` 中；服务生成在 `greeter_dubbo.py` 中，分为两个类：`GreeterServicer` 由提供者实现，`Greeter` 供消费者调用。

## 编写提供者 {#provider}

在同一目录下创建 `server.py`。它实现这个方法（在 Python 中名为 `say_hello`），并把实现交给 Dubbo 应用对外提供：

```python
import asyncio

from dubbo import Dubbo
from dubbo.config import ApplicationConfig

from greeter_dubbo import GreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


# 服务的实现
class GreeterImpl(GreeterServicer):
    async def say_hello(self, request: HelloRequest) -> HelloReply:
        return HelloReply(message=f"Hello, {request.name}!")


async def main() -> None:
    # 创建应用并指定应用名，默认使用 50051 端口
    app = Dubbo(application=ApplicationConfig(name="greeter-server"))
    # 指定要对外提供的实现
    app.export(GreeterImpl())

    # 进入代码块时应用启动，离开时应用停止
    async with app:
        print("Serving on port 50051; press Ctrl+C to stop")
        # 在这里等待，直到按下 Ctrl+C
        await app.serve_forever()


if __name__ == "__main__":
    asyncio.run(main())
```

## 编写消费者 {#consumer}

创建 `client.py`。消费者同样是一个 Dubbo 应用，只是它不导出服务，而是引用服务：

```python
import asyncio

from dubbo import Dubbo

from greeter_dubbo import Greeter
from greeter_pb2 import HelloRequest


async def main() -> None:
    app = Dubbo()
    # 得到一个具有 Greeter 方法的对象，调用会发往这个地址的提供者
    greeter = app.refer(Greeter, url="tri://127.0.0.1:50051")

    async with app:
        # 写法与本地调用相同，实际在提供者中执行
        reply = await greeter.say_hello(HelloRequest(name="Dubbo"))
        print(reply.message)


if __name__ == "__main__":
    asyncio.run(main())
```

## 运行 {#run}

启动提供者，并保持运行：

```console
$ python server.py
Serving on port 50051; press Ctrl+C to stop
```

在另一个终端中运行消费者：

```console
$ python client.py
Hello, Dubbo!
```

消费者把名字 `Dubbo` 通过网络发给提供者，提供者执行 `say_hello`，再把结果返回。这次调用使用的是 Dubbo 推荐的 Triple 协议，它基于 HTTP/2，并且兼容 gRPC。

## 通过注册中心发现提供者 {#registry}

初次尝试时，可以把地址写在代码里。但在生产环境中，提供者运行在许多机器上，每次发布都会有实例上线和下线。注册中心负责记录这些变化：提供者启动时注册自己的地址，消费者按服务名查询地址。调用本身由消费者直接发往提供者，不经过注册中心：

![提供者注册地址，消费者从注册中心获取地址，然后直接调用提供者。](/imgs/python/zh-cn/registry.svg)

1. 按 Ctrl+C 停止提供者，并安装 ZooKeeper 支持：

   ```shell
   pip install "apache-dubbo[zookeeper]"
   ```

   在另一个终端中启动 ZooKeeper，并保持运行：

   ```shell
   docker run --rm -p 127.0.0.1:2181:2181 zookeeper:3.9.5
   ```

2. 在 `server.py` 中，替换 `dubbo.config` 的导入语句和 `app = Dubbo(...)` 语句：

   ```python
   from dubbo.config import ApplicationConfig, RegistryConfig

   app = Dubbo(
       application=ApplicationConfig(name="greeter-server"),
       # 新增：启动时把本应用的服务注册到这里
       registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
   )
   ```

3. 在 `client.py` 中，加入导入语句，并替换 `app` 和 `greeter` 两条语句：

   ```python
   from dubbo.config import ApplicationConfig, RegistryConfig

   app = Dubbo(
       # 新增：使用注册中心的应用必须有应用名
       application=ApplicationConfig(name="greeter-client"),
       # 新增：与提供者相同的注册中心
       registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
   )
   # 修改：去掉 url，地址改由注册中心提供
   greeter = app.refer(Greeter)
   ```

像之前一样再次运行 `server.py` 和 `client.py`。输出的问候语不变，但这一次消费者是通过 ZooKeeper 找到提供者的。如果在其他端口上启动更多提供者，调用会分散到这些提供者上。

在 Linux 或 macOS 上，现在停止提供者会多花大约 3 秒：它先从注册中心注销，再继续服务一小段时间，让消费者有时间切换到其他提供者。

## 下一步 {#next}

现在你已经有了提供者、消费者和注册中心。接下来可以逐步深入：

1. [定义服务](../tutorial/service-definition/)：更多方法和类型、直接用 Python 编写的定义，以及测试。
2. [使用教程](../tutorial/)：逐个学习流式调用、错误与超时、配置等主题。
3. [与其他语言互通](../interoperability/)和[集成其他框架](../integrations/)：对接 Java、Go 和 gRPC，或在 Web 应用和智能体中调用服务。
