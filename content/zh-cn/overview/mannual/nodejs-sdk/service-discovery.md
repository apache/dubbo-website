---
description: 配置 Node.js SDK 的应用级服务发现和调用策略
linkTitle: 服务发现与调用策略
title: 服务发现与调用策略
type: docs
weight: 2
---

Node.js SDK 通过应用级服务发现解析 Triple 地址。发布者注册应用实例和服务元数据。消费者通过接口映射找到应用，再用实例地址和相应修订的元数据匹配服务分组、版本和协议。

## 运行应用级发现

先完成[快速开始](../quick-start/)中的构建步骤，并准备一个可访问的 ZooKeeper 或 Nacos 服务。为发布者和消费者使用相同的注册中心地址。

| 注册中心 | `DUBBO_REGISTRY_URL` |
| --- | --- |
| ZooKeeper | `zookeeper://127.0.0.1:2181` |
| Nacos 3.2 HTTP v3 | `nacos://127.0.0.1:8848?nacosApiVersion=v3` |
| Nacos 2.x HTTP v2 | `nacos://127.0.0.1:8848?nacosApiVersion=v2` |

例如，在两个终端分别执行：

```sh
export DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181'
pnpm --filter dubbo-node-example server
```

```sh
export DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181'
pnpm --filter dubbo-node-example client
```

客户端用 `subscribe().ready()` 读取地址快照，再用 `reference()` 创建的代理完成调用。设置 `DUBBO_PROVIDER_APP=example-provider` 可以显式订阅此应用。设置 `DUBBO_URL` 时，示例使用直连地址。多个直连地址可用分号分隔。

跨机器或容器运行时，将 `DUBBO_HOST` 设为提供者的监听地址，并用 `DUBBO_ADVERTISED_HOST` 声明消费者实际可达的地址。

### Nacos v3 鉴权

在发布和消费进程中设置 `DUBBO_REGISTRY_USERNAME`、`DUBBO_REGISTRY_PASSWORD`。SDK 用运行时账号访问 Naming 和读取 Config。使用 Nacos v3 发布服务且将其作为元数据中心时，通过 `DUBBO_NACOS_WRITER_USERNAME`、`DUBBO_NACOS_WRITER_PASSWORD` 为发布者配置具有相应 Config 写入权限的身份。消费者只需运行时身份。 [Nacos v3 配置参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#nacos-http-apis)

### 配置中心

给示例设置 `DUBBO_CONFIG_CENTER=1`，相当于给 `createDubbo()` 传入 `configCenter: { registry: "main" }`。SDK 读取 `dubbo` 组中的 `dubbo.properties`，也读取应用名对应分组中的应用配置。显式的 JS 设置优先于配置中心的对应值，单次调用参数优先于方法和引用的默认值。

```properties
dubbo.consumer.sticky=true
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.say.parameters.zone=local
```

## 发布、引用和调用参数

| 位置 | 示例 |
| --- | --- |
| `publish()` | `group`、`version`、`delayMs`、`weight`、`parameters`。在 `methods.say` 下设置提供端 `timeoutMs` 和 `executes`。 |
| `reference()` | `check: true` 和 `checkTimeoutMs` 控制启动检查。设置 `loadbalance: "roundrobin"` 或 `"leastactive"` 选择地址，用 `preferReady` 优先使用已有容量的连接。 |
| 引用选项中的 `methods.say` | 用 `actives` 限制并发调用。幂等方法可配置 `idempotent: true`、`retries` 和 `retryBackoffMs`。 |
| `client.say(request, options)` | 用 `timeoutMs`、`signal`、`headers` 或 `waitForReady` 控制这一次调用。就绪等待和重试都计入调用的总预算。 |
| `createDubbo({ connection })` | 配置 `connectTimeoutMs`、`tcpKeepAliveMs`、`tcpNoDelay` 和 `recoveryInitialDelayMs`，管理建连、TCP 保活和失败恢复。通过 `connectionStatus()` 查看连接状态。 |

示例服务的 `Say` 不修改状态，因此可以开启幂等重试。每次配置应与实际 RPC 的语义一致。完整接口还支持订阅快照更新、释放引用和选择可用连接。 [Node.js SDK API 参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md)
