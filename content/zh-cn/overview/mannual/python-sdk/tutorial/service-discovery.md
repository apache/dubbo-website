---
aliases:
    - /zh/docs3-v2/python-sdk/service-discovery/
    - /zh-cn/docs3-v2/python-sdk/service-discovery/
    - /zh-cn/overview/mannual/python-sdk/service-discovery/
description: 通过 ZooKeeper 或 Nacos 注册和发现服务，并用版本和分组区分服务。
linkTitle: 服务发现
title: 服务发现
type: docs
weight: 5
---

提供者总在变化：流量大时要增加实例，每次发布都要替换实例，有时实例还会崩溃。消费者不可能使用一份固定的地址列表。服务发现通过注册中心解决这个问题，注册中心是一个知道哪些提供者正在运行的服务器。

![提供者向注册中心注册，注册中心把地址及其变化通知消费者，消费者直接调用提供者。](/imgs/python/zh-cn/discovery.svg)

- 提供者启动时注册自己的地址，停止时地址会被移除。
- 消费者启动时获取所需服务的地址，之后每当地址发生变化，注册中心都会通知它。
- **调用由消费者直接发往提供者**。即使注册中心短暂不可用，消费者也会继续使用已知的地址。

Dubbo Python 内置支持 ZooKeeper 和 Nacos，其他注册中心可以通过[扩展](../extensibility/#extension-points)接入。

| 你想要 | 参见 |
|---|---|
| 让消费者自动找到提供者 | [注册中心](#registry) |
| 兼容 Dubbo 2 和 Dubbo 3 的应用，或减少注册中心的数据量 | [应用级与接口级服务发现](#mode) |
| 发布不兼容的变更 | [版本与分组](#version-group) |
| 在容器中或端口映射之后运行提供者 | [注册地址](#advertise) |

## 注册中心 {#registry}

首先安装所用注册中心的支持：

{{< tabpane text=true persist=disabled >}}
{{% tab header="ZooKeeper" %}}
```shell
pip install "apache-dubbo[zookeeper]"
```
{{% /tab %}}
{{% tab header="Nacos" %}}
```shell
pip install "apache-dubbo[nacos]"
```

在支持 `asyncnacos` 的版本中，`apache-dubbo[nacos]` 默认使用该驱动。要继续使用 Nacos 官方 SDK，安装 `apache-dubbo[nacos-sdk]`，并在注册中心、配置中心和元数据中心使用的 Nacos 地址上指定 `client=nacos-sdk`，例如 `nacos://127.0.0.1:8848?client=nacos-sdk`。

{{% /tab %}}
{{< /tabpane >}}

在提供者中，设置应用名和注册中心的地址：

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, RegistryConfig

app = Dubbo(
    # 应用名，本应用的所有实例都以它注册
    application=ApplicationConfig(name="greeter-server"),
    # 在 50051 端口提供 Triple 协议的服务
    protocols={"tri": ProtocolConfig(port=50051)},
    # 注册到哪里。"default" 是自定义的名称
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
# 要注册并对外提供的服务
app.export(GreeterImpl())
```

应用启动后，会先开始提供 `Greeter` 服务，再把它注册到注册中心。

在消费者中，配置相同的注册中心，并去掉直连时使用的 `url`：

```python
app = Dubbo(
    application=ApplicationConfig(name="greeter-client"),
    # 与提供者相同的注册中心
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
# 不写 url：从注册中心查找 Greeter 的提供者
greeter = app.refer(Greeter)
```

默认情况下，消费者会在启动时确认提供者存在：最多等待 3 秒，仍然找不到就启动失败。这样一来，服务缺失在启动时就会暴露，而不是等到第一次调用。如果两个应用互相调用，或者启动顺序不固定，可以关闭这项检查：

```python
from dubbo.config import ReferenceConfig

# 即使还没有 Greeter 的提供者，也允许启动
greeter = app.refer(Greeter, config=ReferenceConfig(check=False))
```

### Nacos 与集群 {#address}

地址的开头部分决定使用哪种注册中心，其他配置保持不变：

```python
# Nacos，使用 ID 为 dev 的命名空间
RegistryConfig(address="nacos://127.0.0.1:8848", namespace="dev")

# 由三台服务器组成的 ZooKeeper 集群
RegistryConfig(address="zookeeper://zk1:2181,zk2:2181,zk3:2181")
```

## 应用级与接口级服务发现 {#mode}

如果你用过其他语言的 Dubbo，可能知道有两种注册方式：

- **接口级**，来自 Dubbo 2。每个实例逐一注册自己的所有服务。一个应用如果有 50 个服务、100 个实例，就会产生 5000 条记录。
- **应用级**，来自 Dubbo 3。每个实例只注册一次，同样的应用只产生 100 条记录。消费者再向实例查询它提供哪些服务。

Dubbo Python 默认同时使用两种方式，因此可以与使用任一方式的应用互通。对应的配置项是 `mode`：

| `mode` | 提供者如何注册 | 消费者如何查找提供者 |
|---|---|---|
| `all`（默认） | 同时使用两种方式 | 先按应用级查找，再按接口级查找 |
| `instance` | 应用级 | 应用级 |
| `interface` | 接口级 | 接口级 |

当所有应用都使用应用级服务发现后，可以切换为 `instance`，减少注册中心的数据量：

```python
from dubbo.config import RegistryConfig, RegistryMode

# 只使用应用级服务发现
RegistryConfig(address="zookeeper://127.0.0.1:2181", mode=RegistryMode.INSTANCE)
```

一个实例提供哪些服务，这份信息称为元数据。默认情况下，消费者直接向实例获取元数据。如果希望把它存放在注册中心或单独的元数据中心，请把[应用配置](../../configuration-reference/#application)中的 `metadata_type` 设为 `remote`。如果有 Dubbo Go 3.3.2 应用使用 ZooKeeper，请保留默认值，因为它们只能从实例读取元数据。

## 版本与分组 {#version-group}

当服务发生不兼容的变更时，你无法在同一时刻替换所有应用。更好的做法是让新旧版本同时运行，再逐个迁移消费者。

为新的提供者设置版本：

```python
from dubbo.config import ProviderConfig

app = Dubbo(
    application=ApplicationConfig(name="greeter-v2"),
    # 如果与旧版本运行在同一台机器上，需要换一个端口
    protocols={"tri": ProtocolConfig(port=50052)},
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    # 本应用所有服务的版本
    provider=ProviderConfig(version="2.0.0"),
)
```

消费者只会找到与所请求版本一致的提供者。没有设置版本的提供者，只有同样没有设置版本的引用才能找到：

```python
from dubbo.config import ReferenceConfig

# 同一个应用可以同时使用两个版本，用 name 区分两个引用
# 不设置版本，找到的是同样没有版本的旧提供者
old = app.refer(Greeter, name="greeter_old")
v2 = app.refer(Greeter, name="greeter_v2", config=ReferenceConfig(version="2.0.0"))
```

**分组**以同样的方式隔离提供者，只需把 `version` 换成 `group`。当多个实现之间没有新旧之分，只是有所不同时，适合使用分组，例如每个地区一个实现。

与其他语言的 Dubbo 一样，接口、分组和版本共同标识一个服务。

## 注册地址 {#advertise}

提供者默认注册所在机器的地址。但在容器中或使用端口映射时，其他机器无法访问这个地址。这时可以指定要注册的地址：

```shell
# 无论进程监听什么地址，消费者都会连接 10.0.0.5:30051
DUBBO_IP_TO_REGISTRY=10.0.0.5 DUBBO_PORT_TO_REGISTRY=30051 python server.py
```

在配置中，它们对应[应用配置](../../configuration-reference/#application)的 `advertised_host` 和 `advertised_port`。如果应用提供多种协议，请在每个[协议](../../configuration-reference/#protocols)上分别设置 `advertised_port`。

## 完整示例 {#samples}

[04_registry](https://github.com/apache/dubbo-python/tree/main/samples/basics/04_registry)、[10_group_version](https://github.com/apache/dubbo-python/tree/main/samples/basics/10_group_version)
