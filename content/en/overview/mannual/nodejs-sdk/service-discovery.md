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

For Nacos authentication, set `DUBBO_REGISTRY_USERNAME` and `DUBBO_REGISTRY_PASSWORD` on the examples. A Node.js publisher that uses Nacos v3 as its metadata center also needs a Config writer for interface mappings and remote metadata. Set `DUBBO_NACOS_WRITER_USERNAME` and `DUBBO_NACOS_WRITER_PASSWORD` on the provider, or configure `nacosConfigWriter` directly. Consumers use the runtime identity. If your Nacos deployment restricts Config writes, you can share a separate metadata center with Java using `metadataReport.registry`. [Nacos HTTP API configuration](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#nacos-http-apis)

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

A synchronous custom selector can also return a URL from the eligible candidates. Use `preferReady: true` to prefer open connections with capacity when available, or `sticky: true` to favor the last accepted address for a method while it remains eligible. Use `excludedEndpoints` or a tag to narrow the candidate set. A per-call `endpoint` pin must match an eligible address. See [RPC Service and Reference Configuration](../rpc-policy/) for routing and retry scopes.

## Manage and diagnose connections

Managed references reuse connections within one application. The pool tracks the endpoint, HTTP version, and connection profile. For Triple, a connection is ready after the HTTP/2 peer sends SETTINGS. Calls respect the peer's stream capacity. When a normal GOAWAY retires a connection, accepted streams can finish while subsequent calls open a replacement.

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
