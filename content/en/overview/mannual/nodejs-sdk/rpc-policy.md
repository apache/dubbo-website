---
description: Control publication, subscriptions, deadlines, concurrency, routing, and retries at different RPC scopes
linkTitle: Service and Reference Configuration
title: RPC Service and Reference Configuration
type: docs
weight: 4
---

Local options progress from application defaults through named templates, the service or reference, the method and finally one call. Use the local descriptor key, such as `say`. Java properties, metadata and wire paths can still use `Say`. Use the [quick start](../quick-start/) project for the examples.

## Publication, warm-up and withdrawal

```ts
import { createDubbo, type ServiceOptions } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-provider",
  templates: { server: { publicApi: { weight: 100, warmupMs: 30000 } } },
  listeners: {
    api: {
      host: "127.0.0.1", port: 50051, http1: { port: 8080 },
      maxConnections: 256,
      limits: { maxMessageSize: 4194304, maxConcurrentStreams: 100 },
    },
  },
});
const options = {
  listener: "api", template: "publicApi", group: "dubbo", version: "1.0.0",
  registration: "auto", delayMs: 0, concurrency: { scope: "method" },
  parameters: { team: "examples" },
  methods: {
    say: { timeoutMs: 1500, concurrency: { limit: 16 }, advertise: { retries: 0 } },
  },
} satisfies ServiceOptions<typeof ExampleService>;
const service = app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence: "You said: " + sentence }),
}, options);
await app.start();
console.log(service.status()?.phase);
process.once("SIGTERM", () => { void app.close() });
```

For a single listener, omit `listeners` and call `await app.listen({ port: 50051 })` once after publication. `publish` returns a stable handle. Implement every method or opt into `partial: true` to publish a subset. `enabled: false` disables export. `delayMs` delays export and `warmupMs` affects selection weight.

With [discovery](../service-discovery/), `auto` registers at startup, `manual` waits for `await service.register()` after warm-up, and `private` serves direct traffic. Use `unregister()` to remove registration, `drain({ timeoutMs: 5000 })` to wait for in-flight work, `unexport()` to stop routing and `restore()` to resume. `await service.reexport({ version: "2.0.0", weight: 40 }, { timeoutMs: 5000 })` switches identity or policy on the same listener and rolls back on failure. Look up an existing export with `app.getService({ name: ExampleService.typeName, group: "dubbo", version: "2.0.0" })`.

## References, methods and individual calls

```ts
import { createDubbo, type ReferenceOptions } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-consumer",
  defaults: { client: { timeoutMs: 1700 } },
  templates: { client: { reads: { loadBalance: "roundRobin" } } },
  diagnostics: {
    onPolicy: report => console.log(report.timeoutMs),
    onSelection: event => console.log(event.callId, event.phase, event.origin),
  },
});
const options = {
  template: "reads", group: "dubbo", version: "1.0.0",
  target: { url: "http://127.0.0.1:50051" },
  startup: { mode: "check", timeoutMs: 5000 },
  concurrency: { scope: "endpoint", limit: 8, maxPending: 16 },
  methods: {
    say: {
      timeoutMs: 350, idempotent: true,
      cluster: { strategy: "failover", retries: 1, backoffMs: 25 },
      loadBalance: { strategy: "consistentHash", key: req => req.sentence, missingKey: "reject" },
      validate(req) { if (!req.sentence) throw Error("empty sentence") },
    },
  },
} satisfies ReferenceOptions<typeof ExampleService>;
const client = app.reference(ExampleService, options);
try {
  await app.start();
  const controller = new AbortController();
  console.log(await client.say({ sentence: "Ada" }));
  console.log(await client.say({ sentence: "Grace" }, {
    timeoutMs: 200, signal: controller.signal,
    headers: { "x-demo": "one" }, policy: { waitForReady: true, idempotent: false },
  }));
} finally {
  await app.close();
}
```

The first call has 350 ms and the second 200 ms, subject to any shorter upstream deadline. Inspect `diagnostics.onPolicy` to see the source. Waiting, queueing and retries consume the same budget. One call can disable replay but cannot grant idempotency to a write. `satisfies` flags typos such as `methods.sya` at declaration. JavaScript gets a `DubboConfigError` with a field `path` at binding.

### Startup and failure policies

Choose `lazy` to subscribe on first use, `subscribe` to watch at startup, `warm` to preconnect in the background or `check` to wait for readiness during startup. Startup `timeoutMs` is independent of each call. `app.createReference` gives a separately closable handle. The application owns the pool.

| `cluster.strategy` | Behavior and limits |
| --- | --- |
| `failfast` / `available` | Fail on the first error or select an available provider. Streams support single-target strategies |
| `failover` | Retry another target using `retries` and `backoffMs` |
| `forking` | Limit competing requests with `parallelism` and return the first success |
| `broadcast` | Call multiple targets with a `failPercent` threshold |
| `mergeable` | Call each group and combine with `merge`. `onError: "skip"` cannot override missing media capabilities |
| `failback` | Return `acknowledge` and schedule retries with `delayMs` and `retries`. The in-memory queue is canceled on shutdown |

Only use multi-target calls or background retries when repeated execution is safe. Run `pnpm --filter dubbo-node-example policies` for [signing, grouped results, re-export and failback](https://github.com/apache/dubbo-js/blob/dubbo3/example/dubbo-node-example/policies.ts). Correlate selections in `diagnostics.onSelection` by `callId`. A `dispatch` event indicates an actual attempt.

## Authentication, middleware and observability

```ts
import { defineMiddleware } from "@apachedubbo/dubbo-node";

const timing = defineMiddleware(async (ctx, next) => {
  const start = performance.now();
  ctx.onFinish(code => console.log(ctx.method, code, performance.now() - start));
  await next();
});
```

Attach `middleware: [timing]` to the application, service, reference, method or call. Each logical call enters in scope order and unwinds in reverse. Call `next()` exactly once to continue, or throw a `DubboError` to reject. Streams finish on completion or cancellation. Direct transport `interceptors` operate on actual requests. Use `observers` with `accessLog` or `createRpcMetrics` from `@apachedubbo/dubbo-observable`.

Configure Basic authentication with `auth: { username, password }` on both sides over TLS. Select `auth: { authenticator: "demo" }` to use a local `authenticators.demo.sign` or `authenticate` hook. Authentication precedes service middleware. Restrict metadata access when `token: true` publishes a generated service token. Direct calls need a shared fixed token.

Unary IDL methods can use `cache: { ttlMs: 500, partition: req => req.sentence }` and `fallback: (error, req) => ({ sentence: req.sentence })` under `methods.say`. Only cache shareable results. For user-specific responses partition by trusted tenant or return `undefined` to bypass caching. Use synchronous callbacks.

## Set defaults in the configuration center

Use `configCenter: { registry: "main" }` to read global `dubbo.properties` from the `dubbo` group and application properties from the group named after the application. Use the fully qualified interface name and the JS method name or the Protobuf wire name for specific settings.

```properties
dubbo.provider.delay=500
dubbo.consumer.loadbalance=roundrobin
dubbo.service.apache.dubbo.demo.example.v1.ExampleService.Say.executes=8
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.Say.timeout=900
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.Say.retry=false
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.parameters.zone=local
```

For RPC policies such as timeout, retries, and load balancing, the consumer checks per-call options, explicit JS method settings, explicit JS Reference settings, then configuration-center values. Application properties take precedence over global properties. Headers and extension parameters merge by key, with per-call values applied last. Provider properties are read on startup. Reference identity and subscription settings are read when the subscription is created. By default, recreate the reference to apply changes to its service group, version, or provider applications. The SDK reads supported per-RPC policies on each call.

### Local properties and diagnostics

Use `externalConfig` for global defaults and `appExternalConfig` for application defaults. A registry is optional for local maps alone.

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
const shop = createDubbo({
  name: "shop",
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

The SDK snapshots the maps at startup. Application settings win over global settings. Within a scope, remote keys replace matching local keys until removed. `propertySource()` searches the supplied prefixes in order in each scope. It returns the matching scalar key and source or `undefined`. It omits values, JS options, dynamic overrides and per-call policies.

### Update a running provider

Set `configCenter: { registry: "main", rules: { providerConfigurators: true } }` on the provider. It loads `example-provider.configurators` first, then the service rules. Publish this document in the `dubbo` group under `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators`.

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

The provider reads rules before registration and republishes metadata when service or method `weight`, `timeout` or `retries` change. New requests without a deadline use the updated timeout. Method settings take precedence over service defaults. Open streams continue. An invalid initial document fails startup unless `configCenter.check` is false. Later invalid updates retain the last valid rules. Deletion restores the underlying settings. Rules cannot change tokens or identity or re-register a withdrawn service. Consumer overrides use the separate `configCenter.configurators` option.

For Nacos 3.2 HTTP v3, separate runtime reader and metadata writer credentials. A transient configuration read failure preserves the last valid rules. Inspect `app.status().services` for the applied `providerOverrides` and the `pendingRegistryIds` awaiting the latest revision. A failed publication makes `exportsReady` false even when the old version is still discoverable. Publication resumes with the latest rules after recovery.

An acknowledged Nacos update can leave a previous revision visible. The SDK checks up to three times and repairs only an exact match for its previous healthy registration. It leaves another publisher’s data, disabled instances and inconclusive reads alone.

### Refresh a live subscription

Set `target: { refresh: true }` on `reference()` or `subscribe()` to follow
`group`, `version`, `provided-by`, `registry-ids` and `registry-strategy`
from the configuration center. Leave those fields unset in code if you
want to change them dynamically. Direct URL changes and transitions between
direct and discovered modes still require a new reference.

```ts
const client = app.reference(ExampleService, { target: { refresh: true } });
```

Publish related fields in one properties document. A successful switch uses
only the new directory and emits a `subscription` event with outcome
`replaced`. Calls waiting for dispatch may receive `Code.Aborted`. Dispatched
calls and accepted streams can finish. If setup fails, an unchanged service
identity and provider list allow the previous directory to stay active
(`retained`). Otherwise the client stops using the old addresses until
configuration is corrected (`blocked`).

[Node.js SDK options and configuration-center reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#application-configuration)
