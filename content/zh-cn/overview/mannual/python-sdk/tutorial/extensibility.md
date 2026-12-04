---
description: 用过滤器在每次调用前后执行代码，以及为框架添加自己的扩展。
linkTitle: 过滤器与扩展
title: 过滤器与扩展
type: docs
weight: 10
---

应用迟早会需要一些框架没有提供的能力：按公司规定的格式校验签名、用特殊的方式选择提供者，或者接入自研的注册中心。在 Dubbo 中，**这些都可以通过扩展来实现，不需要修改框架。**

大多数应用只会用到其中一种，也就是过滤器。其他类型的扩展遵循同样的模式。

| 你想要 | 参见 |
|---|---|
| 在每次调用前后执行自己的代码 | [过滤器](#filters) |
| 拒绝某些调用 | [拒绝调用](#refuse) |
| 让过滤器每次调用执行一次，或每次尝试执行一次 | [选择过滤器的执行位置](#where) |
| 在过滤器之间共享连接或计数器 | [作用域](#share) |
| 增加文件格式、注册中心或负载均衡策略 | [扩展其他部分](#package) |
| 查找所有可以扩展的部分 | [全部扩展点](#extension-points) |

## 过滤器：在每次调用前后执行代码 {#filters}

过滤器包裹服务的每一次调用，可以查看请求、拦截请求，也可以查看结果，常用于鉴权、统计指标和记录日志。如果你了解 FastAPI 的中间件、gRPC 的拦截器，或者其他语言 Dubbo 的过滤器，它们是同一个思路。

![过滤器包裹着服务：请求依次经过 timing 和 api-key-check 到达服务，结果再原路返回。](/imgs/python/zh-cn/filters.svg)

下面的过滤器会记录每次调用花费的时间：

```python
import logging
import time

from dubbo import Invocation, Invoke, Result
from dubbo.extension import extensions
from dubbo.filter import Filter
from dubbo.url import URL

logger = logging.getLogger(__name__)


class TimingFilter(Filter):
    # 创建时会传入服务的 URL，其中包含服务名和配置
    def __init__(self, url: URL) -> None:
        self.service = url.path

    # 每次调用都会执行
    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        start = time.perf_counter()
        # 继续执行下一个过滤器，最后执行服务本身
        result = await call_next(invocation)
        elapsed = (time.perf_counter() - start) * 1000
        logger.info("%s.%s took %.1f ms", self.service, invocation.method, elapsed)
        return result


# 给过滤器命名，以便在配置中引用
extensions.register(Filter, "timing", TimingFilter)
```

通过名称启用它：

```python
from dubbo.config import ProviderConfig

# 对本应用提供的所有服务执行这个过滤器
app = Dubbo(provider=ProviderConfig(filters=("timing",)))
```

### 拒绝调用 {#refuse}

过滤器可以决定调用是否继续。下面的过滤器只放行通过[附加参数](../context/#send)携带正确 API key 的调用方：

```python
from dubbo import RpcError, Status


class ApiKeyCheckFilter(Filter):
    def __init__(self, url: URL) -> None:
        # 服务的 api-key 配置，见下文
        self.key = url.parameters["api-key"]

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        if invocation.attachments.get("api-key") != self.key:
            # 不调用 call_next，直接返回错误：服务不会执行
            error = RpcError(Status.PERMISSION_DENIED, "a valid API key is required")
            return Result(error=error)
        return await call_next(invocation)


extensions.register(Filter, "api-key-check", ApiKeyCheckFilter)
```

按照执行顺序列出两个过滤器，并设置 key：

```python
ProviderConfig(
    # 最外层的在前：timing 也会计入校验所用的时间
    filters=("timing", "api-key-check"),
    # 自定义配置，过滤器可以从 URL 中读取
    parameters={"api-key": "s3cret"},
)
```

### 选择过滤器的执行位置 {#where}

过滤器在两侧都可以使用。在消费者一侧，一次调用可能会[尝试多次](../errors-and-timeouts/#retries)，因此分为两层：`filters` 对整个调用只执行一次；`attempt_filters` 在选定提供者之后执行，每次尝试都会执行：

![在消费者中，filters 在集群容错之前执行，每次调用执行一次；attempt_filters 在选定提供者之后执行，每次尝试执行一次。提供者对收到的每次调用执行自己的 filters。](/imgs/python/zh-cn/filter-layers.svg)

例如，在 `filters` 中统计你的代码总共等待了多久，在 `attempt_filters` 中统计每个提供者各用了多久。如果你了解 Dubbo Java，它们分别对应 `ClusterFilter` 和消费者侧的 `Filter`。

| 设置在 | 配置项 | 何时执行 |
|---|---|---|
| 提供者：`ProviderConfig`、`ServiceConfig` | `filters` | 每收到一次调用执行一次 |
| 消费者：`ConsumerConfig`、`ReferenceConfig` | `filters` | 每次调用执行一次，无论尝试多少次 |
| 消费者：`ConsumerConfig`、`ReferenceConfig` | `attempt_filters` | 每次尝试执行一次 |

Dubbo 会为每个服务创建过滤器，在消费者中还会为每个提供者分别创建；当规则改变配置时，也会重新创建。如果有内容需要保留更久，或者由多个过滤器共用，请[放进作用域](#share)。

### Dubbo 自带的过滤器 {#built-in}

有些功能本身就是过滤器，通过配置项即可启用，不需要自己编写：[`token`](../security/#token)，[`executes`、`tps` 和 `actives`](../traffic-management/#limits)，以及 [`accesslog`](../logging-and-shutdown/#accesslog)。

## 作用域：共享数据和连接 {#share}

扩展经常需要一些比自己存在得更久的东西。查询权限系统的过滤器，应该复用同一个 HTTP 客户端，而不是每次调用都重新连接；统计调用次数的过滤器虽然有很多个，计数器却只能有一个。

在 Python 中，你可能会想到全局变量。但一个进程可以运行[多个应用](../../architecture/#scope)，而且连接属于打开它的那个事件循环。因此，共享的内容应该属于应用。每个应用都为此提供了一个作用域（scope），所有扩展都可以通过 `url.scope` 访问。作用域在应用中最先打开、最后关闭。

它提供了两个位置，分别用于两类内容：

| 要共享的内容 | 使用 | 由谁关闭 |
|---|---|---|
| 普通数据，例如计数器和缓存 | `url.scope.state`，一个字典 | 不需要关闭 |
| 需要 `async with` 的资源，例如客户端、连接池和后台任务 | `await url.scope.share(key, factory)` | 作用域，在应用停止时关闭 |

### 用 `state` 共享数据 {#state}

下面的过滤器统计整个应用中每个方法的调用次数。Dubbo 会为每个服务各创建一个过滤器，因此它们从 `state` 中取得同一个计数器，而不是各自创建：

```python
from collections import Counter


class CountFilter(Filter):
    def __init__(self, url: URL) -> None:
        # 第一个过滤器创建计数器，其他过滤器得到的是同一个
        self.calls = url.scope.state.setdefault((CountFilter,), Counter())

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        self.calls[invocation.method] += 1
        return await call_next(invocation)
```

键以扩展自己的类开头，这样两个扩展就不会意外使用同一个键。其中的内容会一直保留到应用停止，因此不要让它无限增长，例如为每个用户保存一项。

### 用 `share()` 共享连接 {#shared-resources}

下面的过滤器通过 HTTP 查询权限系统，判断用户能否调用这个方法。所有调用使用同一个客户端，因此连接可以复用：

```python
import httpx


def open_client() -> httpx.AsyncClient:
    return httpx.AsyncClient(base_url="http://permissions.example.com")


class PermissionFilter(Filter):
    def __init__(self, url: URL) -> None:
        self.scope = url.scope

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        # 由第一次调用打开，之后的所有调用都使用同一个客户端
        client = await self.scope.share((PermissionFilter,), open_client)

        user = invocation.attachments.get("user", "")
        response = await client.get("/permissions", params={"user": user})
        response.raise_for_status()
        if invocation.method not in response.json():
            error = RpcError(Status.PERMISSION_DENIED, f"{user} may not call {invocation.method}")
            return Result(error=error)
        return await call_next(invocation)
```

`share()` 接收一个键，以及一个返回异步上下文管理器的函数。第一次请求这个键时，作用域会在自己的任务中进入它；在此期间到达的其他请求会等待，然后得到同一个对象。如果打开失败，调用方会收到异常，下一个请求会重新尝试。资源的关闭顺序与打开顺序相反，因此，如果一个资源依赖另一个资源，它直到关闭时都可以使用后者。

### 只通过 `share()` 打开资源 {#why-share}

自己进入资源，再把它存入 `state`，看起来更简单。但 `state` 只负责保存对象，并不知道其中某个对象处于打开状态：

```python
# 不要这样做
if "client" not in self.scope.state:
    client = httpx.AsyncClient(base_url="http://permissions.example.com")
    self.scope.state["client"] = await client.__aenter__()
```

只有一次调用时，这段代码看起来可以工作，但它有三个问题：

| 问题 | 原因 | 使用 `share()` 时 |
|---|---|---|
| 打开了多个客户端，除一个以外全部丢失 | 第一次调用在 `__aenter__` 中等待时，其他调用同样找不到客户端，于是各自打开一个 | 由一个调用打开，其他调用等待 |
| 永远不会关闭 | 没有人会对字典中的对象调用 `__aexit__` | 由作用域关闭 |
| 对于某些资源，调用会失败或卡住 | 见下文 | 在作用域的任务中打开和关闭 |

第三个问题最不容易发现。许多异步资源会在后台运行任务，例如读取连接中的数据或发送心跳，并为此使用 AnyIO 的任务组（task group）。任务组属于进入它的那个任务，也必须在同一个任务中退出。如果由某次调用进入，资源就与这次调用绑定在一起：调用结束或超时的时候，资源会随之取消，或者调用本身无法正常结束。为所有调用服务的资源，必须由一个比这些调用存在得更久的任务持有，这正是作用域所提供的。

如果资源属于你自己的代码，例如服务使用的数据库，则不需要作用域。请使用 [`lifespan`](../logging-and-shutdown/#lifespan)，在其中直接编写 `async with`。

## 扩展其他部分 {#package}

凡是在配置中通过名称选择的，都是扩展：`zookeeper://`、`loadbalance="random"`、`serialization="json"`，甚至 `tri` 协议。增加自己的扩展同样只需两步：实现 Dubbo 为该部分定义的类，再给它命名。

例如，Dubbo 可以读取 YAML 和 JSON 文件，但不支持 TOML。下面的类增加了这项支持：

```python
"""dubbo_toml.py"""

import tomllib

from dubbo.config import ConfigData, ConfigParseError, ConfigParser


class TomlParser(ConfigParser):
    # 把文件内容转换为字典
    def loads(self, text: str, /) -> ConfigData:
        try:
            return tomllib.loads(text)
        except tomllib.TOMLDecodeError as error:
            raise ConfigParseError("invalid TOML configuration") from error
```

如果只在一个应用中使用，可以像前面那样用 `extensions.register` 命名。如果要在多个应用中使用，请把它做成 Python 包，并在 `pyproject.toml` 中声明名称：

```toml
# 扩展点：配置文件解析器
[project.entry-points."apache_dubbo.config.parser"]
# 名称（这里是文件后缀）和对应的类
toml = "dubbo_toml:TomlParser"
```

这样就完成了。只要安装了这个包，不需要导入，就可以使用 `Dubbo("server.toml")`。Dubbo 通过 Python 的 [entry point](https://packaging.python.org/en/latest/specifications/entry-points/) 机制找到它，并在首次用到这个名称时加载。

## 全部扩展点 {#extension-points}

| 要增加 | 实现 | Entry point 分组 | 如何选择 |
|---|---|---|---|
| 过滤器 | `dubbo.filter.Filter` | `apache_dubbo.filter` | `filters`、`attempt_filters` |
| 负载均衡策略 | `dubbo.cluster.LoadBalance` | `apache_dubbo.loadbalance` | `loadbalance` |
| 集群容错策略 | `dubbo.cluster.Cluster` | `apache_dubbo.cluster` | `cluster` |
| 路由方式 | `dubbo.cluster.Router` | `apache_dubbo.router` | `routers` |
| 注册中心 | `dubbo.registry.InterfaceRegistry`、`dubbo.registry.InstanceRegistry` | `apache_dubbo.interface_registry`、`apache_dubbo.instance_registry` | 注册中心地址的开头部分 |
| 配置中心 | `dubbo.config_center.ConfigCenter` | `apache_dubbo.config_center` | 地址的开头部分 |
| 元数据中心 | `dubbo.metadata.MetadataReport` | `apache_dubbo.metadata_report` | 地址的开头部分 |
| 协议 | `dubbo.protocol.Protocol` | `apache_dubbo.protocol` | 协议名称 |
| 序列化方式 | `dubbo.serialization.Serialization` | `apache_dubbo.serialization` | `serialization` |
| 压缩方式 | `dubbo.compression.Compressor` | `apache_dubbo.compression` | `compressor` |
| 配置文件格式 | `dubbo.config.ConfigParser` | `apache_dubbo.config.parser` | 文件后缀 |

每个类的 docstring 都说明了实现需要做什么。扩展机制背后的理念参见[架构设计](../../architecture/#microkernel)。

## 完整示例 {#samples}

[14_filters](https://github.com/apache/dubbo-python/tree/main/samples/basics/14_filters)、[15_extensions](https://github.com/apache/dubbo-python/tree/main/samples/basics/15_extensions)
