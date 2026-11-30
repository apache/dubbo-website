---
description: Select a browser RPC transport and deploy behind a reverse proxy or CORS-enabled endpoint
linkTitle: Transport and Deployment
title: Browser Transport and Deployment
type: docs
weight: 2
---

## Select a transport

| Browser client | Endpoint | Supported calls |
| --- | --- | --- |
| `createDubboTransport()` | A Triple endpoint that supports browser HTTP requests. JSON is the default. Set `useBinaryFormat: true` when the endpoint accepts Protobuf. | Unary and server streaming. |
| `createGrpcWebTransport()` | A gRPC-Web listener or gateway. The default is binary Protobuf. | Unary and server streaming. |

Both transports use Fetch. A plain HTTP JSON endpoint can handle the Triple unary example. Server streaming requires a compatible framed response. For a generated streaming method, consume the result with `for await (const message of client.watch(request, options))`, substituting your own method name. The browser transports return `Unimplemented` for client-streaming and bidirectional RPCs. The gRPC-Web client uses binary frames and does not implement `grpc-web-text`.

Native HTTP/2 gRPC or Triple and Java-interface Hessian2 require a suitable backend endpoint or gateway. The browser targets a reachable URL. A Node.js gateway can use the [Node.js SDK](../../nodejs-sdk/) to discover providers or call Java interfaces. The Web SDK uses generated Protobuf descriptors for typed clients. If you call a documented ProtoJSON HTTP endpoint directly with Fetch, use its published URL and JSON contract.

The [quick start](../quick-start/) uses the Node.js provider for both browser transports. Pass `serviceGroup` and `serviceVersion` to `createPromiseClient()` for either transport. These options supply the Dubbo routing headers and take precedence over the corresponding per-call headers.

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

For Dubbo Java HTTP/1.1 IDL endpoints, the interoperability suite verifies the synchronous unary mapping on 3.3.7 when the duplicate observer mapping is disabled. Its 3.3.0 fixture returns HTTP 404 for that path. Check which protocol and method mapping your endpoint actually serves. [Dubbo Java HTTP/1.1 compatibility notes](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-web/README.md#http11-interoperability-with-dubbo-java)

## Deploy with a same-origin proxy

Serve the Vite build output and forward `/rpc/` to the Dubbo HTTP listener. This Nginx example removes the prefix, preserves the protocol headers, and disables buffering for server-streaming responses.

```nginx
location /rpc/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_http_version 1.1;
    proxy_buffering off;
}
```

Use an HTTPS public origin in production. Point the browser to the same origin so the request can reach the endpoint with the usual cookie policy. `DUBBO_HTTP_ORIGIN` configures the Vite development and preview proxy. Configure the proxy on the production serving layer separately.

## Call across origins

Set the transport's `baseUrl` to the public RPC origin or gateway URL. Handle `OPTIONS` preflights on that endpoint and allow the specific frontend origin. Use `cors.allowedMethods`, `cors.allowedHeaders`, and `cors.exposedHeaders` from `@apachedubbo/dubbo` when configuring middleware. Add headers your application sends, such as `authorization`, and expose any response metadata your client needs. Triple unary trailers appear under the `Trailer-` prefix.

Fetch defaults to `credentials: "same-origin"`. To send cookies across origins, set `credentials: "include"`, allow credentials on the server, and return the explicit frontend origin in `Access-Control-Allow-Origin`. Cookie attributes and browser policies still apply.

## Diagnose failures

| Symptom | Check |
| --- | --- |
| Fetch or preflight fails | Check the browser's Network tab, the public URL, HTTPS, and CORS. Inspect `OPTIONS` and the RPC response separately. |
| HTTP 404 or wrong service | Check proxy prefix rewriting, the fully qualified service and wire method names, and the Dubbo group and version. |
| Invalid content type or framing | Match the transport to the endpoint. gRPC-Web rejects framed responses with a missing or incompatible media type. |
| Streaming arrives in a burst | Check buffering in both the gateway and the reverse proxy. |
| `DeadlineExceeded`, `Canceled`, or `ResourceExhausted` | Check `timeoutMs`, the `AbortSignal`, or the configured `readMaxBytes` and `writeMaxBytes`. |

[Web SDK API and limits](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-web)
