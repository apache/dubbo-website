---
aliases:
    - /zh/overview/quickstart/nodejs/
    - /zh-cn/overview/quickstart/nodejs/
description: 使用 Node.js 发布和调用 Dubbo Triple 服务
linkTitle: 快速开始
title: 快速开始
type: docs
weight: 1
---

本指南使用同一个 Protobuf 服务演示 Node.js 发布、HTTP/2 Triple 调用和 HTTP/1.1 ProtoJSON 访问。示例从 `dubbo3` 分支的源码构建，以便客户端和提供者使用同一工作区中的 SDK。 [Node.js 示例源码](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

## 准备工作 {#precondition}

安装 Node.js 22 和 pnpm 8.15.9，在 `dubbo-js` 仓库根目录执行：

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm --filter dubbo-node-example build
```

## 定义和生成服务 {#defineService}

`example/dubbo-node-example/proto/example.proto` 定义了 `ExampleService` 的一元方法 `Say`。

```protobuf
syntax = "proto3";
package apache.dubbo.demo.example.v1;

message SayRequest {
  string sentence = 1;
}

message SayResponse {
  string sentence = 1;
}

service ExampleService {
  rpc Say(SayRequest) returns (SayResponse) {}
}
```

### 重新生成代码 {#generateCode}

示例已经附带生成代码。修改 Proto 后，安装 `protoc`，编译工作区的插件，再生成 TypeScript 消息和服务描述符。

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter dubbo-node-example generate
pnpm --filter dubbo-node-example build
```

## 发布服务 {#implementService}

`server.ts` 使用 `createDubbo()` 管理生命周期。启动前调用 `publish()`，可以为同一服务配置分组、版本和方法级超时或并发上限。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-provider",
  listeners: {
    tri: { host: "127.0.0.1", port: 50051, http1: { port: 8080 } },
  },
});

app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: `You said: ${sentence}` }),
}, {
  group: "dubbo",
  version: "1.0.0",
  methods: { say: { timeoutMs: 1500, concurrency: { limit: 16 } } },
});

await app.start();
```

### 启动提供者 {#startServer}

```sh
pnpm --filter dubbo-node-example server
```

`50051` 接收明文 HTTP/2 Triple 请求，`8080` 接收 HTTP/1.1 请求。示例在收到退出信号时调用 `close()`，关闭连接并撤销注册。

## 调用服务 {#accessService}

Node.js 客户端使用 `reference()` 创建类型化代理。启动检查预算由 `startup.timeoutMs` 控制，单次 RPC 超时可在调用时传入。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({ name: "example-consumer" });
const client = app.reference(ExampleService, {
  target: { url: "http://127.0.0.1:50051" },
  group: "dubbo",
  version: "1.0.0",
  startup: { mode: "check", timeoutMs: 5000 },
});

try {
  await app.start();
  const reply = await client.say({ sentence: "Hello World" }, { timeoutMs: 1000 });
  console.log(reply.sentence);
} finally {
  await app.close();
}
```

运行完整的 Triple 客户端示例。

```sh
pnpm --filter dubbo-node-example client
```

### HTTP/1.1 JSON {#http-json}

向同一服务发送 ProtoJSON 请求。

```sh
curl --fail --http1.1 \
  -H 'content-type: application/json' \
  -H 'tri-service-group: dubbo' \
  -H 'tri-service-version: 1.0.0' \
  --data '{"sentence":"Hello World"}' \
  http://127.0.0.1:8080/apache.dubbo.demo.example.v1.ExampleService/Say
```

两个调用都返回 `You said: Hello World`。URL 使用 Protobuf 服务全名和方法名 `Say`，生成的 TypeScript 代理方法名是 `say`。

## 浏览器和监控指标

保持 Node.js 提供者运行，再启动 Web 示例。访问 Vite 打印的地址，浏览器通过同源 `/rpc` 调用提供者。示例使用单次调用超时、取消信号和消息大小限制。 [Web 示例源码](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-web-example)

```sh
pnpm --filter dubbo-web-example dev --host 127.0.0.1
```

启动 Vite 时设置 `VITE_DUBBO_PROTOCOL=grpc-web`，可改用 gRPC-Web 调用同一个服务。

可观测性示例在提供者和消费者两端配置了独立的 Prometheus reader，分别从 `9464/metrics` 和 `9465/metrics` 读取指标。 [可观测性示例](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-observable-example)

接下来可[通过注册中心发现地址与配置负载均衡](../service-discovery/)、[对接 Dubbo Java 3.3](../java-interop/)，或[配置 Service 和 Reference 行为](../rpc-policy/)。

## 尝试其他编码

用 `DUBBO_TRIPLE_MEDIA=1` 重新启动示例提供者，按[消息格式指南](../content-type/)分别发送分帧 JSON 和裸 Protobuf 请求。


### 只需要直连时

在样例目录执行 `pnpm direct`。创建方负责关闭 Transport，多个客户端可共享一个 Transport。

```ts
import { createClient } from "@apachedubbo/dubbo";
import { createTripleTransport } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const transport = createTripleTransport({ baseUrl: "http://127.0.0.1:50051" });
const client = createClient(ExampleService, transport, {
  serviceGroup: "dubbo",
  serviceVersion: "1.0.0",
});
try {
  const response = await client.say({ sentence: "Hello World" }, { timeoutMs: 1000 });
  console.log(response.sentence);
} finally {
  await transport.close();
}
```
