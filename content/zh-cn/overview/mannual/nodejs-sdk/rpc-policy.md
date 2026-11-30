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

用 `methods.say` 单独配置方法的执行超时、超时上限、执行并发、通告权重、负载均衡、重试或扩展参数。服务和方法都配置了 `executes` 时，会同时受两个上限约束。将处理器的 `context.signal` 传给异步任务或下游 RPC，可传播取消信号和截止时间。关闭时调用 `provider.close()` 撤销注册并等待连接上的请求收尾。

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

一次 RPC 的截止时间覆盖服务发现、建连、排队和重试。对于已发送且尚未收到响应的一元调用，普通重试需要同时设置 `idempotent: true` 和 `retries`。`retryBackoffMs` 用于设置同一截止时间内的重试间隔。流式 RPC 发出后使用同一个提供者。如果收到 `REFUSED_STREAM` 等 HTTP/2 信号，能够确认一元请求未被处理，`failover` 可以透明重试一次。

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

对于超时、重试和负载均衡等调用策略，消费者依次使用单次调用选项、JS 方法配置、JS Reference 配置和配置中心属性。应用级属性优先于全局属性。请求头和扩展参数按键合并，单次调用参数最后生效。提供者在启动时读取属性，Reference 在创建订阅时读取服务标识和订阅条件。修改服务分组、版本或提供应用后，需要重新创建 Reference。支持动态更新的调用策略会在每次 RPC 时读取。

[Node.js SDK 配置与配置中心参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#application-configuration)
