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

Nacos 开启鉴权时，为示例设置 `DUBBO_REGISTRY_USERNAME` 和 `DUBBO_REGISTRY_PASSWORD`。使用 Nacos v3 作为元数据中心的 Node.js 提供者还需要可写入接口映射和远程元数据的 Config 账号。为提供者设置 `DUBBO_NACOS_WRITER_USERNAME` 和 `DUBBO_NACOS_WRITER_PASSWORD`，也可直接设置 `nacosConfigWriter`。消费者使用运行时账号。如果 Nacos 部署限制 Config 写入，可通过 `metadataReport.registry` 选择与 Java 共享的独立元数据中心。[Nacos HTTP API 配置](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-node/README.md#nacos-http-apis)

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

### 恢复元数据和映射

提供方使用远端元数据时，先写入 revision 对应的元数据，再写接口到应用的映射，最后注册实例。使用本地元数据时省略第一步。可以扩展上文的 `metadataReport` 配置。

```ts
const metadataReport = {
  registry: "metadata", check: true, retryTimes: 2,
  retryPeriodMs: 500, cycleReportMs: 60_000,
};
```

这里每次上报最多额外尝试两次，每次间隔 500 毫秒。每分钟重新检查并补写元数据和映射，revision 不变时不会重复注册实例。默认关闭周期上报。设置 `check: false` 后允许后台发布，应用启动成功时仍需检查 `status().exportsReady`。对同时设置 `register: false` 和 `subscribe: false` 的独立元数据中心，`check` 也控制初次连接检查。命名注册中心保持独立检查。通过 `status().registries.main.report` 查看失败阶段和尝试次数，通过 `publish.state` 查看整体发布结果。

### 在消费端重启后复用元数据

默认仅使用内存缓存。需要跨进程重启复用时，给 `discovery.cache` 设置私有目录的绝对路径 `directory`、从密钥管理系统读取的 32 字节 `key`（Uint8Array）及正数 `maxAgeMs`。缓存文件按消费应用、注册中心、元数据中心和凭据隔离，使用 AES-256-GCM 加密。不要将密钥放进缓存目录。撤销访问权限时同步轮换密钥。

缓存的映射只能预先查询实例，消费端仍需实时确认映射。只有当前实例声明相同 revision 时才能复用远端元数据。本地元数据仍从提供者读取。不会从磁盘恢复实例地址，缓存损坏或过期时回到在线查询。

### 先选注册中心，再选实例

默认的 `registryStrategy: "merge"` 合并地址并去重。如果两个中心分别有 1 台和 9 台实例，想按中心权重分配流量，可以为引用开启 `"zone-aware"`。下面的示例假设两个目录已分别有提供者，使用快速开始的 `ExampleService`。

```ts
const app = createDubbo({
  application: { name: "example-consumer" },
  registry: {
    east: { address: "zookeeper://127.0.0.1:2181?rootPath=/east", zone: "east", weight: 3 },
    west: { address: "zookeeper://127.0.0.1:2181?rootPath=/west", zone: "west", weight: 1 },
  },
  onEvent(event) {
    if (event.type === "registrySelection") console.log(event.id, event.reason);
  },
});
const client = app.reference(ExampleService, {
  group: "dubbo", version: "1.0.0", registryIds: ["east", "west"],
  registryStrategy: "zone-aware", registryZone: "west", registryZoneForce: true,
  check: true, loadbalance: "roundrobin",
});
await app.start();
try {
  await client.say({ sentence: "Hello" });
} finally {
  await app.close();
}
```

- 对符合标签、路由、地址和连接条件的候选，优先使用当前快照。在同等新鲜度下，按 `registryIds` 顺序先选 `preferred: true` 的可用中心，再选指定区域。**与 Java 3.3 一样，首选中心优先于强制区域。** 有严格隔离要求时，只把允许的中心写入 `registryIds`。Nacos 的 `cluster` 指实例集群，与注册中心的 `zone` 分开配置。
- `registryZone` 和 `registryZoneForce` 可按引用、方法、单次调用设置。上例中 west 缺失时启动检查失败。取消强制后，无匹配区域可按中心权重回退。省略区域且两边均可用时，约 75% 选 east，25% 选 west，随后各自轮询。中心权重默认 100，所有中心权重均为 0 时等概率抽取。
- `subscribe()` 在此模式保留同一地址的多份来源，可查看 `registryId` 和 `registryStale`。`ready(timeoutMs, signal)` 等到首个地址便返回，取消这次等待不影响其他订阅者。实际选中的中心看 `registrySelection` 事件。

### 处理短暂的 Nacos 空列表

在 Nacos 注册中心配置中显式设置 `emptyProtectionMs: 1500`，可以让首次成功返回空列表的目录短暂保留上一份可用快照，状态为 `stale`。下一次再次返回空列表立即清空，等待时间最多为 1500 毫秒，同时受上次成功检查以来的 `discovery.maxStaleMs` 限制。读取失败不会延长此期限。确认服务不存在、禁用、不健康、删除映射或 ZooKeeper 移除节点时立即摘除。默认值 0，要求首次推空就停流的业务请保留默认值。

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

一致性哈希优先使用单次调用的 `hashKey`。一元请求可在方法上配置同步取键函数。示例用请求里的 `sentence` 演示，业务中建议选择稳定的租户 ID。流式调用请直接传 `hashKey`，SDK 不会预读流。

```ts
const client = app.reference(ExampleService, {
  methods: {
    say: {
      loadbalance: "consistenthash",
      hashKeySelector: ([input]) => (input as { sentence?: string }).sentence,
      missingHashKey: "reject",
    },
  },
});
```

未设置取键函数时，Java 接口调用按 `parameters["hash.arguments"]` 选择标量参数，默认取第一个。虚拟节点数由 `parameters["hash.nodes"]` 指定，默认 160。消费端设置优先于首个候选提供方通告的方法及服务参数。缺键时默认通过 `onEvent` 发出 `hashFallback` 并使用加权随机。上例选择在派发前返回 `InvalidArgument`。

也可提供同步选择函数，从候选列表中返回一个 URL。设置 `preferReady: true` 可优先使用已建立且仍可接收请求的连接，`sticky: true` 可优先复用该方法上次成功接受请求且仍符合条件的实例。用 `excludedEndpoints` 或标签缩小选择范围。通过 `endpoint` 指定的地址也必须满足当前选择条件。方法和单次调用的路由与重试配置见 [Service 和 Reference 配置](../rpc-policy/)。

## 使用配置中心动态调整调用策略

对注册发现的引用，三个选项可以单独开启。示例使用 `routes` 读取条件和标签路由，`configurators` 读取参数覆盖规则，`affinity` 优先选择同区域提供者。直连地址不读取这些规则。

```ts
const app = createDubbo({
  application: { name: "example-consumer", parameters: { region: "east" } },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  configCenter: { registry: "main", routes: true, configurators: true, affinity: true },
  onEvent(event) {
    if (event.type === "configurator" || event.type === "affinity") console.log(event);
  },
});
```

在配置中心的 `dubbo` 分组中发布 `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators`。下面的规则把 `example-consumer` 的 Say 超时设为 800 毫秒，关闭普通重试。第二项对订阅这份规则的所有消费者生效，禁用指定提供方。

```yaml
configVersion: v3.0
scope: service
key: dubbo/apache.dubbo.demo.example.v1.ExampleService:1.0.0
enabled: true
configs:
  - side: consumer
    applications: [example-consumer]
    parameters:
      Say.timeout: 800
      Say.retries: 0
  - side: consumer
    providerAddresses: ["10.0.0.5:50051"]
    parameters:
      disabled: true
```

先应用 `<消费应用名>.configurators`，再应用 `<接口>:<版本>:<分组>.configurators`。没有版本或分组时保留冒号。文档内的 `key` 使用 `[分组/]接口[:版本]`。当前支持消费侧 `timeout`、`retries`、`weight` 和整地址的 `disabled`，前三项可带方法名前缀。超时和重试按单次调用、匹配的治理规则、原有引用策略依次取值。首次加载等待有效规则或确认配置不存在。后续更新无效时保留上次有效规则，删除后回落到下一层。已开始的流不会因禁用地址而重放。

### 同区域优先

为每个提供者设置 `application.parameters.region`。在相同分组发布 `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.affinity-router`。

```yaml
configVersion: v3.1
scope: service
key: dubbo/apache.dubbo.demo.example.v1.ExampleService:1.0.0
enabled: true
runtime: true
affinityAware:
  key: region
  ratio: 50
```

`ratio` 是匹配实例占候选实例的最低百分比。两个候选中有一个在 east，阈值为 50 时只选 east，改为 51 时两者均可使用。回退范围受禁用、强制标签及条件路由约束。默认阈值 0 在无匹配时会得到空列表，需要自动回退时使用正数。可从 `affinity` 事件查看候选数、命中数和是否回退，从 `app.status().configuratorRules` 查看监听的配置文档数。

## 管理连接与排查故障

同一应用的托管 Reference 共用连接池。连接池按地址、HTTP 版本和连接配置区分连接。Triple 连接收到 HTTP/2 对端的 SETTINGS 后才就绪，调用会遵守对端的并发流限制。收到正常 GOAWAY 时，已被接收的流可以继续完成，后续调用可新建连接。

用 `connection.maxConnectionsPerAddress` 限制同一地址和 TLS 配置的 Triple 会话数，默认 1。设为 2 时，如果长流占满对端允许的并发流，短调用可以在排队前按需打开第二个会话。所有引用仍共用应用级 `maxConnections` 总上限。会话满载不会计为连接故障。

在 Node.js 26 上，如果对端只允许一条并发流，下一次请求又要立即复用同一会话，客户端可能在派发前发送 PING，确认对端已处理上一条流。这会增加一次网络往返，仍受调用截止时间约束。此检查不会重放业务请求。

`app.reference(ExampleService, { connections: 2 })` 为该引用建立独立连接池，每个地址最多两个会话。省略 `connections` 或设为 0 时默认共享。`isolateConnections: true` 可沿用应用的每地址上限并独立建池。HTTP JSON 未指定自定义 Agent 时可以用该开关隔离 Agent，不接受正数的 Triple 会话数。引用初始化时读取配置中心的 `connections` 和 `isolate-connections`。`connectionStatus()` 为多会话池返回从 0 开始的 `sessionIndex`，为独立连接标注 `isolated`。释放引用时允许已经开始的流完成。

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
