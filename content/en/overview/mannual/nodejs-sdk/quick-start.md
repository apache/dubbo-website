---
aliases:
    - /en/overview/quickstart/nodejs/
description: Publish and call Dubbo Triple services with Node.js
linkTitle: Quick Start
title: Quick Start
type: docs
weight: 1
---

This guide publishes one Protobuf service and calls it with Node.js over HTTP/2 Triple and HTTP/1.1 ProtoJSON. Build the example from the `dubbo3` branch so the provider and consumer use the SDK in the same workspace. [Node.js example source](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

## Prerequisites {#precondition}

Install Node.js 22 and pnpm 8.15.9. Run these commands from the root of the `dubbo-js` repository.

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm --filter dubbo-node-example build
```

## Define and generate the service {#defineService}

The file `example/dubbo-node-example/proto/example.proto` defines the unary `Say` method on `ExampleService`.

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

### Regenerate the TypeScript code {#generateCode}

The repository includes the generated files. After editing the Proto file, install `protoc`, build the workspace plugin, and regenerate the TypeScript messages and service descriptor.

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter dubbo-node-example generate
pnpm --filter dubbo-node-example build
```

## Publish the service {#implementService}

The example's `server.ts` uses `createDubbo()` to manage the lifecycle. Call `publish()` before startup to set the group, version, and method-level execution limits.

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

### Start the provider {#startServer}

```sh
pnpm --filter dubbo-node-example server
```

Port `50051` serves cleartext HTTP/2 Triple and port `8080` serves HTTP/1.1. The example calls `close()` on shutdown to close connections and withdraw registrations.

## Call the service {#accessService}

Use `reference()` to create a typed client. Set `startup.timeoutMs` for the startup check and `timeoutMs` on the RPC for its own deadline.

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

Run the complete Triple client example.

```sh
pnpm --filter dubbo-node-example client
```

### HTTP/1.1 JSON {#http-json}

Send a ProtoJSON request to the same service.

```sh
curl --fail --http1.1 \
  -H 'content-type: application/json' \
  -H 'tri-service-group: dubbo' \
  -H 'tri-service-version: 1.0.0' \
  --data '{"sentence":"Hello World"}' \
  http://127.0.0.1:8080/apache.dubbo.demo.example.v1.ExampleService/Say
```

Both calls return `You said: Hello World`. The URL uses the fully qualified Protobuf service name and the wire method `Say`. The generated TypeScript proxy exposes the method as `say`.

## Browser calls and metrics

With the Node.js provider running, start the Web example and open the URL printed by Vite. The browser calls the provider through the same-origin `/rpc` proxy. The example sets a call deadline and message size limits and passes an abort signal when the user cancels. [Web example source](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-web-example)

```sh
pnpm --filter dubbo-web-example dev --host 127.0.0.1
```

Set `VITE_DUBBO_PROTOCOL=grpc-web` when starting Vite to call the same service with gRPC-Web.

The observability example configures a Prometheus reader on each side and serves provider and consumer metrics at `9464/metrics` and `9465/metrics`, respectively. [Observability example](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-observable-example)

Next, [discover addresses and configure load balancing](../service-discovery/), [connect to Dubbo Java 3.3](../java-interop/), or [configure Service and Reference policies](../rpc-policy/).

## Try other encodings

Restart the sample provider with `DUBBO_TRIPLE_MEDIA=1`. Follow the [message format guide](../content-type/) to send framed JSON and bare Protobuf requests.


### Direct calls without discovery

Run `pnpm direct` in the example directory. Multiple clients can share a transport. Its creator closes it after the last call.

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
