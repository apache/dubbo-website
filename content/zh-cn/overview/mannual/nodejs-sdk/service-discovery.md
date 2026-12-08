---
description: 使用 Nacos 或 ZooKeeper 发现服务地址，配置客户端负载均衡和连接恢复
linkTitle: 服务发现与负载均衡
title: 服务发现、负载均衡与连接管理
type: docs
weight: 2
---

Node.js SDK 使用 Dubbo 应用级服务发现。提供者注册应用实例并发布服务元数据。消费者根据服务接口找到提供应用，订阅这些应用的实例，再按实例上的修订号读取元数据，组装出与接口、分组和版本匹配的 Triple 地址。每次 RPC 根据路由规则、连接健康状态和负载均衡策略从地址目录中选择目标。

## 接入注册中心

按[快速开始](../quick-start/)构建示例，准备一个可访问的注册中心。提供者与消费者使用同一个注册中心地址。

| 注册中心 | `DUBBO_REGISTRY_URL` 示例 |
| --- | --- |
| ZooKeeper | `zookeeper://127.0.0.1:2181` |
| ZooKeeper 集群 | `zookeeper://zk-a:2181?backup=zk-b:2181,zk-c:2181` |
| Nacos 3.2 HTTP v3 | `nacos://127.0.0.1:8848?nacosApiVersion=v3` |
| Nacos 2.x HTTP v2 | `nacos://127.0.0.1:8848?nacosApiVersion=v2` |

下面以 ZooKeeper 为例，在两个终端各启动一个同名提供应用的实例。同一主机上的实例分别使用不同的 Triple 端口和 HTTP JSON 端口。

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' pnpm --filter dubbo-node-example server
```

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' DUBBO_TRIPLE_PORT=50053 DUBBO_JSON_PORT=8081 \
  pnpm --filter dubbo-node-example server
```

在第三个终端运行消费者。示例执行 RPC 前会打印当前地址快照。停止一个提供者，等注册中心处理注销后重新运行客户端，即可看到仍在线的地址。

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' pnpm --filter dubbo-node-example client
```

跨主机或容器部署时，用 `DUBBO_HOST` 指定监听地址，用 `DUBBO_ADVERTISED_HOST` 指定消费者实际可访问的地址。消费者可设置 `DUBBO_PROVIDER_APP=example-provider`，直接订阅该应用并跳过接口到应用的映射查询。示例也支持通过 `DUBBO_URL` 直连，多个地址用分号分隔。

### 配置命名注册中心

通过 `createDubbo({ registry })` 配置一个或多个命名注册中心。使用 Nacos 时，确保消费者查询的 `namespace` 和 `group` 与提供者一致。提供者用 `cluster` 指定注册集群，消费者可用 `clusters` 显式指定要查询的集群列表。使用 ZooKeeper 时，两端使用相同的注册根路径，可通过 `sessionTimeoutMs` 调整会话超时。ZooKeeper 在支持的版本上使用原生 watch，并通过读取校准状态。Nacos 使用共享轮询。两者均可通过 `pollIntervalMs` 调整校准间隔。

在 `publish()` 或 `reference()` 中通过 `registryIds` 选择注册中心。注册中心配置中的 `register` 和 `subscribe` 分别控制是否参与发布和发现。SDK 会合并多个注册中心返回的地址，同一地址优先采用较新的数据。注册中心读取失败时，最近一次成功的快照可在 `discovery.maxStaleMs` 内继续使用。用 `status().registries` 查看实例和映射快照的状态。

Nacos 开启鉴权时，为示例设置 `DUBBO_REGISTRY_USERNAME` 和 `DUBBO_REGISTRY_PASSWORD`。使用 Nacos v3 作为元数据中心的 Node.js 提供者还需要可写入接口映射和远程元数据的 Config 账号。为提供者设置 `DUBBO_NACOS_WRITER_USERNAME` 和 `DUBBO_NACOS_WRITER_PASSWORD`，也可直接设置 `nacosConfigWriter`。消费者使用运行时账号。如果 Nacos 部署限制 Config 写入，可通过 `metadataReport.registry` 选择与 Java 共享的独立元数据中心。[Nacos HTTP API 配置](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#nacos-http-apis)

如需用 Nacos 发现实例、用 ZooKeeper 存储元数据，把下面的 `registry` 和 `metadataReport` 一起传给 `createDubbo()`。使用内嵌 Derby 的 Nacos 可采用这种方式处理并发发布。Java 侧设置 `dubbo.registry.use-as-metadata-center=false` 和 `dubbo.metadata-report.address=zookeeper://127.0.0.1:2181`。

```ts
const registry = {
  main: {
    address: "nacos://127.0.0.1:8848",
    nacosApiVersion: "v3" as const,
    useAsMetadataCenter: false,
    username: process.env.DUBBO_REGISTRY_USERNAME,
    password: process.env.DUBBO_REGISTRY_PASSWORD,
  },
  metadata: {
    address: "zookeeper://127.0.0.1:2181",
    register: false,
    subscribe: false,
  },
};
const metadataReport = { registry: "metadata" };
```

## 查看地址目录和配置负载均衡

用 `reference()` 调用服务，需要观察地址变化时再通过 `subscribe()` 显式建立订阅。用 `ready(timeoutMs)` 等待首个匹配地址，`current()` 读取最近一次快照，`watch()` 返回取消监听的函数。目录中的地址还须通过路由和连接检查，才能承接调用。

下面用快速开始中的服务描述符创建消费者。Reference 默认使用加权轮询，第二次调用改用租户键进行一致性哈希。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  application: { name: "example-consumer" },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  connection: {
    connectTimeoutMs: 2500,
    tcpKeepAliveMs: 30_000,
    tcpNoDelay: true,
    failureThreshold: 1,
    recoveryInitialDelayMs: 500,
    recoveryMaxDelayMs: 30_000,
  },
  onEvent(event) {
    if (event.type === "connection") {
      console.log(event.action, event.connection.url);
    }
  },
});
const options = {
  group: "dubbo",
  version: "1.0.0",
  registryIds: ["main"],
  loadbalance: "roundrobin" as const,
};
const client = app.reference(ExampleService, options);
try {
  await app.start();
  const subscription = app.subscribe(ExampleService, options);
  const stop = subscription.watch((endpoints) => console.log(endpoints.map(({ url }) => url)));
  try {
    await subscription.ready(5000);
    console.log(await client.say({ sentence: "Hello" }, { timeoutMs: 1000 }));
    console.log(await client.say({ sentence: "Hello" }, {
      loadbalance: "consistenthash",
      hashKey: "tenant-7",
      timeoutMs: 1000,
    }));
    console.table(app.connectionStatus());
  } finally {
    stop();
    subscription.close();
  }
} finally {
  app.releaseReference(client);
  await app.close();
}
```

| `loadbalance` | 地址选择方式 |
| --- | --- |
| `random` | 加权随机。消费者和提供者均未指定受支持的策略时使用。 |
| `roundrobin` | 加权轮询。该策略和 `random` 都使用提供者权重和预热配置。 |
| `leastactive` | 优先选择活跃尝试数较少的地址，统计包含正在等待连接的尝试。 |
| `shortestresponse` | 根据近期成功调用的耗时和当前活跃数选择地址。 |
| `consistenthash` | 候选地址及哈希环稳定时，同一个键选择同一个地址。Protobuf 对象入参或流式调用可用 `hashKey` 指定键。 |
| `adaptive` | 从两个候选实例中依据提供者负载反馈、本地延迟、活跃调用数、成功率和权重选择。托管的 HTTP/2 Triple 调用可使用 Dubbo Java 的负载反馈。 |

也可提供同步选择函数，从候选列表中返回一个 URL。设置 `preferReady: true` 可优先使用已建立且仍可接收请求的连接，`sticky: true` 可优先复用该方法上次成功接受请求且仍符合条件的实例。用 `excludedEndpoints` 或标签缩小选择范围。通过 `endpoint` 指定的地址也必须满足当前选择条件。方法和单次调用的路由与重试配置见 [Service 和 Reference 配置](../rpc-policy/)。

## 管理连接与排查故障

同一应用的托管 Reference 共用连接池。连接池按地址、HTTP 版本和连接配置区分连接。Triple 连接收到 HTTP/2 对端的 SETTINGS 后才就绪，调用会遵守对端的并发流限制。收到正常 GOAWAY 时，已被接收的流可以继续完成，后续调用可新建连接。

| `connection` 配置 | 作用 |
| --- | --- |
| `connectTimeoutMs`、`tcpKeepAliveMs`、`tcpNoDelay` | 连接建立时限和 TCP 套接字选项。 |
| `pingIntervalMs`、`pingTimeoutMs`、`pingIdleConnections` | HTTP/2 PING 探测。设置周期可启用探测，可单独开启空闲连接的周期性探测。 |
| `maxConnections`、`maxConcurrentCallsPerConnection`、`idleConnectionTimeoutMs` | 连接池容量、单连接并发量和空闲回收时间。 |
| `maxPendingRequests` | 每条 HTTP/2 连接等待对端流容量的队列大小。托管 Reference 默认为零，对端满载时可继续尝试其他候选地址。 |
| `failureThreshold`、`recoveryInitialDelayMs`、`recoveryMaxDelayMs` | 触发临时隔离的连续连接失败阈值，以及恢复探测的退避范围。 |
| `tls` | 应用级客户端凭据和信任设置。Reference 可用自己的 `tls` 覆盖其 RPC 使用的字段。 |

连接故障可能触发临时隔离，注册中心的地址仍可留在服务目录中。SDK 跳过该地址并按退避策略探测，成功后恢复参与选址。探测只检查连接，业务 RPC 错误也不会计入连接隔离阈值。

用 `app.connectionStatus()` 查看地址状态、是否占用连接池名额、活跃调用数、连续失败次数和下次重试时间。`app.status()` 还会报告注册中心快照和参与启动检查的 Reference。Reference 显示 `no-address` 时检查应用映射和服务标识，显示 `routing` 时检查标签和地址排除规则，显示 `unreachable` 时检查对外通告的主机、端口和 TLS 配置。
