---
description: 为浏览器选择 RPC 传输，并配置反向代理或 CORS
linkTitle: 传输与部署
title: 浏览器传输与部署
type: docs
weight: 2
---

## 选择传输协议

| 浏览器客户端 | 对端 | 支持的调用 |
| --- | --- | --- |
| `createDubboTransport()` | 兼容浏览器 HTTP 请求的 Triple 端点。默认使用 JSON，对端支持 Protobuf 时可设置 `useBinaryFormat: true`。 | 一元和服务端流式 RPC。 |
| `createGrpcWebTransport()` | gRPC-Web 监听地址或网关。默认使用二进制 Protobuf。 | 一元和服务端流式 RPC。 |

两种传输都使用 Fetch。快速开始的 Triple 一元请求可以发给 HTTP JSON 端点，服务端流式调用需要对端返回兼容的分帧响应。对生成的流式方法，可用 `for await (const message of client.watch(request, options))` 迭代结果，其中 `watch` 换成实际方法名。浏览器传输对客户端流式和双向流式 RPC 返回 `Unimplemented`。gRPC-Web 客户端使用二进制帧，尚未实现 `grpc-web-text`。

调用原生 HTTP/2 gRPC、Triple 或 Java 接口的 Hessian2 服务，需要相应的后端端点或网关。浏览器使用可访问的 URL，Node.js 网关可用 [Node.js SDK](../../nodejs-sdk/) 发现提供者或调用 Java 接口。Web SDK 的类型化客户端使用生成的 Protobuf 描述符。也可用 Fetch 直接访问公开的 ProtoJSON HTTP 端点，按该端点的 URL 和 JSON 契约发送请求。

[快速开始](../quick-start/)中的 Node.js 提供者支持两种浏览器传输。两种传输都通过 `createPromiseClient()` 的 `serviceGroup` 和 `serviceVersion` 设置 Dubbo 路由头。客户端配置优先于对应的单次调用请求头。

```ts
import { createPromiseClient } from "@apachedubbo/dubbo";
import { createGrpcWebTransport } from "@apachedubbo/dubbo-web";
import { ExampleService } from "./util/gen/example_dubbo.js";

const client = createPromiseClient(ExampleService, createGrpcWebTransport({
  baseUrl: new URL("/rpc", window.location.origin).href,
}), {
  serviceGroup: "dubbo",
  serviceVersion: "1.0.0",
});
const reply = await client.say({ sentence: "Ada" }, { timeoutMs: 1500 });
console.log(reply.sentence);
```

对 Dubbo Java 的 HTTP/1.1 IDL 端点，互操作用例验证了 3.3.7 在禁用重复的 observer 映射后，同步一元映射可用。用例中的 3.3.0 提供者在该路径返回 HTTP 404。接入时检查具体端点提供的协议和方法映射。[Dubbo Java HTTP/1.1 兼容性说明](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-web/README.md#http11-interoperability-with-dubbo-java)

## 按调用选择消息格式 {#content-type}

以下示例使用 [Dubbo JS 3.0.0](https://github.com/apache/dubbo-js/tree/dubbo3-3.0.0/packages/dubbo-web)的 Web SDK。沿用快速开始的前端代理，提供者需同时开放两种格式。打开浏览器 Network 面板可看到第一个 POST 使用裸 Protobuf，第二个恢复为 JSON。

```ts
import { createPromiseClient } from "@apachedubbo/dubbo";
import { createDubboTransport } from "@apachedubbo/dubbo-web";
import { ExampleService } from "./util/gen/example_dubbo.js";

const transport = createDubboTransport({
  baseUrl: new URL("/rpc", window.location.origin).href,
  contentType: "application/json",
});
const client = createPromiseClient(ExampleService, transport, {
  serviceGroup: "dubbo", serviceVersion: "1.0.0",
});
const binary = await client.say({ sentence: "Ada" }, { contentType: "application/proto" });
const json = await client.say({ sentence: "Bob" });
console.log(binary.sentence, json.sentence);
```

- `createDubboTransport` 支持显式指定一元 `application/json` 和 `application/proto`。需要自动处理流式分帧时省略 `contentType`。不要传入与格式冲突的 `useBinaryFormat`。
- `createGrpcWebTransport` 使用 `application/grpc-web+proto` 或 `application/grpc-web+json`。即使消息体是 JSON，也使用 gRPC-Web 分帧。单次覆盖必须属于当前传输。冲突配置会在 Fetch 前失败，成功响应的媒体类型也会被检查。
- 对一元 IDL 自定义编码，在 `createDubboTransport` 内传入 `codecs: [codec], contentType: codec.contentType`，省略 `useBinaryFormat`。浏览器版 `TripleCodec.serialize` 返回 `Uint8Array`，`parse` 还原指定消息类型。即使设置了 `useHttpGet` 也使用 POST。后端必须开放相同的 `application/vnd.triple.<name>`。见[提供者配置](../../nodejs-sdk/content-type/)。

## 使用同源反向代理部署

部署 Vite 构建产物，并将 `/rpc/` 转发到 Dubbo 的 HTTP 监听端口。下面的 Nginx 配置去掉路径前缀，保留协议请求头，并关闭响应缓冲以支持流式传输。

```nginx
location /rpc/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_http_version 1.1;
    proxy_buffering off;
}
```

生产环境使用 HTTPS 地址。让浏览器请求同源端点，沿用浏览器的同源凭据策略。`DUBBO_HTTP_ORIGIN` 用于 Vite 的开发和预览代理，生产环境需在运行静态站点的服务中配置代理。

## 跨域调用

将传输的 `baseUrl` 设置为公开的 RPC 端点或网关地址。由该端点处理 `OPTIONS` 预检，并允许具体的前端来源。配置 CORS 中间件时，可使用 `@apachedubbo/dubbo` 提供的 `cors.allowedMethods`、`cors.allowedHeaders` 和 `cors.exposedHeaders`。额外放行应用实际发送的头，例如 `authorization`，并暴露浏览器需要读取的响应元数据。Triple 一元调用的尾部元数据通过 `Trailer-` 前缀的响应头传输。

Fetch 默认使用 `credentials: "same-origin"`。跨域发送 Cookie 时，设置 `credentials: "include"`，服务端允许凭据，并在 `Access-Control-Allow-Origin` 中返回明确的前端来源。Cookie 属性和浏览器策略仍然适用。

若直接访问支持预检的 [Java Triple HTTP 服务](../../java-sdk/tasks/protocols/triple/content-type/)，可在启动前配置协议。将示例来源替换成页面的实际协议、主机和端口。

```java
import org.apache.dubbo.config.nested.CorsConfig;

// Configure the Triple ProtocolConfig before startup.
CorsConfig cors = protocol.getTripleOrDefault().getRestOrDefault().getCorsOrDefault();
cors.setAllowedOrigins(new String[] {"https://app.example.com"});
cors.setAllowedMethods(new String[] {"POST"});
cors.setAllowedHeaders(new String[] {
    "content-type", "tri-protocol-version", "tri-service-group",
    "tri-service-version", "tri-service-timeout"
});
```

在 Network 面板确认 `OPTIONS` 和实际 `POST` 都返回匹配的 `Access-Control-Allow-Origin`。预检还应允许 POST 和请求中列出的头。只有 `Allow` 的 204 响应无法通过跨域检查。代理应在 RPC 路由之前处理预检，并按 `Origin` 区分缓存。

## 排查调用失败

| 现象 | 检查项 |
| --- | --- |
| Fetch 或预检失败 | 在浏览器 Network 面板检查公开地址、HTTPS 和 CORS，分别查看 `OPTIONS` 和 RPC 响应。 |
| HTTP 404 或路由到错误服务 | 检查代理前缀改写、全限定服务名、传输方法名及 Dubbo 分组和版本。 |
| 响应类型或分帧异常 | 确认传输与公开端点匹配。gRPC-Web 会拒绝缺少媒体类型或媒体类型不兼容的分帧响应。 |
| 流式响应集中到达 | 检查网关与反向代理的响应缓冲设置。 |
| `DeadlineExceeded`、`Canceled` 或 `ResourceExhausted` | 检查 `timeoutMs`、`AbortSignal` 或 `readMaxBytes` 和 `writeMaxBytes` 的设置。 |

[Web SDK API 与大小限制](https://github.com/apache/dubbo-js/tree/dubbo3-3.0.0/packages/dubbo-web)
