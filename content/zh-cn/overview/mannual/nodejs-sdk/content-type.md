---
description: 按调用选择编码，限制服务格式，在混合版本集群中发现兼容实例
linkTitle: Triple 消息格式
title: 在 Node.js 中选择 Triple 消息格式
type: docs
weight: 5
---

以下功能来自 [Dubbo JS](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node)。先按[快速开始](../quick-start/)构建。示例中两个环境变量分别让提供者声明四种格式，并通告 HTTP/1.1 的可达端口。

```sh
DUBBO_TRIPLE_MEDIA=1 DUBBO_ADVERTISED_JSON_PORT=8080 pnpm --filter dubbo-node-example server
```

在另一个终端分别发送带 gRPC 帧的 ProtoJSON 和不带帧的 Protobuf。两次都应得到 `You said: Ada`。也可将 `DUBBO_CONTENT_TYPE` 改为 `application/grpc+proto` 或 `application/json`。这些环境变量由示例程序读取。

```sh
DUBBO_CONTENT_TYPE=application/grpc+json DUBBO_SHOW_POLICY=1 pnpm --filter dubbo-node-example client Ada
DUBBO_CONTENT_TYPE=application/proto pnpm --filter dubbo-node-example client Ada
```

## 给单次调用换格式

在示例的 `client.ts` 中使用下面的代码。第一次调用覆盖引用默认值，第二次恢复二进制 gRPC。两次都可以复用同一个 HTTP/2 会话。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({ name: "example-consumer" });
const client = app.reference(ExampleService, {
  group: "dubbo", version: "1.0.0",
  target: { url: "http://127.0.0.1:50051" },
  contentType: "application/grpc+proto",
});
try {
  await app.start();
  const first = await client.say({ sentence: "Ada" }, { contentType: "application/grpc+json" });
  const next = await client.say({ sentence: "Bob" });
  console.log(first.sentence, next.sentence);
} finally {
  await app.close();
}
```

优先级从高到低为单次调用、`methods.say`、引用、消费者和协议。`diagnostics.onPolicy` 可查看选择结果。若要连接明文 HTTP/1.1，改为 `target: { url: "http://127.0.0.1:8080" }, transport: { httpVersion: "1.1" }, contentType: "application/json"` 并去掉分帧覆盖。HTTP/1.1 支持普通一元 JSON、Protobuf 和自定义格式。原生 gRPC 和流式 RPC 使用 HTTP/2。使用独立传输时，分帧调用用 `createTripleTransport`，普通 HTTP 用 `createHttpTransport`。

## 限制提供者

替换快速开始中提供者的 `publish` 调用。下面有意将 `say` 限制为两种分帧格式。此时直接发 `application/proto` 会失败。若要恢复四种格式，移除方法限制。

```ts
app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: "You said: " + sentence }),
}, {
  group: "dubbo", version: "1.0.0",
  accept: ["application/grpc+proto", "application/grpc+json", "application/json", "application/proto"],
  methods: { say: { accept: ["application/grpc+proto", "application/grpc+json"] } },
});
```

`listeners.tri`、提供者、服务、方法上的 `accept` 取交集。空交集会阻止发布或重新导出。流式服务保留分帧格式，共用浏览器路由时要显式保留所需的 gRPC-Web 或 Connect 流式媒体。省略所有列表时沿用原有处理器，不发布新格式参数。

## 滚动升级与实例选择

1. 先同时开放新旧格式。使用[应用级发现](../service-discovery/)时检查 `tri.content-types`、`.h1`、`.h2` 子集和 `Say.tri.content-types` 等方法参数。明文监听通过 `protocol.tri.http1: { port: 8080, advertisedPort: 8080 }` 通告可达端口。独立随机端口不会自动通告。
2. 在切换消费者前检查路由结果。每次尝试都会在负载均衡和粘滞选择前匹配格式与 HTTP 版本，指定实例也需兼容。无匹配项时 `diagnostics.onSelection` 报 `incompatible-content-type`，调用以 `Code.FailedPrecondition` 失败。直连跳过发现检查，成功响应格式不匹配会报错，不会自动换编码重发。
3. `failback` 保留原格式，重新选址并签名。使用 `mergeable` 且配置 `merger` 时，每个参与的组和版本都要有兼容副本，`onError: "skip"` 无法跳过调用前的检查。参见[调用策略](../rpc-policy/)。
4. 对没有声明的旧 Java 实例，保留 IDL 默认二进制、`defineJavaInterface()` 或既有 `contentType: "application/json"`。`app.reference` 和 `createJavaTransport` 可显式选择 `application/triple+wrapper` 或 `application/triple+hessian2`，均要求对应名称及 `tri.serializations=hessian2`。两种名字不能互相替代。无歧义的一元方法还可使用 `application/grpc+json` 或 `application/json`。重载保留 [Wrapper 和参数类型](../java-interop/)。Node.js 提供者发布的是 Protobuf IDL。

## 安装自定义 HTTP 编解码器

下面的例子编码一条 Protobuf 消息，适用于一元 POST。

```ts
import type { TripleCodec } from "@apachedubbo/dubbo";

const codec: TripleCodec = {
  contentType: "application/vnd.triple.base64",
  serialize(message) {
    return Buffer.from(Buffer.from(message.toBinary()).toString("base64"));
  },
  parse(type, bytes) {
    const text = Buffer.from(bytes).toString("utf8");
    const binary = Buffer.from(text, "base64");
    if (binary.toString("base64") !== text) throw new Error("Invalid Base64");
    return type.fromBinary(binary);
  },
};
```

两端在 `createDubbo` 中传入 `codecs: [codec]`。将 `codec.contentType` 加入提供者每层适用的允许列表，客户端用 `contentType: codec.contentType`。直接使用 `createHttpTransport` 时向传输传入 `codecs` 和 `contentType`，省略 `useBinaryFormat`。后缀匹配 `[a-z][a-z0-9-]{0,47}`。对不兼容的改动使用新名称。参见 [Java](../../java-sdk/tasks/protocols/triple/content-type/)、[Python](../../python-sdk/custom-serialization/) 和[浏览器接入](../../web-sdk/deployment/)。
