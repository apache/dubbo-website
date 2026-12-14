---
description: Run the Dubbo Web SDK example and call a Protobuf service from a browser
linkTitle: Quick Start
title: Call Dubbo Services from a Browser
type: docs
weight: 1
---

The Web SDK creates a typed TypeScript client from a Protobuf service descriptor. This example sends `ExampleService.Say` from a browser to a Node.js provider. You can switch between Triple HTTP JSON and gRPC-Web on the page. [Web example source](https://github.com/apache/dubbo-js/tree/dubbo3-3.0.0/example/dubbo-web-example)

## Run the example

Use Node.js 22 and pnpm 8.15.9. From the root of the `dubbo3-3.0.0` tag of `dubbo-js`, install and build the workspace. The example includes generated TypeScript files.

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm --filter dubbo-node-example build
pnpm --filter dubbo-web-example build
```

Start the provider and frontend in separate terminals.

```sh
pnpm --filter dubbo-node-example server
```

```sh
pnpm --filter dubbo-web-example dev --host 127.0.0.1
```

Open the URL printed by Vite, enter `Ada`, and select **Send**. The page shows `You said: Ada`. Change **Protocol** to **gRPC-Web** and send again to call the same method. To make gRPC-Web the initial selection, start Vite with `VITE_DUBBO_PROTOCOL=grpc-web`.

The browser sends requests to its own origin under `/rpc`. Vite removes the prefix and forwards them to the provider's HTTP listener at `http://127.0.0.1:8080`. Set `DUBBO_HTTP_ORIGIN` when starting Vite if the provider uses a different HTTP address. Port `50051` in the provider example is for native HTTP/2 Triple clients. [Node.js provider documentation](../../nodejs-sdk/quick-start/)

### Try cancellation and deadlines

Each call has a 1.5-second deadline and each serialized request or response message is limited to 64 KiB. To observe a slow call, restart the provider with a simulated delay.

```sh
DUBBO_REPLY_DELAY_MS=3000 pnpm --filter dubbo-node-example server
```

Send a message and click **Cancel** while it is pending. The client aborts the call through an `AbortSignal`. Send again and let the deadline expire to see the timeout. The provider passes its handler signal to the simulated work so it can stop when the request ends.

## Create a typed client

The [example Proto](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/example/dubbo-web-example/src/util/proto/example.proto) defines the service name and shapes. Keep the provider's copy of the Proto in sync. After editing it, regenerate both sets of bindings from the repository root. This step requires `protoc`.

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter dubbo-web-example generate
pnpm --filter dubbo-node-example generate
```

Use the generated service descriptor to call the backend. The following code runs in the browser from the example's `src` directory.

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

Call `controller.abort()` from the UI cancellation action and catch errors with `DubboError.from(error)` to inspect their status code. Use [Browser Transport and Deployment](../deployment/) for gRPC-Web request headers, streaming, reverse proxies, and CORS.

You can also [switch between JSON and Protobuf](../deployment/#content-type) for one unary call and inspect both requests in the Network panel.
