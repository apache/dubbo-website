---
description: Select a codec per call, restrict services and discover compatible instances during upgrades
linkTitle: Triple message formats
title: Choose a Triple message format in Node.js
type: docs
weight: 5
---

Use the [Node.js SDK from dubbo3](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node) and build the [quick start](../quick-start/). The example server reads two environment variables to advertise four formats and a reachable HTTP/1.1 port.

```sh
DUBBO_TRIPLE_MEDIA=1 DUBBO_ADVERTISED_JSON_PORT=8080 pnpm --filter dubbo-node-example server
```

In a second terminal send framed ProtoJSON, then bare Protobuf. Both calls should print `You said: Ada`. The sample client also accepts `application/grpc+proto` and `application/json` in `DUBBO_CONTENT_TYPE`.

```sh
DUBBO_CONTENT_TYPE=application/grpc+json DUBBO_SHOW_POLICY=1 pnpm --filter dubbo-node-example client Ada
DUBBO_CONTENT_TYPE=application/proto pnpm --filter dubbo-node-example client Ada
```

## Override one call

Use the following code in the sample's `client.ts`. The first call overrides the reference default. The second uses binary gRPC again. Both can share one HTTP/2 session.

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

Precedence runs from call to `methods.say`, reference, consumer and protocol. Inspect the result with `diagnostics.onPolicy`. For plaintext HTTP/1.1 use `target: { url: "http://127.0.0.1:8080" }, transport: { httpVersion: "1.1" }, contentType: "application/json"` and remove the framed override. HTTP/1.1 supports plain unary JSON, Protobuf and custom formats. Use HTTP/2 for native gRPC and streaming. With standalone transports, pick `createTripleTransport` for gRPC framing and `createHttpTransport` for plain HTTP.

## Restrict the provider

Replace the quick start provider's `publish` call. This example deliberately restricts `say` to two framed formats. Direct `application/proto` calls now fail. Remove the method restriction to accept all four.

```ts
app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: "You said: " + sentence }),
}, {
  group: "dubbo", version: "1.0.0",
  accept: ["application/grpc+proto", "application/grpc+json", "application/json", "application/proto"],
  methods: { say: { accept: ["application/grpc+proto", "application/grpc+json"] } },
});
```

The SDK intersects `accept` on `listeners.tri`, provider, service and method. An empty intersection prevents publication or reexport. Keep a framed format for streaming. Explicitly include required gRPC-Web or Connect streaming media on shared browser routes. Omitting all lists preserves the original handlers and publishes no new media parameters.

## Roll out with discovery

1. Enable old and new formats together. In [application discovery](../service-discovery/), inspect `tri.content-types`, its `.h1` and `.h2` subsets and method keys such as `Say.tri.content-types`. Advertise a reachable plaintext port with `http1: { port: 8080, advertisedPort: 8080 }` under `listeners.tri`. Separate ephemeral ports are never advertised implicitly.
2. Check routed candidates before switching consumers. Each attempt matches format and HTTP version before balancing or sticky selection. Pinned endpoints must also match. No match yields `incompatible-content-type` in `diagnostics.onSelection` and `Code.FailedPrecondition`. Direct URLs bypass discovery checks. An unexpected success format fails without a resend in another format.
3. `failback` retains the format, reselects the endpoint and signs again. With `mergeable` and a `merger`, each participating group and version needs a compatible replica, even with `onError: "skip"`. See [call policies](../rpc-policy/).
4. For older Java instances without declarations, retain binary IDL, `defineJavaInterface()` or legacy `contentType: "application/json"`. Both `app.reference` and `createJavaTransport` can explicitly request `application/triple+wrapper` or `application/triple+hessian2`. Each requires its own exact name and `tri.serializations=hessian2`. Unambiguous unary methods can also use `application/grpc+json` or `application/json`. Keep [Wrapper with parameter types](../java-interop/) for overloads. Node.js providers publish Protobuf IDL services.

## Install a custom HTTP codec

This example encodes one Protobuf message per unary POST.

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

Pass `codecs: [codec]` to `createDubbo` on both peers. Include `codec.contentType` in each applicable provider allow list and set `contentType: codec.contentType` on the client. For a direct `createHttpTransport`, pass `codecs` and `contentType` to the transport and omit `useBinaryFormat`. Use a suffix matching `[a-z][a-z0-9-]{0,47}` and a new name for incompatible revisions. See [Java](../../java-sdk/tasks/protocols/triple/content-type/), [Python](../../python-sdk/custom-serialization/) and [browser integration](../../web-sdk/deployment/).
