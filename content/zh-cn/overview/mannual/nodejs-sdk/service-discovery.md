---
description: 使用 Nacos 或 ZooKeeper 发现服务地址，配置客户端负载均衡和连接恢复
linkTitle: 服务发现与负载均衡
title: 服务发现、负载均衡与连接管理
type: docs
weight: 2
---

应用级发现先通过接口找到提供者应用，再订阅应用实例。消费者按实例声明的 revision 读取元数据，匹配接口、分组和版本，组成可调用的 Triple 地址。每次调用还要检查方法和媒体能力、路由及连接健康度。

## 启动提供者和消费者

先完成[快速开始](../quick-start/)。使用已有的 ZooKeeper，在两个终端分别执行下面的命令。不要同时设置 `DUBBO_URL`，示例会优先直连。

```sh
DUBBO_REGISTRY_URL=zookeeper://127.0.0.1:2181 pnpm --filter dubbo-node-example server
DUBBO_REGISTRY_URL=zookeeper://127.0.0.1:2181 DUBBO_SHOW_POLICY=1 pnpm --filter dubbo-node-example client Ada
```

在 [settings.ts](https://github.com/apache/dubbo-js/blob/dubbo3/example/dubbo-node-example/settings.ts) 中，`DUBBO_REGISTRY_URL` 也可以指向 `nacos://127.0.0.1:8848?namespace=public&nacosApiVersion=v3`。带查询参数时用引号包住整个值。鉴权配置用 `DUBBO_REGISTRY_USERNAME`、`DUBBO_REGISTRY_PASSWORD`。Nacos 3.2 的 v3 配置写入单独设置 `DUBBO_NACOS_WRITER_USERNAME` 和 `DUBBO_NACOS_WRITER_PASSWORD`，只交给发布端。两端的命名空间、实例分组和映射数据必须一致。

## 单中心与多中心

单中心使用 `registry: zookeeper("127.0.0.1:2181")`。多中心使用 `registries` 命名，`target.registries` 和服务端 `registries` 按名选择。下面默认合并两个中心的结果。切换到 `zoneAware` 时先按区域选中心，再在中心内负载均衡。只想使用一个中心时删除另一个条目，调整目标列表。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { nacos } from "@apachedubbo/dubbo-node/nacos";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-consumer",
  registries: {
    east: nacos({ address: "127.0.0.1:8848", apiVersion: "v3", zone: "east", emptyProtectionMs: 1500 }),
    west: zookeeper({ address: "127.0.0.1:2181", zone: "west" }),
  },
  connection: {
    connectTimeoutMs: 2500, tcpKeepAliveMs: 30000, tcpNoDelay: true,
    maxConnectionsPerAddress: 2, maxConcurrentCallsPerConnection: 64,
    health: { failureThreshold: 3, recoveryInitialDelayMs: 500, recoveryMaxDelayMs: 10000 },
  },
});
const ref = app.createReference(ExampleService, {
  group: "dubbo", version: "1.0.0",
  target: { registries: ["east", "west"], strategy: "merge", providedBy: "example-provider" },
  routing: { preferReady: true },
  startup: { mode: "subscribe", timeoutMs: 5000 },
  loadBalance: "roundRobin",
});
try {
  await app.start();
  const stop = ref.watch(list => console.log(list.map(item => item.url)));
  try {
    await ref.ready({ timeoutMs: 5000 });
    console.log(ref.endpoints().length);
    console.log(await ref.client.say({ sentence: "Ada" }, { timeoutMs: 1000 }));
    console.log(app.connectionStatus().map(({ state, activeCalls }) => ({ state, activeCalls })));
  } finally {
    stop();
    await ref.close();
  }
} finally {
  await app.close();
}
```

`providedBy` 已知时可直接指定提供者应用，省略后使用接口到应用的映射。只观察地址时在启动后使用 `app.subscribe({ name: ExampleService.typeName, group: "dubbo", version: "1.0.0" }, { providedBy: "example-provider" })`，通过 `current()`、`watch()`、`ready({ timeoutMs, signal })` 读取结果，结束时 `await subscription.close()`。只记录必要的字段，完整元数据可能携带令牌。

### 注册和元数据分离

例如 Nacos 管实例、ZooKeeper 管元数据。两端使用相同的 `metadataReport.registry`。`remote` 需要访问元数据中心，`local` 需要能直接访问提供者的 Triple 元数据服务。以下配置在两个应用中分别使用，应用名应不同。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { nacos } from "@apachedubbo/dubbo-node/nacos";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";

const app = createDubbo({
  name: "orders",
  metadata: { type: "remote" },
  registries: {
    instances: nacos({ address: "127.0.0.1:8848", roles: { metadata: false } }),
    metadata: zookeeper({ address: "127.0.0.1:2181", register: false, subscribe: false }),
  },
  metadataReport: { registry: "metadata", check: true, retries: 3, backoffMs: 1000 },
});
```

用 `discovery.maxStaleMs` 限制源异常时旧地址的保留期。需要跨重启复用元数据时配置 `discovery.cache` 的 `directory`、`key`、`maxAgeMs`，不同租户和环境隔离存储。Nacos 的 `emptyProtectionMs` 只给短暂空列表留出确认时间，不能长期保留已撤下服务。ZooKeeper 使用原生 watch 并在会话恢复时重建订阅。

## 选址和连接恢复

`random`、`roundRobin`、`leastActive`、`shortestResponse`、`adaptive` 和 `consistentHash` 分别适用于随机、轮询、低活跃度、低响应时间、反馈自适应和相同键的亲和选址。哈希示例见[方法策略](../rpc-policy/)。区域优先使用 `target.strategy: "zoneAware"` 和 `routing.zone`，必须同区域时加 `requireZone: true`。排除地址通过 `routing.excludedEndpoints` 配置。

共享连接池按目标复用 HTTP/2 会话。引用需要独立资源时设置 `connection: { poolSize: 2 }`。持续连接失败达到阈值后隔离故障地址，按初始延迟和上限退避探测，恢复后重新参与选址。业务错误不等同于 TCP 故障。`app.status()` 查看目录和注册状态，`app.connectionStatus()` 查看连接状态，`diagnostics.onSelection` 区分候选被过滤和真正发出的请求。

### 排查发现成功但调用失败

先检查公布地址是否能从消费者访问，再核对 TLS 主机名、group/version、路径和实例[消息格式](../content-type/)。监听器的 `advertise` 定义对外地址，`http1.advertisedPort` 定义明文 HTTP/1.1 端口。TLS 连接使用 `connection.tls` 指定信任根和客户端证书。遇到持续不可达时观察隔离、恢复事件和每次尝试的 origin，避免靠增加非幂等调用的重试来掩盖问题。
