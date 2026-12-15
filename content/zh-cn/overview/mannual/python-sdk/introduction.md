---
description: "Dubbo Python 的用途、功能与安装。"
linkTitle: 简介
title: 简介
type: docs
weight: 1
---

Dubbo Python 是 Apache Dubbo 的 Python 实现，用于构建相互调用的服务。服务之间调用所需的工作，包括找到提供者、分配调用和处理失败，都在应用内部完成。它还能与其他语言的 Dubbo 框架以及 gRPC 互通。

- **应用内服务治理。** 服务发现、负载均衡、集群容错、路由和限流都在消费者中执行，不需要代理或网关。
- **跨语言互通。** 默认协议 Triple 兼容 gRPC；与其他语言的 Dubbo 框架共用注册中心，互相调用。
- **两种服务定义方式。** 编写 `.proto` 文件（IDL 模式），或者直接使用带类型注解的 Python 类（非 IDL 模式）。
- **HTTP 接入。** 浏览器和 `curl` 可以用 JSON 调用服务，并有 OpenAPI 文档描述这些服务。
- **符合 Python 习惯。** 基于 asyncio，API 带有类型注解；没有全局单例，应用通过 `async with` 启动和停止。
- **可扩展。** 支持自定义过滤器，协议、注册中心、序列化方式和负载均衡都可以替换或新增。

![Python、Java 和 Go 应用共用注册中心。Python 与 Java 通过 Triple 或 Dubbo 协议互相调用，与 Go 通过 Triple 互相调用。gRPC 应用与 Python 应用直接互相调用，浏览器通过 HTTP 访问 Python 应用。](/imgs/python/zh-cn/ecosystem.svg)

## 使用场景 {#scenarios}

| 你想要 | 从这里开始 |
|---|---|
| 用 Python 构建能够互相发现和调用的服务 | [快速开始](../quick-start/) |
| 与 Java、Go 或 gRPC 服务互相调用 | [多语言互通](../interoperability/) |
| 在 FastAPI 等 Web 框架中调用服务 | [Web 框架](../integrations/web-frameworks/) |
| 把现有服务作为工具提供给 AI 智能体 | [AI 智能体](../integrations/ai-agents/) |
| 让浏览器和 `curl` 访问服务 | [HTTP 接入](../tutorial/http/) |

## 功能特性 {#capabilities}

| 领域 | 内置支持 |
|---|---|
| [服务定义](../tutorial/service-definition/) | IDL 模式（Protobuf）、非 IDL 模式（Python 类型注解） |
| 调用方式 | 一元调用、[服务端流、客户端流、双向流](../tutorial/streaming/)、[泛化调用](../interoperability/generic/) |
| [协议](../tutorial/service-definition/#protocol) | **Triple**（默认，推荐）：基于 HTTP/2 和 [HTTP/3](../tutorial/http/#http3)，兼容 gRPC<br>Dubbo：基于 TCP，用于对接已经使用它的应用 |
| [HTTP 接入](../tutorial/http/) | JSON、REST 路由、OpenAPI、Swagger UI、ReDoc、CORS |
| [序列化](../tutorial/service-definition/#serialization) | Protobuf、Hessian2、JSON、MessagePack |
| [压缩](../tutorial/security/#compression) | gzip、deflate、bzip2 |
| [服务发现](../tutorial/service-discovery/) | ZooKeeper、Nacos；应用级、接口级 |
| [负载均衡](../tutorial/traffic-management/#loadbalance) | 随机、轮询、最少活跃、一致性哈希 |
| [集群容错](../tutorial/traffic-management/#cluster) | Failover、Failfast、Failsafe、Failback、Forking、Broadcast、Available、Zone-aware |
| [路由](../tutorial/traffic-management/#routing) | 标签路由、条件路由 |
| [限流](../tutorial/traffic-management/#limits) | 并发调用数、单位时间调用数 |
| [配置](../tutorial/configuration/) | 代码、YAML、JSON、`.properties`、环境变量、配置中心、动态配置规则 |
| [安全](../tutorial/security/) | TLS、双向 TLS、令牌 |
| [运行](../tutorial/logging-and-shutdown/) | 日志、访问日志、lifespan、优雅停机 |
| [扩展](../tutorial/extensibility/) | 过滤器、协议、注册中心、序列化、负载均衡，以及[其他扩展点](../tutorial/extensibility/#extension-points) |

## 安装 {#install}

Dubbo Python 需要 Python 3.11 或更高版本，支持 Linux、macOS 和 Windows。

{{< tabpane text=true persist=disabled >}}
{{% tab header="pip" %}}
```shell
pip install apache-dubbo
```
{{% /tab %}}
{{% tab header="uv" %}}
```shell
uv add apache-dubbo
```
{{% /tab %}}
{{< /tabpane >}}

这样就可以通过两种协议提供和调用服务，上表中的序列化方式也都已包含。需要额外依赖的功能以 extra 的形式安装，例如使用 ZooKeeper：

```shell
pip install "apache-dubbo[zookeeper]"
```

| Extra | 用途 |
|---|---|
| `zookeeper` | 使用 ZooKeeper 作为注册中心、配置中心或元数据中心 |
| `nacos` | 使用 Nacos 作为注册中心、配置中心或元数据中心 |
| `nacos-sdk` | 使用[官方 Nacos SDK](../tutorial/service-discovery/#registry)，在地址上指定 `client=nacos-sdk` |
| `protoc` | 由 `.proto` 文件生成代码 |
| `http3` | 在 HTTP/3 上运行 Triple |
| `properties` | 读取 `.properties` 配置文件 |
| `uvloop` | 通过 `uvloop.run(main())` 使用 [uvloop](https://github.com/MagicStack/uvloop) 事件循环，不支持 Windows |

## 接下来 {#next}

- [快速开始](../quick-start/)：编写一个提供者和一个消费者，再用注册中心把它们连接起来。
- [使用教程](../tutorial/)：逐个学习各项功能。
- [配置参考](../configuration-reference/)：查找配置项及其默认值。
- [架构设计](../architecture/)：了解框架背后的核心理念。
- [示例](https://github.com/apache/dubbo-python/tree/main/samples)：可以直接运行的完整程序。

如需报告问题或提出功能需求，请前往 [Apache Dubbo issue 列表](https://github.com/apache/dubbo/issues/new/choose)，组件选择 **Python SDK (apache/dubbo-python)**。
