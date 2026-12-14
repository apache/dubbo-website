---
description: Control publication, subscriptions, deadlines, concurrency, routing, and retries at different RPC scopes
linkTitle: Service and Reference Configuration
title: RPC Service and Reference Configuration
type: docs
weight: 4
---

Set application-wide defaults in `createDubbo({ service, reference })`. Use `publish()` for a specific service export and `reference()` or `referenceJava()` for a specific consumer. Set `methods` to control an RPC and pass call options when a single invocation needs different behavior. Both Protobuf and managed Java-interface clients use the Reference call policies.

## Service export and execution

The following provider uses the generated descriptor from the [Quick Start](../quick-start/). It binds its listener at startup and delays service export by 500 ms after binding.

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

| Configure on Service | Effect |
| --- | --- |
| `group`, `version`, `protocol`, `registryIds` | Select the service identity, named listener, and publication registries. |
| `export`, `register`, `delayMs` | `export: false` removes the route and its metadata. `register: false` keeps the route for direct callers. A positive delay defers route activation and publication. Zero or `-1` activates during startup after binding. |
| `timeoutMs`, `maxTimeoutMs`, `executes` | `timeoutMs` supplies the provider deadline when the request omits one. `maxTimeoutMs` caps an incoming deadline. `executes` caps concurrent executions, returning `ResourceExhausted` on saturation. |
| `weight`, `warmupMs`, `tag`, `deprecated` | Advertise traffic weight, warmup, routing tag, and deprecation metadata. `warmupMs: 0` uses the full weight immediately. |
| `loadbalance`, `retries`, `parameters` | Advertise a default balancing strategy, retry count, or extension parameters. Consumer policies take precedence over advertised defaults. |

Use `methods.say` for the method-specific provider deadline, cap, execution limit, published weight, balancing, retries, or parameters. By default, service and method `executes` limits both apply when configured. Pass the handler's `context.signal` to asynchronous work or downstream RPCs to propagate cancellation and the deadline. Call `provider.close()` on shutdown to withdraw registrations and drain connections.

Set `executesScope: "method"` to use the service limit as a default for each method. With a service limit of 1 and a Say limit of 2, two Say calls and one call to another method can run together. Zero disables the limit for that method. The startup property is `executes-scope=method`.

Set `protocol.tri.register` and `protocol.tri.parameters` for services sharing a listener. For example, set `register: false` on `tri` above and opt individual services into discovery with `register: true` in `publish()`. Direct-only listeners stay out of the advertised endpoint list. Registration settings do not restrict direct traffic.

For these two options, JS settings take precedence over properties. Later JS layers override earlier ones per key, starting with application parameters, service defaults, the named provider, the selected protocol and finally the service. In each properties scope the lookup checks the service first, followed by `dubbo.protocols.<id>`, `dubbo.protocol` and provider defaults. Protocol parameters are public metadata. Keep credentials out of them.

### Service tokens

Add `token: true` to the `publish()` options above to generate a UUID per export, or supply a fixed token. With service discovery, `reference()` and `referenceJava()` read the selected provider's service token before each attempt. Failover uses the new provider's token.

A direct HTTP origin has no discovery metadata. For a fixed token, set `headers: { token: serviceToken }` on that reference. Explicit headers take precedence. Avoid sharing them across trust domains. The JS provider checks unary, streaming and HTTP JSON requests before invoking the handler. A missing or incorrect token returns `PermissionDenied` (HTTP 403 for JSON).

Service tokens are separate from registry credentials. Readers of the service metadata can see the token. Restrict read access, use TLS, and keep tokens out of URLs and logs. An existing `parameters.token` also enables validation. Set `token: false` to disable an inherited setting.

### Basic authentication and request filters

Load credentials independently in the provider and consumer processes. Configure the Java peer with `auth=true`, `authenticator=basic` and matching credentials. The following snippet shows both sides.

```ts
const username = process.env.DUBBO_RPC_USERNAME;
const password = process.env.DUBBO_RPC_PASSWORD;
if (!username || !password) throw new Error("Missing RPC credentials");
const auth = { username, password };
provider.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence }),
}, { auth, group: "dubbo", version: "1.0.0" });

const client = consumer.reference(ExampleService, {
  auth, group: "dubbo", version: "1.0.0",
  filters: [({ headers, method }) => {
    headers.set("x-client", "orders");
    return code => console.log(method, code);
  }],
});
```

`referenceJava()` also accepts `auth`. An explicit `Authorization` header takes precedence. The JS SDK keeps these credentials out of service metadata. Basic only encodes credentials, so use TLS in production. Invalid credentials return `Unauthenticated` on JS providers (HTTP JSON 401). If the service also requires a token, both checks must pass.

`filters` run in order from defaults to named template, service or reference, method, then call (consumer only). Consumer filters run once per logical call across retries. Provider filters run after authentication and before the handler. Edit request headers, use `signal` to cancel asynchronous checks, or throw a `DubboError` to deny a request. Optional completion functions run in reverse order with 0 on success or the status code on failure or cancellation. For streams they run when the stream ends. Avoid logging entire headers.

### Limit Triple traffic on a listener

```ts
const app = createDubbo({
  application: { name: "order-api" },
  protocol: {
    tri: {
      host: "127.0.0.1", port: 50051, accepts: 256,
      triple: {
        maxMessageSize: 1024 * 1024,
        maxDecompressedMessageSize: 512 * 1024,
        maxBodySize: 4 * 1024 * 1024,
        maxResponseBodySize: 8 * 1024 * 1024,
        maxHeaderSize: 16384, maxHeaderListSize: 16384,
        maxConcurrentStreams: 64,
      },
    },
  },
  connection: { maxConnections: 32, maxConnectionsPerAddress: 2 },
});
```

`accepts` limits incoming TCP connections per listener. Zero leaves the limit unset. Plaintext HTTP/1 JSON has a separate listener. TLS can share one port across HTTP versions. `triple.maxHeaderSize` limits HTTP/1 headers. HTTP/2 uses `maxHeaderListSize` including the 32-byte overhead per field. An oversized list can cause a stream reset before the handler can return 431.

`maxMessageSize` limits individual RPC messages in either direction. The default is 4 MiB unless changed in the router. An explicit smaller router limit wins. `maxDecompressedMessageSize` further restricts each decoded compressed request. `maxBodySize` and `maxResponseBodySize` cap the cumulative wire bytes per request and response, including each five-byte frame prefix and excluding final status and trailers. For HTTP/1 JSON the body has no prefix. A stream may deliver earlier messages before hitting the limit.

`maxConcurrentStreams`, `headerTableSize`, `initialWindowSize` and `maxFrameSize` set HTTP/2 parameters. `connectionInitialWindowSize` sets the connection receive window, starting at 65535. Use properties such as `dubbo.protocols.tri.triple.max-body-size` before startup. The outbound `connection` settings in this example are independent of the listener limits.

### Withdraw or restore one service

After `start()`, select the group and version used by `publish()`. Set `interfaceName` when you changed the discovery interface. The example exercises the operations in sequence.

```ts
const orders = provider.service(ExampleService, { group: "dubbo", version: "1.0.0" });
await orders.unregister();
await orders.register();
await orders.drain(5000);
await orders.unexport();
await orders.restore();
```

`unregister()` removes the route from discovery and keeps direct access. `register()` publishes that route. `drain(5000)` stops admitting calls, withdraws the service and waits up to five seconds for its active handlers. `unexport()` drains if necessary and removes the route. Other services on the listener keep accepting requests. `restore()` reattaches the route and republishes it, respecting `register: false`. Inspect `phase`, `activeCalls`, `registration` and `registeredRegistryIds` in `provider.status().services`. On a timeout or registry failure the SDK restores the previous local route and attempts to restore discovery. Check `onError` if a compensating write also fails.

For the same service identity on two listeners, specify `protocol` when selecting the handle. Use distinct registries or keep an extra listener private. The Java metadata key cannot represent two Triple ports for the same identity in one registry.

## Reference startup, routing, and calls

Create checked references before `start()`. The example uses the same registry and service identity as the provider above. The `say` handler is safe to repeat, so the consumer enables one configured retry.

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

| Scope | Settings and behavior |
| --- | --- |
| Subscription | Match the provider's `group` and `version`. Use `registryIds` to choose registries and `providedBy` to name provider applications directly. Set `url` for fixed addresses and `subscribe: false` to require direct URLs. |
| Startup | `check: true` requires a reachable eligible address during startup, bounded by `checkTimeoutMs`. `init: true` subscribes during startup. `lazy: true` defers dialing until first use. With `lazy: false` the SDK probes in the background and, when `init` is omitted, also subscribes at startup. A checked Reference takes precedence over both flags. |
| Admission | `actives` limits concurrent logical RPCs at Reference and method scope, including streams. The `maxPendingCalls` budget is shared by admission and explicit readiness waits. A full queue returns `ResourceExhausted`. |
| Routing | Set `tag`, `forceTag`, `excludedEndpoints`, `sticky`, `preferReady`, and `loadbalance` on a Reference, method, or invocation. Per-call `endpoint` pins an eligible address, and `hashKey` supplies an affinity key for consistent hashing. See the [balancing and connection guide](../service-discovery/). |
| Deadline and metadata | Set `timeoutMs`, `headers`, and `parameters` on a Reference, method, or invocation. The call can also supply an `AbortSignal` via `signal` and use `onHeader` or `onTrailer` to inspect response metadata. Extension parameters are available to routing and load balancing. Use `headers` to send request metadata to the provider. |
| Readiness | `waitForReady: true` waits before dispatch for an eligible address and available connection capacity, within the call deadline. `false` skips waiting for an empty directory. Omitting it allows the SDK to wait for the first discovery snapshot. |
| Failure handling | `cluster: "failover"` uses the retry policy. `"failfast"` returns the selected attempt's failure. `"available"` prefers the first ready eligible address and dispatches at most once. |

By default, explicit reference `actives` limits the entire reference. With `activesScope: "endpoint"`, references in this mode share counters by provider address, service identity and method within the application. The reference supplies the method default. Zero disables a method limit. Each reference retains its own waiting budget. Retries release the previous slot before switching addresses. Streams retain theirs until completion. The property is `actives-scope=endpoint`.

One RPC deadline covers discovery, connection setup, queueing and retries. Set `idempotent: true` and `retries` together for ordinary retries of dispatched unary calls before a response starts. `retryBackoffMs` delays these retries within the same deadline. Streaming RPCs stay with one provider once dispatched. The transport can retry once under `failover` if HTTP/2 proves a unary call was unprocessed, such as `REFUSED_STREAM`.

### Call multiple providers and inspect effective settings

Only idempotent unary methods can use these strategies. Both use distinct eligible origins in the selected registry pool, share one deadline, and bypass sticky selection, ordinary retries, caching and fallback. Cancellation cannot undo work already executed on a server.

- `forking` sends parallel requests and cancels the remaining attempts on the first success. `forks` defaults to 2. Set it to 0 to use all eligible origins. When choosing a subset, each load balancing decision excludes previously selected addresses.
- `broadcast` visits providers in directory order. All must succeed to return the last result. Any failure fails the call. `broadcastFailPercent` ranges from 0 to 100 and defaults to 100. Multiply the number of targets by this percentage and round down, with a minimum of one. Stop after that many failures. Cancellation, deadline expiry or a subscription change can end the call earlier.

```ts
const reads = consumer.reference(ExampleService, {
  group: "dubbo", version: "1.0.0",
  methods: { say: { idempotent: true, cluster: "forking", forks: 2 } },
});
await reads.say({ sentence: "hello" }, {
  timeoutMs: 1000,
  onPolicy({ timeoutMs, cluster, ordinaryRetriesEnabled }) {
    console.log(timeoutMs, cluster, ordinaryRetriesEnabled);
  },
});
```

The closest `onPolicy` listener wins across call, method, reference (including templates and defaults), and application. It runs once when the first selection fixes the budget. If selection ends without a target, `selected` is false. Early validation and filter failures can precede policy resolution. Inspect each setting’s `value`, `source` and optional `key` and `document`. This example gets the timeout from `call` and the cluster strategy from `method`. Check `ordinaryRetriesEnabled` to see whether ordinary retries can run. Reports omit request data, headers, arbitrary parameters and endpoint URLs.

## Observe calls and set unary policies

Set `rpcObservers` on the application, Service or Reference defaults, named templates, individual services or references, and methods. Observers start in that order and finish in reverse. To log only Say, put `rpcObservers: [accessLog(entry => console.log(entry))]` on `methods.say`. An empty array keeps inherited observers.

Register observers on the consumer and the provider separately. `accessLog` writes one completion record per logical call, dispatched attempt and provider execution. The fields are service, method, scope, optional attempt number, elapsed milliseconds and status code. A call canceled in the admission queue has no attempt. A stream finishes at completion or cancellation. `createRpcTelemetry()` uses the application's existing OpenTelemetry providers and propagator. For spans and metrics, install a matching version of `@apachedubbo/dubbo-observable` and initialize OpenTelemetry first. For access logs alone, omit its import and the call to `createRpcTelemetry()`. With the provider running, the second successful read within 500 ms uses the cached reply. Look for two `call` records and one `attempt`.

```ts
import { accessLog, createDubbo } from "@apachedubbo/dubbo-node";
import { createRpcTelemetry } from "@apachedubbo/dubbo-observable";
import { ExampleService } from "./gen/example_dubbo.js";

const consumer = createDubbo({
  application: { name: "shop-reader" },
  rpcObservers: [accessLog(entry => console.log(entry)), createRpcTelemetry()],
});
const client = consumer.reference(ExampleService, {
  url: "http://127.0.0.1:50051",
  group: "dubbo", version: "1.0.0",
  methods: {
    say: {
      idempotent: true,
      validate([request]) {
        if (!(request as { sentence?: string }).sentence) throw new Error("Missing sentence");
      },
      cache: { ttlMs: 500, maxEntries: 32, partition: () => "public-demo" },
      fallback: () => ({ sentence: "Temporarily unavailable" }),
    },
  },
});

try {
  await consumer.start();
  for (let i = 0; i < 2; i++) {
    console.log((await client.say({ sentence: "Ada" })).sentence);
  }
} finally {
  await consumer.close();
}
```

This public demo uses one cache partition. For private data, use a trusted tenant and authorization scope or return `undefined` to bypass the cache. Successful idempotent Protobuf unary replies are cached per reference and method. The key also separates request bytes, headers, service identity, route, address and metadata revision. Cache hits reconstruct only the message, with empty headers and trailers. Keep the TTL shorter than the acceptable data staleness. Each method defaults to 64 entries and 4 MiB of serialized response data.

`validate` runs synchronously on unary arguments before dispatch or, on a Service, after authorization. The synchronous `fallback` receives the original error and arguments only for an idempotent unary call that ends in `Unavailable`. Fallback results are not cached. `onEvent` distinguishes `cacheHit`, `fallback` with the original code, and the first dispatch of a deprecated method per reference. Mark a service or method with `deprecated: true` in the provider metadata.

## Reuse policies and choose a startup order

Declare named Provider and Consumer templates in `createDubbo()` to share limits and check policies across services.

```ts
const app = createDubbo({
  application: { name: "shop", manualRegister: true },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  provider: { api: { executesScope: "method", executes: 8 } },
  consumer: { reads: { check: true, timeoutMs: 1500 } },
});
app.publish(ExampleService, {
  say: ({ sentence }) => ({ sentence }),
}, { provider: "api", delayMs: -1 });
await app.start();
// Finish warming up before making this service discoverable.
await app.register();
```

Declare the same `consumer` template in the consuming application and use `app.reference(ExampleService, { consumer: "reads" })`. At a given scope, specific settings override the selected template, which overrides application defaults. Method settings follow the same order. Within a layer the JS method name wins over the Protobuf wire name. Explicit zero and false values are preserved. Declare template names locally. The configuration center can supply defaults under `dubbo.providers.api.*` and `dubbo.consumers.reads.*`.

Manual registration only defers discovery for services with `delayMs: -1`. Direct calls work after binding. Services with `register: false` stay private. Inspect `app.status().services` for listener, export and per-registry state. The application reports `ready` when it is running and its checked references are available. Also check `exportsReady` when traffic must wait for all exports and configured registrations.

To adopt the Java defaults together, use `compatibility: { javaDefaults: true }`. It enables all three switches below and sets the fallback scopes to `executesScope: "method"` and `activesScope: "endpoint"`. Explicit scopes and individual switches set to false take precedence.

Without the preset, all three switches default to false.

| Option | Behavior when enabled |
| --- | --- |
| `javaReferenceStartup` | Subscribe and check at startup by default. Setting `init: false` skips the check. Services export first so two applications can discover each other. A failed check withdraws registrations. Use `module.exportBeforeCheck: false` if services cannot handle traffic early. The check timeout uses `checkTimeoutMs`, `module.checkReferenceTimeoutMs`, then `dubbo.module.check-reference-timeout`, falling back to 30 seconds. |
| `javaUnaryTimeout` | The fallback unary timeout changes from 5000 to 3000 ms. |
| `javaFailoverRetries` | The fallback ordinary retry count changes from zero to two for idempotent unary calls eligible for failover. |

The last two switches only change fallback values. Consumer settings and valid defaults advertised by the first selected provider still take precedence. Streaming policies stay unchanged.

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
const shop = createDubbo({
  application: { name: "shop" },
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

Set `configCenter: { registry: "main", providerConfigurators: true }` on the provider. It loads `example-provider.configurators` first, then the service rules. Publish this document in the `dubbo` group under `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators`.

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

A successful write does not guarantee that all Nacos members already show the same revision. After an update, the SDK checks the Naming list once at the next renewal. It resends the current registration only if the same healthy, enabled instance still matches its prior publication. A failed or unauthorized read does not trigger a repair.

### Refresh a live subscription

Set `refreshSubscription: true` on `reference()` or `subscribe()` to follow
`group`, `version`, `provided-by`, `registry-ids` and `registry-strategy`
from the configuration center. Leave those fields unset in code if you
want to change them dynamically. Direct URL changes and transitions between
direct and discovered modes still require a new reference.

```ts
const client = app.reference(ExampleService, { refreshSubscription: true });
```

Publish related fields in one properties document. A successful switch uses
only the new directory and emits a `subscription` event with outcome
`replaced`. Calls waiting for dispatch may receive `Code.Aborted`. Dispatched
calls and accepted streams can finish. If setup fails, an unchanged service
identity and provider list allow the previous directory to stay active
(`retained`). Otherwise the client stops using the old addresses until
configuration is corrected (`blocked`).

[Node.js SDK options and configuration-center reference](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-node/README.md#application-configuration)

### Custom authentication with Java

Register a named implementation in `createDubbo({ authenticators })` and select it with `auth: { authenticator: "orders" }` on `publish()`, `reference()` or `referenceJava()`. The consumer invokes `sign(ctx)` after each physical target selection. It can use `ctx.origin` and `ctx.group` to choose a credential and write it into that attempt's headers. The provider invokes `authenticate(ctx)` before business filters and handlers. Both hooks may be asynchronous. Honor `ctx.signal` when fetching credentials. Return no value on success and throw to reject. An explicit `Code.PermissionDenied` is preserved. Other hook errors become `Code.Unauthenticated` without sending the original error text to the peer.

On Java, enable `auth=true` and select your Dubbo `Authenticator` SPI with the `authenticator` setting. The two implementations must agree on headers, signing and verification. Extension names are local to each application. The headers work with Protobuf IDL, Java-interface Triple Hessian wrappers and HTTP JSON. Use TLS with credentials and keep them out of diagnostics. Configure registry access separately.

### Merge results by service group

Use `mergeable` on an idempotent unary method. Subscribe to `group: "*"` or a comma-separated list. The balancer selects one replica in each eligible group/version. Groups sharing a port still receive distinct calls. With no `merger`, only the first eligible group is called. A synchronous merger receives multiple successful results in group order. For Protobuf, return the response message or its fields. A single successful result passes through.

```ts
import { SayResponse } from "./gen/example_pb.js";

const all = consumer.reference(ExampleService, {
  group: "east,west", version: "1.0.0", cluster: "mergeable", idempotent: true,
  merger: values => ({ sentence: values.map(v => (v as SayResponse).sentence).join(", ") }),
  onSelection({ callId, selection, phase, group, origin, reason }) {
    console.log(callId, selection, phase, group, origin, reason);
  },
});
const result = await all.say({ sentence: "hello" });
```

Collections support `"list"` for concatenation, `"set"` for deduplication and `"map"` for combining entries with later groups winning. `merger: true` or `"default"` chooses by result shape. Use `false` to disable an inherited merger. The default `mergeErrors: "fail"` cancels outstanding calls on the first failure. Use `"skip"` if partial results are useful. Authentication, permission, cancellation, deadline, precondition and abort errors still propagate. An error is also returned if every group fails.

### Deferred retries and endpoint selection

Use `cluster: "failback"` on an idempotent unary method. A successful foreground call returns its normal response. A foreground `Unavailable` can enqueue the invocation if retries remain. Protobuf defaults to an empty response message. Java-interface calls require a synchronous `failbackResult()` that returns the expected business type. The acknowledgement means that this process accepted the work. Follow the `onEvent` job ID through `queued → retry → succeeded / exhausted / canceled`. A full queue returns `ResourceExhausted`.

Each reference defaults to 100 queued or running jobs (`failbackTasks`), a 5000 ms retry delay (`failbackDelayMs`) and up to three background attempts (`retries`). Replays use a request snapshot and select and sign again. Caller cancellation, releasing the reference, changing subscription identity or closing the app cancels pending work. Jobs are lost on process exit. Use a durable queue and a business idempotency key when delivery must survive a restart.

`onPolicy` explains where a call's settings came from. `onSelection` records each choice. Use `callId` and `selection` to associate selection, dispatch, response and reselection, or to see why there were no eligible candidates. Background attempts carry the failback `job`. Origins contain only scheme, host and port. Headers and payloads are excluded. For a stream, response means headers arrived. Use an RPC observer for completion.

### Re-export a running service

```ts
const handle = provider.service(ExampleService, { group: "east", version: "1.0.0" });
await handle.reexport({ group: "west", path: "orders/v2", javaDiscoveryAlias: true, weight: 80 }, 5000);
```

The SDK validates collisions, withdraws the previous address, drains active handlers on this service, replaces the route and republishes metadata. Other services on the listener keep serving. A drain timeout or failed registry update rejects the operation and attempts to restore the old configuration. Consumers can still be refreshing after a registry acknowledges the update. Previously withdrawn or unexported services retain their visibility.

You can change the group, version, path, authentication, token, filters, method options and weight. Listener ports, registry membership and the implementation stay fixed. To follow changes in the effective group, version or path from Dubbo properties, publish with `refreshExport: true` and leave the corresponding fields unset in code. Typed values take precedence. Invalid updates retain the last working route. Provider configurators keep their own allowlist.
