---
description: "Dubbo Python 的核心理念：微内核与扩展、精简的核心、URL 总线、应用作用域和结构化并发。"
linkTitle: 架构设计
title: 架构设计
type: docs
weight: 7
---

RPC 框架要做的许多事情，变化是彼此独立的：新的协议会出现，各家公司使用的注册中心不同，每个应用又有自己的规则。下面这些理念让这些变化互不影响。了解它们，有助于你预判框架的行为，并写出与框架契合的扩展。

其中一些是各语言的 Dubbo 共有的，另一些则来自 Python：

| 理念 | 来源 | 带来的好处 |
|---|---|---|
| [微内核与扩展](#microkernel) | Dubbo | 任何部分都可以替换或新增 |
| [以 URL 为总线](#url) | Dubbo | 各个部分、各种语言使用同一种方式描述配置 |
| [精简的核心](#small-core) | Python | 只安装用得到的部分 |
| [应用作用域](#scope) | Python | 应用就是普通对象，没有全局单例 |
| [结构化并发](#structured-concurrency) | Python | 应用停止后不会残留任何资源 |
| [协议遵循 Dubbo，代码遵循 Python](#pythonic) | 两者 | 与其他语言互通，同时 API 符合 Python 习惯 |

## 微内核与扩展 {#microkernel}

框架由一个很小的内核和围绕它的扩展组成。内核规定要做**哪些事**、按什么顺序做；每件事**具体怎么做**，由扩展决定：

![分为三层：最上层是你的代码，包括服务定义、服务实现和配置；中间是扩展，包括流量管控、注册与配置、通信、过滤器以及你自己的扩展；最下层是微内核，包括调用模型、生命周期、扩展机制和应用作用域。](/imgs/python/zh-cn/microkernel.svg)

| 环节 | 内核规定 | 扩展决定 |
|---|---|---|
| 提供服务 | 服务能够被调用之后才注册；停止时先注销，再完成剩余的调用 | 如何监听，如何写入 ZooKeeper 或 Nacos |
| 服务发现 | 消费者始终持有最新的提供者列表 | 列表从哪里获取，如何得知变化 |
| 选择提供者 | 先由路由缩小范围，再由负载均衡选出一个，失败时由集群容错处理 | 按什么规则选择，是否重试 |
| 通信 | 一次调用包含方法、参数和附加参数，并以返回值或错误结束 | 发送什么样的字节，使用什么样的连接 |

也就是说，内核要求服务必须注册，但不关心注册到哪里；要求调用必须到达提供者，但不关心使用哪种协议。正是这种分工让每个部分都可以替换：新的注册中心只要满足内核的规定，其他部分就能照常工作。

### 如何找到扩展 {#lookup}

每一类扩展都有一个接口，每个实现都有一个名称。框架在任何地方需要扩展时，做法都相同：

```python
# 名称来自 URL：...?loadbalance=roundrobin
name = url.parameters.get("loadbalance", "random")
# 找到以这个名称注册的类，必要时导入，然后用 URL 创建
balancer = extensions.get(LoadBalance, name)(url)
```

内置实现的注册方式与你编写的扩展相同：`random` 和 `zookeeper` 是 Dubbo 包中的条目，你的扩展则是你的包中的条目，并不存在另一套内部机制。因此，内置扩展能做到的，你的扩展也能做到。

### 一次调用如何经过各层 {#call}

请求在消费者中自上而下经过各层，通过网络后，在提供者中自下而上到达服务，响应则沿原路返回：

![请求在消费者中自上而下经过各层：你的调用、过滤器、集群（集群容错、路由、负载均衡）、单次尝试过滤器、协议、序列化、传输；经过网络后，在提供者中自下而上到达你的服务。响应沿原路返回。](/imgs/python/zh-cn/call-path.svg)

从过滤器到协议，每一层的形式都相同：接收一个 `Invocation`，其中包含方法、参数和附加参数；返回一个 `Result`，其中包含返回值或错误；在这两者之间调用下一层。由于各层从外部看都一样，它们可以自由组合：

- 过滤器适用于所有协议，因为它看到的是 `Invocation`，而不是字节。
- 集群容错要重试时，只需换一个提供者，再调用一次下面的层。
- 新的协议只需要发送 `Invocation` 并返回 `Result`。负载均衡、重试和过滤器都在它的上层，不需要任何改动。

如何编写扩展，参见[过滤器与扩展](../tutorial/extensibility/)。

## 以 URL 为总线 {#url}

框架的各个部分都需要从某处获得配置。如果每个部分都有自己的配置类，内核就必须了解所有配置类，包括那些尚不存在的扩展的配置类。Dubbo 的做法是用同一种形式描述一切，也就是 URL。下面的 URL 表示：版本为 1.0.0 的 `Greeter` 服务，可以在这个地址通过 Triple 访问，超时时间为 1000 毫秒，权重为 200。

```text
tri://10.0.0.5:50051/Greeter?version=1.0.0&timeout=1000&weight=200
```

应用启动时，配置会转换为 URL。从此之后，各个部分之间只传递 URL，并从中读取与自己有关的参数：

![提供者的配置变成提供者的 URL，由注册中心传递给消费者。消费者的配置和动态配置规则合并进去，扩展再从结果中读取自己的配置。](/imgs/python/zh-cn/url-flow.svg)

由此带来的结果，你可以直接利用：

- **配置可以传递。** 提供者设置自己的权重，另一台机器上的消费者在负载均衡时就能读到。`timeout`、`weight` 等常用参数在各语言中名称相同，因此其中一方是否用 Java 编写并没有区别。
- **自定义配置不需要修改框架。** 把它放进 `parameters`，你的扩展就能从 URL 中读到，参见[拒绝调用](../tutorial/extensibility/#refuse)。
- **规则可以在运行时生效。** [规则](../tutorial/configuration/#override-rules)会修改 URL 的参数，依赖它的扩展随之重新创建，扩展自身不需要为此编写代码。

有些内容无法写成文本，例如应用的作用域。它们作为 URL 的属性（attributes）随之传递，不会离开当前进程。

## 精简的核心 {#small-core}

支持的系统越多，框架往往就越容易带上所有系统的依赖库。在这里，核心只包含几乎每个应用都需要的部分：两种协议和常用的序列化方式。对 ZooKeeper、Nacos 和 HTTP/3 的支持需要额外的依赖库，因此各自是一个 extra，用到时才安装。

这得益于查找扩展的方式。内核只知道名称，某个实现在名称首次被使用时才会导入。因此，不使用 Nacos 的应用不会加载与 Nacos 有关的代码，启动也更快。你的扩展也是如此：它的依赖属于它所在的包，只影响安装了这个包的人。

## 用应用作用域代替单例 {#scope}

Dubbo Java 和 Dubbo Go 通常在一个进程中运行一个应用，许多对象由整个进程共享。例如在 Java 中，`DubboBootstrap.getInstance()` 返回的就是整个进程共用的唯一实例。这适合它们的使用方式：进程为应用而启动，也只属于这个应用。

Python 程序的组织方式有所不同。Dubbo 经常运行在其他程序之中，例如 Web 应用、Notebook 或测试，它们有自己的生命周期，也可能需要多个应用。因此，Dubbo Python 在这一点上与其他语言的实现不同：**没有全局单例**。应用就是一个普通对象，它打开的资源属于它自己：

```python
orders = Dubbo("orders.yaml")
billing = Dubbo("billing.yaml")

# 同一进程中的两个应用，各有自己的连接和配置
async with orders, billing:
    ...
```

![同一个 Python 进程中的两个应用，各自拥有独立的作用域，其中有自己的注册中心连接、客户端和状态。](/imgs/python/zh-cn/application-scope.svg)

你可以为每个测试创建一个应用，可以同时运行多个应用，也可以让应用随 Web 框架一起启动和停止。整个进程共享的只有扩展的名称表，其中只保存类，不保存连接和配置。

在应用内部，共享仍然有意义：注册中心和配置中心可以使用同一个 ZooKeeper 连接，指向同一个提供者的多个引用可以使用同一个 HTTP/2 连接。这就是**应用作用域**的职责。扩展向它请求连接，第一次请求时打开，之后的请求得到同一个连接，并由作用域在应用停止时关闭。

作用域随 URL 一起传递，即 `url.scope`。因此，扩展只需要一个 URL：配置在参数中，与其他扩展共享的内容在作用域中。如何在扩展中使用，参见[作用域：共享数据和连接](../tutorial/extensibility/#share)。

## 结构化并发 {#structured-concurrency}

RPC 框架在后台要做许多事情：监听注册中心、维持连接、处理调用。如果使用 `asyncio.create_task()`，这些任务会各自独立运行，必须有人记得停止它、等待它结束，并检查它的错误。一旦遗漏，问题会在之后才暴露出来，例如一直没有关闭的连接，或者没有人看到的错误。

Dubbo Python 遵循的是一条规则：**谁打开，谁关闭；任何东西都不会比它的所有者存在得更久。** 这就是结构化并发。任务在某个代码块中启动，而代码块要等任务结束后才会结束。代码块对普通代码意味着什么，对并发代码也同样如此：你可以看到一件事从哪里开始，到哪里结束。

在你的代码中，这个代码块就是 `async with`：

```python
async with app:
    # 应用需要的一切都已打开
    await app.serve_forever()
# 一切都已关闭：没有残留的任务或连接
```

在代码块内部，应用依次打开各个部分，再以相反的顺序关闭。图中的每一条都处于上面一条的范围之内，在整个生命周期中都可以依赖它：

![作用域最先打开、最后关闭。在它之内依次是引用、lifespan、服务端和注册信息，注册信息最后打开、最先关闭。](/imgs/python/zh-cn/lifetimes.svg)

这个顺序是有原因的，你在自己的服务中也能体会到：

- **注册信息在最内层。** 提供者能够响应之后才会对外公布，停止响应之前就会撤回。
- **[`lifespan`](../tutorial/logging-and-shutdown/#lifespan) 用来打开你自己的资源，它包含服务端。** 你的数据库在第一次调用之前就已打开，直到最后一次调用结束后才关闭。
- **引用包含 `lifespan`。** 服务直到最后一次调用都可以调用其他服务，`lifespan` 中的代码也是如此。

这条规则还决定了出错时会发生什么：

- **启动要么全部成功，要么全部撤销。** 如果无法连接注册中心，之前打开的一切都会关闭，并向你抛出异常。
- **不会忘记停止。** 应用没有 `start()` 和 `stop()` 方法，代码块中发生异常时，应用同样会关闭。
- **离开与取消含义不同。** 离开代码块表示[优雅停机](../tutorial/logging-and-shutdown/#shutdown)，取消所在的任务则表示立即停止。

Dubbo 运行在 asyncio 上，并使用 [AnyIO](https://anyio.readthedocs.io/) 的任务组。这一模型来自 [Trio](https://trio.readthedocs.io/)，Nathaniel J. Smith 的 [Notes on structured concurrency](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/) 对它有详细的说明。

## 协议遵循 Dubbo，代码遵循 Python {#pythonic}

一个有多种语言实现的框架，需要决定哪些内容在各种语言中都应该相同。Dubbo Python 以进程的边界来划分：

| 方面 | 遵循 | 例如 |
|---|---|---|
| 其他应用能看到的 | Dubbo | 协议的字节、注册中心中的数据、参数名、规则的格式 |
| 你编写的 | Python | 类型注解、`async with`、异常、`logging`、符合 PEP 8 的命名 |

如果不做这样的划分，一种语言的习惯就会出现在所有语言中。gRPC Python 就是一个例子：它生成的代码沿用了 `.proto` 文件和其他语言的风格。下面用两者实现同一个服务：

{{< tabpane text=true persist=disabled >}}
{{% tab header="gRPC Python" %}}
```python
import asyncio

import grpc

import greeter_pb2
import greeter_pb2_grpc


class Greeter(greeter_pb2_grpc.GreeterServicer):
    # 方法名与 .proto 文件相同，编辑器不知道参数类型
    async def SayHello(self, request, context):
        if not request.name:
            await context.abort(grpc.StatusCode.INVALID_ARGUMENT, "a name is required")
        return greeter_pb2.HelloReply(message=f"Hello, {request.name}!")


async def main():
    server = grpc.aio.server()
    # 每个服务都有一个专门生成的注册函数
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
{{% tab header="Dubbo Python" %}}
```python
import asyncio

from dubbo import Dubbo, RpcError, Status

from greeter_dubbo import GreeterServicer
from greeter_pb2 import HelloReply, HelloRequest


class GreeterImpl(GreeterServicer):
    # 符合 Python 习惯的方法名，以及编辑器可以检查的类型
    async def say_hello(self, request: HelloRequest) -> HelloReply:
        if not request.name:
            raise RpcError(Status.INVALID_ARGUMENT, "a name is required")
        return HelloReply(message=f"Hello, {request.name}!")


async def main() -> None:
    app = Dubbo()
    # 所有服务都用同一个方法注册
    app.export(GreeterImpl())

    async with app:
        await app.serve_forever()


asyncio.run(main())
```
{{% /tab %}}
{{< /tabpane >}}

从网络上看，两者没有区别，gRPC 客户端可以调用其中任何一个。区别在于你要编写的代码，以及何时能够发现错误：

| 方面 | gRPC Python | Dubbo Python |
|---|---|---|
| 方法名 | 与 `.proto` 文件相同，`SayHello` | 符合 Python 习惯，`say_hello` |
| 生成的服务类中的类型 | 没有，编辑器无法补全或检查 `request` | 请求和响应都有类型注解 |
| 忘记实现某个方法 | 有人调用时才以 `UNIMPLEMENTED` 失败 | 创建对象时抛出 `TypeError` |
| 注册服务 | 每个服务使用各自生成的函数 | `app.export()` |
| 返回错误 | `await context.abort(...)` | `raise RpcError(...)` |
| 启动和停止 | `start()`、`wait_for_termination()`、`stop()` | `async with` |

以上对比基于 `grpcio-tools` 1.86 生成的代码。

与其他语言的 Dubbo 之间，也是同样的划分方式。分组、版本、集群容错等概念含义相同，因为它们从外部可见；类及其结构则有所不同，因为它们遵循 Python 的习惯。

## 了解更多 {#more}

- [过滤器与扩展](../tutorial/extensibility/)：在自己的扩展中运用这些理念。
- [源码](https://github.com/apache/dubbo-python)：可以从 `Dubbo` 类开始阅读，它展示了应用按什么顺序打开各个部分。
- [CONTRIBUTING.md](https://github.com/apache/dubbo-python/blob/main/CONTRIBUTING.md)：搭建开发环境并参与贡献。
