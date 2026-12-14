---
description: 运行 Dubbo Web SDK 示例，在浏览器调用 Protobuf 服务
linkTitle: 快速开始
title: 在浏览器调用 Dubbo 服务
type: docs
weight: 1
---

Web SDK 从 Protobuf 服务描述符创建带类型的 TypeScript 客户端。本示例从浏览器调用 Node.js 提供者的 `ExampleService.Say`，可在页面切换 Triple HTTP JSON 和 gRPC-Web。[Web 示例源码](https://github.com/apache/dubbo-js/tree/dubbo3-3.0.0/example/dubbo-web-example)

## 运行示例

使用 Node.js 22 和 pnpm 8.15.9。从 `dubbo-js` 仓库的 `dubbo3-3.0.0` 标签根目录安装依赖并构建工作区。示例已附带生成的 TypeScript 文件。

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm --filter dubbo-node-example build
pnpm --filter dubbo-web-example build
```

分别在两个终端启动提供者和前端。

```sh
pnpm --filter dubbo-node-example server
```

```sh
pnpm --filter dubbo-web-example dev --host 127.0.0.1
```

打开 Vite 打印的地址，输入 `Ada` 并点击 **Send**，页面会显示 `You said: Ada`。将 **Protocol** 切换为 **gRPC-Web** 再发送，可用另一种协议调用同一个方法。启动 Vite 时设置 `VITE_DUBBO_PROTOCOL=grpc-web`，可将 gRPC-Web 设为页面初始选项。

浏览器向同源的 `/rpc` 发请求。Vite 去掉前缀并转发到提供者的 HTTP 监听地址，默认是 `http://127.0.0.1:8080`。提供者使用其他 HTTP 地址时，在启动 Vite 时设置 `DUBBO_HTTP_ORIGIN`。示例中的 `50051` 端口用于原生 HTTP/2 Triple 客户端。[Node.js 提供者文档](../../nodejs-sdk/quick-start/)

### 体验取消与超时

单次调用的截止时间为 1.5 秒，序列化后的请求和响应消息上限均为 64 KiB。要观察慢调用，可以给提供者设置模拟延迟后重启。

```sh
DUBBO_REPLY_DELAY_MS=3000 pnpm --filter dubbo-node-example server
```

发送消息后，在等待期间点击 **Cancel**，客户端会通过 `AbortSignal` 取消调用。再次发送并等待截止时间，可观察超时错误。提供者将处理器的信号传给模拟任务，调用结束时可停止该任务。

## 创建带类型的客户端

[示例 Proto](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/example/dubbo-web-example/src/util/proto/example.proto) 定义服务名称和消息结构，保持提供者和浏览器示例里的两份 Proto 一致。修改后，在仓库根目录为两端重新生成绑定。该步骤需要安装 `protoc`。

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter dubbo-web-example generate
pnpm --filter dubbo-node-example generate
```

使用生成的描述符调用后端。下面的代码可以放在示例的 `src` 目录，由浏览器运行。

```ts
import { createPromiseClient } from "@apachedubbo/dubbo";
import { createDubboTransport } from "@apachedubbo/dubbo-web";
import { ExampleService } from "./util/gen/example_dubbo.js";

const transport = createDubboTransport({
  baseUrl: new URL("/rpc", window.location.origin).href,
  readMaxBytes: 64 * 1024,
  writeMaxBytes: 64 * 1024,
});
const client = createPromiseClient(ExampleService, transport, {
  serviceGroup: "dubbo",
  serviceVersion: "1.0.0",
});
const controller = new AbortController();
const reply = await client.say(
  { sentence: "Ada" },
  { timeoutMs: 1500, signal: controller.signal },
);
console.log(reply.sentence);
```

在界面的取消操作中调用 `controller.abort()`，捕获异常后可用 `DubboError.from(error)` 读取状态码。gRPC-Web 请求头、流式调用、反向代理和 CORS 配置见[浏览器传输与部署](../deployment/)。

浏览器还可以为单次一元调用[切换 JSON 和 Protobuf](../deployment/#content-type)，并在 Network 面板核对传输格式。
