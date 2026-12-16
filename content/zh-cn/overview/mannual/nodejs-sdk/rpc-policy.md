---
description: 按应用、服务、方法和单次 RPC 配置发布、订阅、超时、并发、路由和重试
linkTitle: Service 和 Reference 配置
title: RPC Service 和 Reference 配置
type: docs
weight: 4
---

本地配置按应用默认值、具名模板、具体服务或引用、方法、单次调用逐层细化。方法名使用描述符的本地键，例如 `say`。Java 属性、元数据和网络路径仍可使用 `Say`。先运行[快速开始](../quick-start/)，再将以下片段放到同一个示例工程中。

## 发布、预热和撤销

```ts
import { createDubbo, type ServiceOptions } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-provider",
  templates: { server: { publicApi: { weight: 100, warmupMs: 30000 } } },
  listeners: {
    api: {
      host: "127.0.0.1", port: 50051, http1: { port: 8080 },
      maxConnections: 256,
      limits: { maxMessageSize: 4194304, maxConcurrentStreams: 100 },
    },
  },
});
const options = {
  listener: "api", template: "publicApi", group: "dubbo", version: "1.0.0",
  registration: "auto", delayMs: 0, concurrency: { scope: "method" },
  parameters: { team: "examples" },
  methods: {
    say: { timeoutMs: 1500, concurrency: { limit: 16 }, advertise: { retries: 0 } },
  },
} satisfies ServiceOptions<typeof ExampleService>;
const service = app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: "You said: " + sentence }),
}, options);
await app.start();
console.log(service.status()?.phase);
process.once("SIGTERM", () => { void app.close() });
```

单监听器也可以省略 `listeners`，发布后调用一次 `await app.listen({ port: 50051 })`。`publish` 返回稳定的服务句柄。默认检查完整实现，显式 `partial: true` 时只导出已实现方法。`enabled: false` 禁用导出。`delayMs` 控制延迟，`warmupMs` 影响选址权重。

接入[注册中心](../service-discovery/)后，`auto` 在启动时自动注册，`manual` 由业务预热后调用 `await service.register()`，`private` 只提供直连。`unregister()` 撤销注册。`drain({ timeoutMs: 5000 })` 等待在途请求。`unexport()` 停止路由，`restore()` 恢复。`await service.reexport({ version: "2.0.0", weight: 40 }, { timeoutMs: 5000 })` 在同一监听器切换身份或策略，失败回滚。通过 `app.getService({ name: ExampleService.typeName, group: "dubbo", version: "2.0.0" })` 定位已发布服务。

## 订阅、方法和单次调用

```ts
import { createDubbo, type ReferenceOptions } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-consumer",
  defaults: { client: { timeoutMs: 1700 } },
  templates: { client: { reads: { loadBalance: "roundRobin" } } },
  diagnostics: {
    onPolicy: report => console.log(report.timeoutMs),
    onSelection: event => console.log(event.callId, event.phase, event.origin),
  },
});
const options = {
  template: "reads", group: "dubbo", version: "1.0.0",
  target: { url: "http://127.0.0.1:50051" },
  startup: { mode: "check", timeoutMs: 5000 },
  concurrency: { scope: "endpoint", limit: 8, maxPending: 16 },
  methods: {
    say: {
      timeoutMs: 350, idempotent: true,
      cluster: { strategy: "failover", retries: 1, backoffMs: 25 },
      loadBalance: { strategy: "consistentHash", key: req => req.sentence, missingKey: "reject" },
      validate(req) { if (!req.sentence) throw Error("empty sentence") },
    },
  },
} satisfies ReferenceOptions<typeof ExampleService>;
const client = app.reference(ExampleService, options);
try {
  await app.start();
  const controller = new AbortController();
  console.log(await client.say({ sentence: "Ada" }));
  console.log(await client.say({ sentence: "Grace" }, {
    timeoutMs: 200, signal: controller.signal,
    headers: { "x-demo": "one" }, policy: { waitForReady: true, idempotent: false },
  }));
} finally {
  await app.close();
}
```

第一条请求预算为 350 ms，第二条为 200 ms，更短的上游截止时间仍然有效。`diagnostics.onPolicy` 可核对来源。`timeoutMs` 管整个逻辑调用，等待、排队和重试都要计入。单次调用可以关闭重放，不能临时为写操作授予幂等性。`satisfies` 能在声明时定位 `methods.sya` 等拼写错误。JS 在绑定时抛出带 `path` 的 `DubboConfigError`。

### 启动和容错策略

`startup.mode` 可选 `lazy`（第一次调用才订阅）、`subscribe`（启动时订阅）、`warm`（后台预热连接）或 `check`（启动等待就绪）。启动检查的 `timeoutMs` 与调用预算独立。`app.createReference` 返回可单独关闭的引用。连接由应用统一管理。

| `cluster.strategy` | 行为与边界 |
| --- | --- |
| `failfast` / `available` | 快速返回首个失败或选择可用实例。流式方法只使用单目标策略 |
| `failover` | 按 `retries` 和 `backoffMs` 尝试其他目标 |
| `forking` | 用 `parallelism` 限制并发，取首个成功 |
| `broadcast` | 调用多个目标，`failPercent` 控制失败阈值 |
| `mergeable` | 按组调用，`merge` 合并结果。`onError: "skip"` 不能绕过缺失的媒体能力 |
| `failback` | 用 `acknowledge` 返回受理结果，`delayMs` 和 `retries` 控制后台重试。应用关闭会取消任务，队列不持久化 |

只在业务支持重复执行时开启多目标或补偿。`pnpm --filter dubbo-node-example policies` 会运行[双分组、签名、重新导出和补偿示例](https://github.com/apache/dubbo-js/blob/dubbo3/example/dubbo-node-example/policies.ts)。`diagnostics.onSelection` 通过 `callId` 关联每次选址。`phase: "dispatch"` 表示实际派发。

## 鉴权、中间件和观测

```ts
import { defineMiddleware } from "@apachedubbo/dubbo-node";

const timing = defineMiddleware(async (ctx, next) => {
  const start = performance.now();
  ctx.onFinish(code => console.log(ctx.method, code, performance.now() - start));
  await next();
});
```

将 `middleware: [timing]` 放在应用、服务、引用、方法或单次调用上。每次逻辑调用按作用域进入，完成时逆序退出。透传必须且只能调用一次 `next()`，拒绝请求可抛出 `DubboError`。流的完成回调在结束或取消时触发。直连 Transport 的 `interceptors` 处理实际请求。`observers` 可注入 `accessLog` 或从 `@apachedubbo/dubbo-observable` 导入的 `createRpcMetrics`。

服务与引用配置 `auth: { username, password }` 使用 Basic，请走 TLS。扩展签名用 `auth: { authenticator: "demo" }`，在本地 `authenticators.demo` 提供 `sign` 或 `authenticate`。鉴权先于服务业务中间件。`token: true` 会把生成的令牌写入服务元数据，须控制读取权限。直连需使用双方已知的固定 token。

IDL 一元方法在 `methods.say` 下可配置 `cache: { ttlMs: 500, partition: req => req.sentence }` 和 `fallback: (error, req) => ({ sentence: req.sentence })`。只缓存允许共享的结果，涉及身份时按可信租户分区或返回 `undefined` 跳过。回调同步执行。

## 使用配置中心设置默认值

设置 `configCenter: { registry: "main" }`，从 `dubbo` 分组读取全局 `dubbo.properties`，从与应用同名的分组读取应用级属性。服务和方法属性使用全限定接口名，方法名可用 JS 名称或 Protobuf 定义中的方法名。

```properties
dubbo.provider.delay=500
dubbo.consumer.loadbalance=roundrobin
dubbo.service.apache.dubbo.demo.example.v1.ExampleService.Say.executes=8
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.Say.timeout=900
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.Say.retry=false
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.parameters.zone=local
```

对于超时、重试和负载均衡等调用策略，消费者依次使用单次调用选项、JS 方法配置、JS Reference 配置和配置中心属性。应用级属性优先于全局属性。请求头和扩展参数按键合并，单次调用参数最后生效。提供者在启动时读取属性，Reference 在创建订阅时读取服务标识和订阅条件。默认情况下，修改服务分组、版本或提供应用后，需要重新创建 Reference。支持动态更新的调用策略会在每次 RPC 时读取。

### 本地属性与来源诊断

`externalConfig` 和 `appExternalConfig` 分别提供全局和应用级默认值。只用本地属性时可省略注册中心。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
const shop = createDubbo({
  name: "shop",
  configCenter: {
    externalConfig: { "dubbo.consumer.timeout": "3000" },
    appExternalConfig: { "dubbo.consumer.timeout": "1200" },
  },
});
await shop.start();
console.log(shop.propertySource(["dubbo.consumer"], "timeout"));
// { key: "dubbo.consumer.timeout", source: "appExternalConfig" }
await shop.close();
```

启动时 SDK 保存本地属性快照。应用级优先于全局，同一作用域内远程同名键覆盖本地键，删除后恢复本地值。`propertySource()` 按传入的前缀顺序查询每个作用域，只返回命中的标量属性名和来源，未命中返回 `undefined`。它不显示值，也不解释 JS 选项、动态规则和单次调用的覆盖结果。

### 动态调整提供方

在提供方设置 `configCenter: { registry: "main", rules: { providerConfigurators: true } }`，按顺序读取 `example-provider.configurators` 和服务规则。将下列内容写入 `dubbo` 分组的 `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators`。

```yaml
configVersion: v3.0
scope: service
key: dubbo/apache.dubbo.demo.example.v1.ExampleService:1.0.0
enabled: true
configs:
  - side: provider
    applications: [example-provider]
    parameters:
      weight: 40
      Say.timeout: 800
      Say.retries: 0
```

提供方在首次注册前读取规则，之后更新服务或方法的 `weight`、`timeout` 和 `retries`，重新发布元数据。未指定截止时间的新请求也会使用新超时。方法级设置优先于服务级默认值。已有流继续执行。初始规则无效时默认启动失败，设 `configCenter.check: false` 可用基础配置启动。运行时非法更新保留上次有效规则，删除规则恢复下层配置。规则不能改令牌、身份或重新注册已下线的服务。消费端治理另用 `configCenter.configurators` 开启。

在 Nacos 3.2 HTTP v3 环境中，分开配置运行时读账户和元数据写账户。配置读取短时失败会保留上次有效规则。通过 `app.status().services` 查看已应用的 `providerOverrides` 和尚未确认最新版本的 `pendingRegistryIds`。旧版本仍可发现时，新版本发布失败也会让 `exportsReady` 变为 false。恢复后按最新规则重新发布。

注册中心确认写入后，各成员读到的版本可能暂时不同。SDK 在更新后的首次续约时回读一次实例列表。只有同一健康、启用的实例仍匹配上次发布内容时才补发当前注册。读取失败或缺少读取权限不会触发补发。

### 动态切换订阅

在 `reference()` 或 `subscribe()` 的第二个参数中设置 `target: { refresh: true }`，已有订阅会跟随配置中心的 `group`、`version`、`provided-by`、`registry-ids` 和 `registry-strategy`。需要动态调整的字段请留给配置中心，代码中显式设置的值优先。切换直连 URL 或改变直连与发现模式时仍需重建引用。

```ts
const client = app.reference(ExampleService, { target: { refresh: true } });
```

建议把相关字段写在同一份 properties 文档内一次更新。切换后只使用新目录，尚未派发的等待请求可能返回 `Code.Aborted`，已派发的请求和已建立的流可以完成。用 `subscription` 事件检查结果。成功替换为 `replaced`。新配置无法创建目录时，服务身份和提供应用不变则保留旧目录，记为 `retained`。若身份或提供应用同时改变，会停止向旧地址派发并记为 `blocked`，等待有效配置。

[Node.js SDK 配置与配置中心参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#application-configuration)
