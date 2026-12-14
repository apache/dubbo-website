---
description: 按应用、服务、方法和单次 RPC 配置发布、订阅、超时、并发、路由和重试
linkTitle: Service 和 Reference 配置
title: RPC Service 和 Reference 配置
type: docs
weight: 4
---

用 `createDubbo({ service, reference })` 设置应用默认值，用 `publish()` 配置某个服务导出，用 `reference()` 或 `referenceJava()` 配置某个服务引用。通过 `methods` 控制具体方法，也可在发起调用时传入参数，对单次 RPC 生效。Protobuf 和托管的 Java 接口客户端都支持 Reference 调用策略。

## Service 发布与执行

下面的提供者使用[快速开始](../quick-start/)生成的描述符，在监听端口绑定后延迟 500 毫秒发布服务。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const provider = createDubbo({
  application: { name: "example-provider" },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  protocol: { tri: { host: "127.0.0.1", port: 50051 } },
  service: { timeoutMs: 1500, executes: 32 },
});

provider.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: `You said: ${sentence}` }),
}, {
  group: "dubbo",
  version: "1.0.0",
  registryIds: ["main"],
  delayMs: 500,
  weight: 100,
  warmupMs: 0,
  parameters: { team: "examples" },
  methods: {
    say: { timeoutMs: 900, maxTimeoutMs: 1500, executes: 8 },
  },
});
await provider.start();
```

| Service 配置 | 作用 |
| --- | --- |
| `group`、`version`、`protocol`、`registryIds` | 设置服务标识，选择命名协议监听器和发布注册中心。 |
| `export`、`register`、`delayMs` | `export: false` 禁用路由与元数据发布。`register: false` 保留直连路由。正数延迟路由生效和发布，零和 `-1` 均在启动期间绑定端口后导出。 |
| `timeoutMs`、`maxTimeoutMs`、`executes` | 请求没有截止时间时，用 `timeoutMs` 提供默认值。`maxTimeoutMs` 限制客户端传入的截止时间，`executes` 限制并发执行，达到上限时返回 `ResourceExhausted`。 |
| `weight`、`warmupMs`、`tag`、`deprecated` | 通告流量权重、预热时长、路由标签和服务弃用标记。`warmupMs: 0` 表示立即使用完整权重。 |
| `loadbalance`、`retries`、`parameters` | 通告默认负载均衡策略、重试次数或扩展参数。消费者自己的策略优先于通告的默认值。 |

用 `methods.say` 单独配置方法的执行超时、超时上限、执行并发、通告权重、负载均衡、重试或扩展参数。默认情况下，服务和方法都配置了 `executes` 时，会同时受两个上限约束。将处理器的 `context.signal` 传给异步任务或下游 RPC，可传播取消信号和截止时间。关闭时调用 `provider.close()` 撤销注册并等待连接上的请求收尾。

设置 `executesScope: "method"` 后，服务的 `executes` 为每个方法提供默认值。例如，服务设为 1、Say 设为 2 时，两个 Say 和另一个方法的一个请求可以同时执行。方法设为 0 表示该方法不限额。启动配置属性为 `executes-scope=method`。

同一监听器上的服务可以共用 `protocol.tri.register` 和 `protocol.tri.parameters`。例如，在上面的 `tri` 中加入 `register: false`，需要公开发现的服务再在 `publish()` 中显式设置 `register: true`。仅直连的监听器不会出现在发布的端点列表中。注册开关不限制直连访问。

对这两个选项，JS 配置优先于 properties。JS 内部按应用参数、服务默认值、具名 provider、选定协议、具体服务的顺序覆盖，参数按键合并。properties 在每个作用域内优先读取具体服务，再依次读取 `dubbo.protocols.<id>`、`dubbo.protocol` 和提供方默认值。协议参数会进入服务元数据，请勿放入凭据。

### 服务令牌

在上例的 `publish()` 选项中加入 `token: true`，每次导出会生成一个 UUID。也可以设置固定令牌。通过服务发现调用时，`reference()` 和 `referenceJava()` 会在每次尝试前读取选中实例的服务令牌。切换提供方时，客户端随之切换令牌。

直连 HTTP 地址时没有发现元数据。使用固定令牌，在对应引用中设置 `headers: { token: serviceToken }`。显式请求头优先，避免在多个信任范围之间共用。JS 提供方在调用业务方法前校验一元、流式和 HTTP JSON 请求。令牌缺失或错误时返回 `PermissionDenied`，HTTP JSON 返回 403。

服务令牌与注册中心登录凭证相互独立。能读取服务元数据的客户端也能看到令牌。请限制读取权限，使用 TLS，避免把令牌放在 URL 或日志中。已有的 `parameters.token` 也会触发校验，显式 `token: false` 可以关闭继承的设置。

### Basic 鉴权与请求过滤器

分别在提供方和消费方的进程中读取凭证。Java 端配置 `auth=true`、`authenticator=basic` 以及相同的用户名和密码。以下片段展示两个进程各自的配置。

```ts
const username = process.env.DUBBO_RPC_USERNAME;
const password = process.env.DUBBO_RPC_PASSWORD;
if (!username || !password) throw new Error("Missing RPC credentials");
const auth = { username, password };
provider.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence }),
}, { auth, group: "dubbo", version: "1.0.0" });

const client = consumer.reference(ExampleService, {
  auth, group: "dubbo", version: "1.0.0",
  filters: [({ headers, method }) => {
    headers.set("x-client", "orders");
    return code => console.log(method, code);
  }],
});
```

`referenceJava()` 同样支持 `auth`。显式的 `Authorization` 请求头优先。JS 不将这组凭证写入服务元数据。Basic 只编码凭证，生产环境请使用 TLS。凭证错误时 JS 返回 `Unauthenticated`，HTTP JSON 返回 401。如果还配置了服务令牌，两项检查都必须通过。

`filters` 按默认配置、具名模板、具体服务或引用、方法、单次调用的顺序执行。最后一层仅限消费方。消费方每次逻辑调用执行一次，重试不会重复进入。提供方在鉴权成功后、业务执行前运行过滤器。过滤器可改写请求头、使用 `signal` 取消异步检查，或抛出 `DubboError` 拒绝请求。可选的结束函数按逆序执行，成功收到 0，失败或取消收到对应状态码。流式调用在流结束时回调。不要记录完整请求头。

### 限制 Triple 监听器的流量

```ts
const app = createDubbo({
  application: { name: "order-api" },
  protocol: {
    tri: {
      host: "127.0.0.1", port: 50051, accepts: 256,
      triple: {
        maxMessageSize: 1024 * 1024,
        maxDecompressedMessageSize: 512 * 1024,
        maxBodySize: 4 * 1024 * 1024,
        maxResponseBodySize: 8 * 1024 * 1024,
        maxHeaderSize: 16384, maxHeaderListSize: 16384,
        maxConcurrentStreams: 64,
      },
    },
  },
  connection: { maxConnections: 32, maxConnectionsPerAddress: 2 },
});
```

`accepts` 控制每个监听器的入站 TCP 连接数，0 表示不设上限。明文 HTTP/1 JSON 使用独立监听器，TLS 可由两个 HTTP 版本共用端口。`triple.maxHeaderSize` 限制 HTTP/1 请求头。HTTP/2 使用 `maxHeaderListSize`，每个字段额外计入 32 字节。超出时底层可能在处理器返回 431 前直接重置该流。

`maxMessageSize` 限制收发的每条 RPC 消息。未修改路由器默认值时为 4 MiB，同时配置时取更小的显式限制。`maxDecompressedMessageSize` 进一步限制每条压缩请求解压后的大小。`maxBodySize` 和 `maxResponseBodySize` 分别累计一次请求和响应实际传输的消息字节数，计入每帧 5 字节前缀，不计终态和尾部信息。HTTP/1 JSON 消息没有帧前缀。流超限时，之前的消息可能已送达。

`maxConcurrentStreams`、`headerTableSize`、`initialWindowSize` 和 `maxFrameSize` 设置 HTTP/2 参数。`connectionInitialWindowSize` 设置连接接收窗口，最小为 65535。启动前也可用 `dubbo.protocols.tri.triple.max-body-size` 等属性配置。示例中的 `connection` 只控制出站连接。

### 单独撤销或恢复一个服务

`start()` 后用发布时的组和版本选择服务。若覆盖了发现接口名，同时传入 `interfaceName`。以下示例按顺序演示各个操作。

```ts
const orders = provider.service(ExampleService, { group: "dubbo", version: "1.0.0" });
await orders.unregister();
await orders.register();
await orders.drain(5000);
await orders.unexport();
await orders.restore();
```

`unregister()` 只撤销服务发现，直连仍可访问。`register()` 单独注册该服务。`drain(5000)` 停止接收新调用，撤销发现并最多等待 5 秒让在途处理器结束。`unexport()` 会先排空再移除路由，共用监听器的其他服务继续工作。`restore()` 恢复路由并按配置注册，`register: false` 的服务仍然仅供直连。通过 `provider.status().services` 查看 `phase`、`activeCalls`、`registration` 和 `registeredRegistryIds`。若排空超时或注册中心操作失败，SDK 恢复上一版本地路由并尝试恢复发现。补偿写入失败会通知 `onError`。

同一服务身份发布到两个监听器时，用 `protocol` 选择对应服务。请分配不同的注册中心，或将额外监听器设为仅直连。Java 元数据键无法在同一注册中心为该服务标识两个 Triple 端口。

## Reference 启动、路由与调用

在 `start()` 前创建需要启动检查的 Reference。下面的消费者使用上一步的注册中心和服务标识。`say` 方法安全可重放，因此配置一次普通重试。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const consumer = createDubbo({
  application: { name: "example-consumer" },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  reference: { loadbalance: "roundrobin", preferReady: true },
});
const client = consumer.reference(ExampleService, {
  group: "dubbo",
  version: "1.0.0",
  registryIds: ["main"],
  check: true,
  checkTimeoutMs: 5000,
  timeoutMs: 1200,
  actives: 16,
  maxPendingCalls: 32,
  methods: {
    say: { timeoutMs: 900, actives: 4, idempotent: true, retries: 1, retryBackoffMs: 50 },
  },
});

try {
  await consumer.start();
  const reply = await client.say({ sentence: "Ada" }, {
    timeoutMs: 600,
    waitForReady: true,
    headers: { "x-request-id": "request-7" },
    parameters: { tenant: "tenant-7" },
  });
  console.log(reply.sentence);
} finally {
  consumer.releaseReference(client);
  await consumer.close();
}
```

| 配置范围 | 选项与行为 |
| --- | --- |
| 订阅 | 使用提供者的 `group` 和 `version`。用 `registryIds` 选择注册中心，或用 `providedBy` 直接指定提供应用。用 `url` 配置固定地址，设置 `subscribe: false` 可要求使用直连地址。 |
| 启动 | `check: true` 要求启动时至少有一个可达且符合条件的地址，`checkTimeoutMs` 控制检查时限。`init: true` 在启动阶段订阅，`lazy: true` 将建连推迟到首次调用。`lazy: false` 将在后台探测，省略 `init` 时也会在启动时订阅。启动检查优先于这两个选项。 |
| 并发与排队 | Reference 和方法上的 `actives` 限制并发逻辑调用，包含流式调用。等待进入并发额度的调用和显式等待就绪的调用共用 `maxPendingCalls` 队列。队列满时返回 `ResourceExhausted`。 |
| 路由 | 在 Reference、方法或调用上设置 `tag`、`forceTag`、`excludedEndpoints`、`sticky`、`preferReady` 和 `loadbalance`。单次调用还可用 `endpoint` 指定符合条件的地址，或用 `hashKey` 指定一致性哈希键。参见[负载均衡与连接管理](../service-discovery/)。 |
| 截止时间与元数据 | 在 Reference、方法或调用上设置 `timeoutMs`、`headers`、`parameters`。单次调用还可用 `signal` 传入 `AbortSignal`，用 `onHeader` 或 `onTrailer` 读取响应元数据。扩展参数用于路由和选址，发送给提供者的请求元数据用 `headers` 配置。 |
| 等待就绪 | `waitForReady: true` 会在发送请求前等待符合条件的地址和可用连接容量，受调用截止时间约束。设为 `false` 时，目录为空即返回。省略时，SDK 可等待首次发现快照。 |
| 失败处理 | `cluster: "failover"` 按重试策略处理，`"failfast"` 返回选中尝试的失败。`"available"` 优先选择第一个已就绪的候选地址，最多实际发送一次请求。 |

默认情况下，显式设置的 Reference `actives` 限制整个引用。使用 `activesScope: "endpoint"` 后，应用内开启该模式的引用按提供方地址、服务身份和方法共享计数。Reference 的值成为每个方法的默认值，方法可覆盖为 0 取消限制。每个引用仍有独立的排队预算。重试切换地址前释放旧额度，流式请求在流结束时释放。对应属性为 `actives-scope=endpoint`。

一次 RPC 的截止时间覆盖服务发现、建连、排队和重试。对于已发送且尚未收到响应的一元调用，普通重试需要同时设置 `idempotent: true` 和 `retries`。`retryBackoffMs` 用于设置同一截止时间内的重试间隔。流式 RPC 发出后使用同一个提供者。如果收到 `REFUSED_STREAM` 等 HTTP/2 信号，能够确认一元请求未被处理，`failover` 可以透明重试一次。

### 多实例调用与生效配置

只有幂等的一元方法可以使用以下策略。两种策略均在选中的注册中心候选池内按地址去重，共用一次调用的截止时间，跳过粘滞选择、普通重试、结果缓存和降级。取消无法撤销对端已经执行的操作。

- `forking` 并发请求，首个成功结果返回后取消其他请求。`forks` 默认为 2，设为 0 表示所有合格地址。选择部分实例时，每次负载均衡都排除已选地址。
- `broadcast` 按目录顺序逐个调用。全部成功时返回最后一个结果，出现任何失败时最终报错。`broadcastFailPercent` 默认为 100，取值 0 到 100。将地址数乘以该百分比后向下取整，至少为 1。失败达到此数量时停止。取消、截止时间到期或订阅变化可能提前结束调用。

```ts
const reads = consumer.reference(ExampleService, {
  group: "dubbo", version: "1.0.0",
  methods: { say: { idempotent: true, cluster: "forking", forks: 2 } },
});
await reads.say({ sentence: "hello" }, {
  timeoutMs: 1000,
  onPolicy({ timeoutMs, cluster, ordinaryRetriesEnabled }) {
    console.log(timeoutMs, cluster, ordinaryRetriesEnabled);
  },
});
```

在单次调用、方法、引用（含模板及默认值）和应用中，最具体的 `onPolicy` 生效。首次选址确定预算时回调一次。选址结束仍无目标时 `selected` 为 false，早于配置解析的校验或过滤器失败可能没有回调。每项包含生效值 `value` 和来源 `source`，有对应属性或治理文档时提供 `key` 和 `document`。此例超时来自 `call`，集群策略来自 `method`。判断能否普通重试要看 `ordinaryRetriesEnabled`。报告不含请求内容、请求头、任意扩展参数或地址。

## 观测调用并配置一元 RPC 策略

`rpcObservers` 可配置在应用、Service 或 Reference 默认值、具名模板、具体服务或引用及方法上。观察器按上述顺序进入，结束时顺序相反。要只记录 Say，给 `methods.say` 配置 `rpcObservers: [accessLog(entry => console.log(entry))]`。方法上的空数组会保留上层观察器。

在消费端和提供端分别注册观察器。`accessLog` 分别记录逻辑调用、实际派发和服务执行的完成结果，包含服务、方法、作用域、可选的尝试序号、耗时和状态码。排队时取消不会产生派发记录。流在结束或取消时完成计数。`createRpcTelemetry()` 使用应用已有的 OpenTelemetry 提供器和传播器。需要链路与指标时，请安装与 SDK 版本匹配的 `@apachedubbo/dubbo-observable`，并先初始化 OpenTelemetry。只记录访问日志时可省去该包的导入和 `createRpcTelemetry()`。先启动前面的提供方，连续两次成功读取间隔小于 500 毫秒时，第二次会命中缓存。消费端应记录两次 `call` 和一次 `attempt`。

```ts
import { accessLog, createDubbo } from "@apachedubbo/dubbo-node";
import { createRpcTelemetry } from "@apachedubbo/dubbo-observable";
import { ExampleService } from "./gen/example_dubbo.js";

const consumer = createDubbo({
  application: { name: "shop-reader" },
  rpcObservers: [accessLog(entry => console.log(entry)), createRpcTelemetry()],
});
const client = consumer.reference(ExampleService, {
  url: "http://127.0.0.1:50051",
  group: "dubbo", version: "1.0.0",
  methods: {
    say: {
      idempotent: true,
      validate([request]) {
        if (!(request as { sentence?: string }).sentence) throw new Error("Missing sentence");
      },
      cache: { ttlMs: 500, maxEntries: 32, partition: () => "public-demo" },
      fallback: () => ({ sentence: "Temporarily unavailable" }),
    },
  },
});

try {
  await consumer.start();
  for (let i = 0; i < 2; i++) {
    console.log((await client.say({ sentence: "Ada" })).sentence);
  }
} finally {
  await consumer.close();
}
```

示例为公开数据使用一个缓存分区。私有数据请用可信租户和授权范围划分分区，无法确认身份时返回 `undefined` 跳过缓存。仅缓存成功的幂等 Protobuf 一元响应。每个引用、方法使用独立缓存，键还区分请求字节、请求头、服务身份、路径、地址和元数据版本。命中时只重建消息，响应头和尾部信息为空。请按业务能接受的数据延迟设置 TTL。每个方法默认最多 64 项、4 MiB 序列化响应。

`validate` 同步校验一元参数，消费端在派发前执行，服务端在鉴权后执行。仅幂等一元调用最终以 `Unavailable` 失败时，同步 `fallback` 才接收原始错误与参数。降级值不会写入缓存。`onEvent` 可区分 `cacheHit`、含原错误码的 `fallback` 和每个引用首次派发废弃方法时的 `deprecated`。提供方可在服务或方法上设置 `deprecated: true`。

## 复用配置并选择启动顺序

多个服务可以共用具名的 Provider 或 Consumer 模板。例如，把常用的并发限制和检查策略放到 `createDubbo()` 中。

```ts
const app = createDubbo({
  application: { name: "shop", manualRegister: true },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  provider: { api: { executesScope: "method", executes: 8 } },
  consumer: { reads: { check: true, timeoutMs: 1500 } },
});
app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence }),
}, { provider: "api", delayMs: -1 });
await app.start();
// 完成应用预热后再让注册中心的消费者发现该服务。
await app.register();
```

在消费应用中声明同样的 `consumer` 模板，通过 `app.reference(ExampleService, { consumer: "reads" })` 选择。相同作用域内，具体配置优先于模板，模板优先于应用默认值。方法配置也按此顺序合并。同层同时出现 JS 名和 Protobuf 方法名时，JS 名优先。显式的 0 和 false 会保留。模板名称需要在本地声明，配置中心可以通过 `dubbo.providers.api.*`、`dubbo.consumers.reads.*` 补充默认值。

手动注册只影响 `delayMs: -1` 的注册时机，端口绑定后仍可直连。`register: false` 的服务始终不注册。查看 `app.status().services` 区分监听、导出和各中心注册状态。`ready` 表示应用已运行且受检查的引用可用。若要等所有服务导出并完成应有的注册，还需检查 `exportsReady`。

迁移 Java 配置时，`compatibility: { javaDefaults: true }` 一次开启下表三项，并将并发范围默认设为 `executesScope: "method"` 和 `activesScope: "endpoint"`。每项仍可显式关闭，明确指定的并发范围优先。

未启用组合配置时，下列选项默认关闭，可以独立启用。

| 选项 | 开启后的行为 |
| --- | --- |
| `javaReferenceStartup` | 默认启动时订阅并检查，`init: false` 跳过检查。默认先导出再检查，适合互相依赖的应用。检查失败会撤销注册。若业务不能提前接收流量，设置 `module.exportBeforeCheck: false`。检查时限依次读取 `checkTimeoutMs`、`module.checkReferenceTimeoutMs`、`dubbo.module.check-reference-timeout`，最后回退至 30 秒。 |
| `javaUnaryTimeout` | 一元调用的缺省超时从 5000 ms 调整为 3000 ms。 |
| `javaFailoverRetries` | 幂等一元调用在符合 failover 重试条件时，缺省普通重试次数从 0 调整为 2。 |

后两项仅改变最终回退值。消费端配置和发现得到的首个选中提供方的有效默认值仍然优先，流式调用保持原有策略。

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
const shop = createDubbo({
  application: { name: "shop" },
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

在提供方设置 `configCenter: { registry: "main", providerConfigurators: true }`，按顺序读取 `example-provider.configurators` 和服务规则。将下列内容写入 `dubbo` 分组的 `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators`。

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

在 `reference()` 或 `subscribe()` 的第二个参数中设置 `refreshSubscription: true`，已有订阅会跟随配置中心的 `group`、`version`、`provided-by`、`registry-ids` 和 `registry-strategy`。需要动态调整的字段请留给配置中心，代码中显式设置的值优先。切换直连 URL 或改变直连与发现模式时仍需重建引用。

```ts
const client = app.reference(ExampleService, { refreshSubscription: true });
```

建议把相关字段写在同一份 properties 文档内一次更新。切换后只使用新目录，尚未派发的等待请求可能返回 `Code.Aborted`，已派发的请求和已建立的流可以完成。用 `subscription` 事件检查结果。成功替换为 `replaced`。新配置无法创建目录时，服务身份和提供应用不变则保留旧目录，记为 `retained`。若身份或提供应用同时改变，会停止向旧地址派发并记为 `blocked`，等待有效配置。

[Node.js SDK 配置与配置中心参考](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-node/README.md#application-configuration)

### 自定义鉴权与 Java 互通

在 `createDubbo({ authenticators })` 注册命名实现，在 `publish()`、`reference()` 或 `referenceJava()` 中用 `auth: { authenticator: "orders" }` 选用。消费端的 `sign(ctx)` 在每次实际选定目标后运行，可以按 `ctx.origin` 和 `ctx.group` 获取凭证并写入本次请求头。提供端的 `authenticate(ctx)` 在业务过滤器和处理函数之前验证请求。两者都可以异步执行，外部查询应遵守 `ctx.signal`。验证成功时不返回值，失败时抛错。显式的 `Code.PermissionDenied` 保留，其他鉴权异常统一返回 `Code.Unauthenticated`，异常原文不会传给对端。

Java 端启用 `auth=true`，通过 `authenticator` 指定本地实现的 Dubbo `Authenticator` SPI。两端自行约定请求头、签发与验证规则，扩展名称无需一致。Protobuf IDL、Java 接口的 Triple Hessian wrapper 和 HTTP JSON 均可传递请求头。凭证应通过 TLS 传输，避免在诊断回调中记录。注册中心的账号与服务鉴权单独配置。

### 按服务分组合并结果

`mergeable` 面向幂等一元 RPC。订阅 `group: "*"` 或逗号分隔的分组，在每个合格的 group/version 内按负载均衡选一个副本，即使两个组共用同一端口也分别调用。未配置 `merger` 时只调用第一个合格组。多个结果按选中分组的顺序交给同步合并函数。Protobuf 方法返回符合响应消息结构的字段即可。只有一个成功结果时原样返回。

```ts
import { SayResponse } from "./gen/example_pb.js";

const all = consumer.reference(ExampleService, {
  group: "east,west", version: "1.0.0", cluster: "mergeable", idempotent: true,
  merger: values => ({ sentence: values.map(v => (v as SayResponse).sentence).join(", ") }),
  onSelection({ callId, selection, phase, group, origin, reason }) {
    console.log(callId, selection, phase, group, origin, reason);
  },
});
const result = await all.say({ sentence: "hello" });
```

集合可用 `"list"` 顺序拼接、`"set"` 去重或 `"map"` 合并键值（后组覆盖前组）。`merger: true` 或 `"default"` 按返回结构选择，`false` 可以关闭继承的合并设置。默认 `mergeErrors: "fail"` 在一组失败后取消其他未完成调用。需要部分结果时可选 `"skip"`。鉴权、权限、取消、截止时间、前置条件或中止错误仍然上抛，全组失败也会报错。

### 后台补偿与逐次选址

`cluster: "failback"` 要求幂等一元方法。前台成功时直接返回响应。若前台收到 `Unavailable` 且还有重试预算，可以入队。Protobuf 默认返回空响应消息，Java 接口必须显式提供同步 `failbackResult()`，其返回值需符合业务类型。入队只表示本进程接受了补偿。以 `onEvent` 中的 `job` 跟踪 `queued → retry → succeeded / exhausted / canceled`，队满会返回 `ResourceExhausted`。

每个引用默认最多保留 100 个等待或执行中的任务（`failbackTasks`），重试间隔默认 5000 毫秒（`failbackDelayMs`），默认最多 3 次后台尝试（`retries`）。重试使用请求快照，重新选址和签名。调用方取消、释放引用、切换订阅身份、关闭应用都会取消补偿。进程退出会丢失内存任务。需要跨重启交付时，应使用持久队列和业务幂等键。

`onPolicy` 解释调用配置的来源。`onSelection` 记录每次选址，可按 `callId` 和 `selection` 关联选中、派发、响应或重新选择，也能看到空目录、候选数量和原因。后台尝试带 `job`。地址只含协议、主机和端口，不含请求头或负载。流式调用收到响应头即记为响应，流结束状态可通过 RPC observer 查看。

### 运行中重新导出服务

```ts
const handle = provider.service(ExampleService, { group: "east", version: "1.0.0" });
await handle.reexport({ group: "west", path: "orders/v2", javaDiscoveryAlias: true, weight: 80 }, 5000);
```

SDK 先校验冲突，再撤下旧地址、等待该服务在途请求结束、更新路由并重新发布元数据。共享监听的其他服务继续提供调用。排空超时或注册更新失败会拒绝操作并尝试恢复旧配置。注册中心确认写入后，消费者可能还在刷新。手动撤下或已 `unexport()` 的服务保持原有可见性。

可显式改 group、version、path、鉴权、令牌、过滤器、方法参数和权重。监听端口、注册中心成员和实现对象保持不变。若希望配置中心驱动换组、版本或路径，在发布时启用 `refreshExport: true`，并将要跟随的字段留给 Dubbo properties。代码显式设置的值优先。无效更新保留上一条有效路由。提供方 configurator 仍只接收其支持的治理参数。
