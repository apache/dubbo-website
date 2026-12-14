---
description: Discover service addresses with Nacos or ZooKeeper and configure client-side load balancing and connection recovery
linkTitle: Discovery and Load Balancing
title: Service Discovery, Load Balancing, and Connections
type: docs
weight: 2
---

The Node.js SDK uses Dubbo application-level discovery. The provider registers an application instance and publishes service metadata. The consumer resolves the service interface to one or more provider applications, subscribes to their instances, and reads each instance's metadata revision. It builds a directory of Triple addresses matching the interface, group, and version. Routing rules, connection health, and the load balancer then determine where each RPC goes.

## Use a registry

Build the examples in the [Quick Start](../quick-start/) and prepare a reachable registry. Give the provider and consumer the same registry address.

| Registry | Example `DUBBO_REGISTRY_URL` |
| --- | --- |
| ZooKeeper | `zookeeper://127.0.0.1:2181` |
| ZooKeeper ensemble | `zookeeper://zk-a:2181?backup=zk-b:2181,zk-c:2181` |
| Nacos 3.2 HTTP v3 | `nacos://127.0.0.1:8848?nacosApiVersion=v3` |
| Nacos 2.x HTTP v2 | `nacos://127.0.0.1:8848?nacosApiVersion=v2` |

For example, start two instances of the same provider application in separate terminals. Each instance needs its own Triple port and HTTP JSON port when they run on the same host.

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' pnpm --filter dubbo-node-example server
```

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' DUBBO_TRIPLE_PORT=50053 DUBBO_JSON_PORT=8081 \
  pnpm --filter dubbo-node-example server
```

Call the service from a third terminal. The example prints the addresses in the current snapshot before it invokes the service. Stop one provider and rerun the client after the registry processes the withdrawal to see the surviving address.

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' pnpm --filter dubbo-node-example client
```

Across hosts or containers, set `DUBBO_HOST` to the provider's bind address and `DUBBO_ADVERTISED_HOST` to a host the consumer can reach. Set `DUBBO_PROVIDER_APP=example-provider` in the consumer to select the application directly and skip interface-to-application mapping. The example uses `DUBBO_URL` for direct addresses. Separate multiple direct addresses with semicolons.

### Configure named registries

Pass a named registry map to `createDubbo({ registry })`. On a Nacos registry, match `namespace` and `group` with the providers. Use `cluster` for the registration cluster and `clusters` to select discovery clusters explicitly. On ZooKeeper, use the same registry root on both sides and set `sessionTimeoutMs` when you need to tune the session timeout. ZooKeeper uses watches where supported and reconciles by reads. Nacos uses shared polls. Set `pollIntervalMs` on either registry to tune its reconciliation interval.

Set `registryIds` on `publish()` or `reference()` to select named registries. Registry-wide `register` and `subscribe` switches control whether that registry participates in publication and discovery. The SDK merges matching addresses from multiple registries and prefers fresher data for duplicate addresses. On a failed registry read, the last successful snapshot can continue to serve traffic within `discovery.maxStaleMs`. Use `status().registries` to check instance and mapping freshness.

For Nacos authentication, set `DUBBO_REGISTRY_USERNAME` and `DUBBO_REGISTRY_PASSWORD` on the examples. A Node.js publisher that uses Nacos v3 as its metadata center also needs a Config writer for interface mappings and remote metadata. Set `DUBBO_NACOS_WRITER_USERNAME` and `DUBBO_NACOS_WRITER_PASSWORD` on the provider, or configure `nacosConfigWriter` directly. Consumers use the runtime identity. If your Nacos deployment restricts Config writes, you can share a separate metadata center with Java using `metadataReport.registry`. [Nacos HTTP API configuration](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-node/README.md#nacos-http-apis)

To use Nacos for instance discovery and ZooKeeper for metadata, pass both `registry` and `metadataReport` below to `createDubbo()`. This layout is useful for concurrent publication on Nacos deployments backed by embedded Derby. Configure Java with `dubbo.registry.use-as-metadata-center=false` and `dubbo.metadata-report.address=zookeeper://127.0.0.1:2181`.

```ts
const registry = {
  main: {
    address: "nacos://127.0.0.1:8848",
    nacosApiVersion: "v3" as const,
    useAsMetadataCenter: false,
    username: process.env.DUBBO_REGISTRY_USERNAME,
    password: process.env.DUBBO_REGISTRY_PASSWORD,
  },
  metadata: {
    address: "zookeeper://127.0.0.1:2181",
    register: false,
    subscribe: false,
  },
};
const metadataReport = { registry: "metadata" };
```

### Recover metadata and mappings

With remote metadata, the provider writes the revision document, adds the
application to each interface mapping, then registers the instance. Local
metadata skips the document write. Extend the `metadataReport` option above
to control retries and periodic repair.

```ts
const metadataReport = {
  registry: "metadata", check: true, retryTimes: 2,
  retryPeriodMs: 500, cycleReportMs: 60_000,
};
```

This allows two additional report attempts 500 ms apart. The provider
reconciles metadata and mappings once a minute without registering an
unchanged instance again. Periodic reporting is off by default. With
`check: false`, publication runs in the background. Inspect
`status().exportsReady` after startup. On a dedicated metadata registry with
both `register: false` and `subscribe: false`, this setting also controls the
initial connection check. Naming keeps its own check. Inspect
`status().registries.main.report` for the stage and attempt, and
`publish.state` for the overall result.

### Reuse metadata after a consumer restart

Discovery uses memory by default. To persist data, set `discovery.cache` with
an absolute private `directory`, a 32-byte `key` (Uint8Array) from a secret
store, and a positive `maxAgeMs`. AES-256-GCM files are scoped to the
consumer, registry, metadata center and credentials. Keep the key outside
the cache directory and rotate it when revoking access.

A cached mapping can start instance queries early. The live mapping still
has to confirm the provider. A current instance must advertise the same
revision before the consumer can reuse remote metadata. Local metadata
still comes from the provider. No instance addresses are restored from
disk. Corrupt or expired entries fall back to live reads.

### Choose a registry before balancing providers

The default `registryStrategy: "merge"` deduplicates addresses. To distribute traffic by registry weight even if one registry has one provider and the other has nine, set `"zone-aware"` on the reference. This example uses the quick start's `ExampleService` and assumes providers have registered under both roots.

```ts
const app = createDubbo({
  application: { name: "example-consumer" },
  registry: {
    east: { address: "zookeeper://127.0.0.1:2181?rootPath=/east", zone: "east", weight: 3 },
    west: { address: "zookeeper://127.0.0.1:2181?rootPath=/west", zone: "west", weight: 1 },
  },
  onEvent(event) {
    if (event.type === "registrySelection") console.log(event.id, event.reason);
  },
});
const client = app.reference(ExampleService, {
  group: "dubbo", version: "1.0.0", registryIds: ["east", "west"],
  registryStrategy: "zone-aware", registryZone: "west", registryZoneForce: true,
  check: true, loadbalance: "roundrobin",
});
await app.start();
try {
  await client.say({ sentence: "Hello" });
} finally {
  await app.close();
}
```

- The client applies tag, routing, endpoint and connection constraints and favors current snapshots. Among equally fresh candidates the first eligible `preferred: true` registry in `registryIds` order wins, followed by the requested zone. **As in Java 3.3, a preferred registry takes precedence over a forced zone.** For strict isolation, include only permitted registries in `registryIds`. The Nacos naming `cluster` is independent of the registry `zone`.
- Set `registryZone` and `registryZoneForce` per reference, method or call. Here a missing west registry causes the startup check to fail. Without force, a missing zone falls back to registry weights. Omit the zone and keep both registries available for a roughly 75% east and 25% west split, then round robin within each registry. The default weight is 100. All zero weights give each registry the same probability.
- In this mode `subscribe()` retains each copy of a shared address with its `registryId` and `registryStale` flag. The first address satisfies `ready(timeoutMs, signal)`. Canceling that wait leaves other subscribers intact. Inspect the `registrySelection` event to see the actual choice.

### Handle a transient empty Nacos list

Set `emptyProtectionMs: 1500` on a Nacos registry to retain the last usable snapshot as `stale` on the first successful empty list. A second empty list withdraws it immediately. The hold lasts at most 1500 ms and never exceeds `discovery.maxStaleMs` since the last successful check. Failed reads cannot extend it. Missing services, disabled or unhealthy rows, mapping removal and ZooKeeper node deletion still take effect immediately. Keep the default of zero when the first empty list must stop traffic.

## Inspect the directory and configure balancing

Use a managed `reference()` for calls. Add an explicit `subscribe()` when you also need to inspect address updates. `ready(timeoutMs)` waits for an initial matching address, `current()` reads the latest snapshot, and `watch()` returns a function that removes its listener. A directory address still has to pass routing and connection checks before it can serve a call.

The following consumer uses the descriptor from the quick start. It requests weighted round robin, then overrides one call to use a per-tenant hash key.

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  application: { name: "example-consumer" },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  connection: {
    connectTimeoutMs: 2500,
    tcpKeepAliveMs: 30_000,
    tcpNoDelay: true,
    failureThreshold: 1,
    recoveryInitialDelayMs: 500,
    recoveryMaxDelayMs: 30_000,
  },
  onEvent(event) {
    if (event.type === "connection") {
      console.log(event.action, event.connection.url);
    }
  },
});
const options = {
  group: "dubbo",
  version: "1.0.0",
  registryIds: ["main"],
  loadbalance: "roundrobin" as const,
};
const client = app.reference(ExampleService, options);
try {
  await app.start();
  const subscription = app.subscribe(ExampleService, options);
  const stop = subscription.watch((endpoints) => console.log(endpoints.map(({ url }) => url)));
  try {
    await subscription.ready(5000);
    console.log(await client.say({ sentence: "Hello" }, { timeoutMs: 1000 }));
    console.log(await client.say({ sentence: "Hello" }, {
      loadbalance: "consistenthash",
      hashKey: "tenant-7",
      timeoutMs: 1000,
    }));
    console.table(app.connectionStatus());
  } finally {
    stop();
    subscription.close();
  }
} finally {
  app.releaseReference(client);
  await app.close();
}
```

| `loadbalance` | How it selects an eligible address |
| --- | --- |
| `random` | Weighted random. This is the fallback when neither the consumer nor the provider supplies a supported strategy. |
| `roundrobin` | Weighted round robin. Both this strategy and `random` use provider weight and warmup. |
| `leastactive` | Favors the address with the fewest active attempts, including attempts waiting for a connection. |
| `shortestresponse` | Uses observed successful-call latency and current activity. |
| `consistenthash` | Uses a stable key to select the same address while the eligible address set and ring are stable. Pass `hashKey` for Protobuf object inputs or streams. |
| `adaptive` | Compares two candidates using available provider load feedback, local latency, active calls, success rate, and weight. Managed HTTP/2 Triple can use Dubbo Java feedback. |

A per-call `hashKey` takes precedence. For unary calls you can extract a stable key once per logical RPC. This example uses the request sentence. Prefer a stable tenant ID in production. Supply `hashKey` directly for streams so the SDK never needs to read ahead.

```ts
const client = app.reference(ExampleService, {
  methods: {
    say: {
      loadbalance: "consistenthash",
      hashKeySelector: ([input]) => (input as { sentence?: string }).sentence,
      missingHashKey: "reject",
    },
  },
});
```

Without a selector, Java interface calls use scalar arguments selected by `parameters["hash.arguments"]`, defaulting to the first. Set `parameters["hash.nodes"]` to adjust the default of 160 virtual nodes. Consumer settings override the first candidate's advertised method and service defaults. By default a missing key emits `hashFallback` through `onEvent` and uses weighted random selection. The example rejects the call with `InvalidArgument` before dispatch instead.

A synchronous custom selector can also return a URL from the eligible candidates. Use `preferReady: true` to prefer open connections with capacity when available, or `sticky: true` to favor the last accepted address for a method while it remains eligible. Use `excludedEndpoints` or a tag to narrow the candidate set. A per-call `endpoint` pin must match an eligible address. See [RPC Service and Reference Configuration](../rpc-policy/) for routing and retry scopes.

## Update call policies through the configuration center

Enable each option independently for discovered references. The example uses `routes` for tag and condition routing, `configurators` for parameter overrides and `affinity` to prefer providers in the same region. Direct URLs bypass these rules.

```ts
const app = createDubbo({
  application: { name: "example-consumer", parameters: { region: "east" } },
  registry: { main: { address: "zookeeper://127.0.0.1:2181" } },
  configCenter: { registry: "main", routes: true, configurators: true, affinity: true },
  onEvent(event) {
    if (event.type === "configurator" || event.type === "affinity") console.log(event);
  },
});
```

Publish the following configuration as `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.configurators` in the `dubbo` group. It gives Say an 800 ms timeout and disables ordinary retries for `example-consumer`. The second entry excludes the specified provider for all consumers listening to the rule.

```yaml
configVersion: v3.0
scope: service
key: dubbo/apache.dubbo.demo.example.v1.ExampleService:1.0.0
enabled: true
configs:
  - side: consumer
    applications: [example-consumer]
    parameters:
      Say.timeout: 800
      Say.retries: 0
  - side: consumer
    providerAddresses: ["10.0.0.5:50051"]
    parameters:
      disabled: true
```

The client applies `<consumer-app>.configurators` first, then `<interface>:<version>:<group>.configurators`. Keep the colons for missing fields. Inside the document the `key` uses `[group/]interface[:version]`. The client supports consumer-side `timeout`, `retries`, `weight` and endpoint-wide `disabled`. The first three accept method prefixes. Per-call timeouts and retry counts take precedence over matching rules, which override reference defaults. Initial loading waits for valid rules or confirmation that the documents are absent. Invalid updates preserve the last valid rules. Delete a document to restore the next layer. Disabling an address never replays an accepted stream.

### Prefer providers in the same region

Set `application.parameters.region` on each provider. Publish this rule in the same group as `apache.dubbo.demo.example.v1.ExampleService:1.0.0:dubbo.affinity-router`.

```yaml
configVersion: v3.1
scope: service
key: dubbo/apache.dubbo.demo.example.v1.ExampleService:1.0.0
enabled: true
runtime: true
affinityAware:
  key: region
  ratio: 50
```

The `ratio` is the minimum percentage of eligible providers that must match. If one of two providers is in east, 50 selects only east and 51 keeps both. Fallback respects disabled addresses, forced tags and condition routing. At the default threshold of zero, no matches can leave an empty list. Use a positive value for fallback. The `affinity` event reports candidate and match counts and whether fallback occurred. Check `app.status().configuratorRules` for the number of watched override documents.

## Manage and diagnose connections

Managed references reuse connections within one application. The pool tracks the endpoint, HTTP version, and connection profile. For Triple, a connection is ready after the HTTP/2 peer sends SETTINGS. Calls respect the peer's stream capacity. When a normal GOAWAY retires a connection, accepted streams can finish while subsequent calls open a replacement.

Set `connection.maxConnectionsPerAddress` to allow several Triple sessions per address and TLS profile. The default is one. With two, a long stream using the last peer stream slot can coexist with a short call on a second session. Sessions open on demand before queuing. All references share the application's `maxConnections` limit. A full session does not count as a connection failure.

On Node.js 26, when the peer allows only one concurrent stream and another request immediately reuses the same session, the client can send a PING before dispatch. This adds up to one round trip to confirm the peer has processed the previous stream. The call deadline still applies. No business request is replayed by this check.

`app.reference(ExampleService, { connections: 2 })` gives this reference a private pool of up to two sessions per address. Omit `connections` or set it to zero to share. `isolateConnections: true` uses the application limit per address in a private pool. HTTP JSON supports agent isolation with this flag when no custom agent is supplied. It does not accept a positive Triple session count. Properties `connections` and `isolate-connections` are read when the reference initializes. `connectionStatus()` includes a zero-based `sessionIndex` for multi-session pools and `isolated` for private connections. Releasing a reference lets its admitted streams finish.

| `connection` setting | What it controls |
| --- | --- |
| `connectTimeoutMs`, `tcpKeepAliveMs`, `tcpNoDelay` | Connection setup budget and TCP socket options. |
| `pingIntervalMs`, `pingTimeoutMs`, `pingIdleConnections` | HTTP/2 PING checks. Set an interval to enable them and opt in separately to periodic checks on idle sessions. |
| `maxConnections`, `maxConcurrentCallsPerConnection`, `idleConnectionTimeoutMs` | Pool size, per-connection occupancy, and idle connection expiry. |
| `maxPendingRequests` | Per-connection HTTP/2 queue for peer stream capacity. Managed references default to zero, allowing another eligible address to be tried when the peer is full. |
| `failureThreshold`, `recoveryInitialDelayMs`, `recoveryMaxDelayMs` | Consecutive connection failures before quarantine and the bounds on recovery backoff. |
| `tls` | Application-wide client trust and identity. A reference can override fields for its RPCs with its own `tls` setting. |

A connection failure can temporarily quarantine an address while it remains in the service directory. The SDK skips it during normal selection and probes it with backoff. A successful probe restores it without sending a business RPC. Business RPC errors do not count toward connection quarantine.

Use `app.connectionStatus()` to inspect the endpoint state, whether it occupies a pool slot, active calls, consecutive failures, and the next retry time. `app.status()` also shows registry freshness and the readiness of references checked at startup. If the reference shows `no-address`, inspect the application mapping and service identity. For `routing`, check the tag and exclusion rules. For `unreachable`, check the advertised host, port, and TLS settings.
