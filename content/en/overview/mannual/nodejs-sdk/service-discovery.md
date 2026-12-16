---
description: Discover service addresses with Nacos or ZooKeeper and configure client-side load balancing and connection recovery
linkTitle: Discovery and Load Balancing
title: Service Discovery, Load Balancing, and Connections
type: docs
weight: 2
---

Application-level discovery resolves the interface to provider applications, watches their instances and reads metadata at each instance revision. The directory matches interface, group and version. Each call also checks method availability, media capabilities, routing and connection health.

## Run a provider and consumer

Build the [quick start](../quick-start/). With ZooKeeper running, execute the commands in separate terminals. Unset `DUBBO_URL` because the example gives direct addresses precedence.

```sh
DUBBO_REGISTRY_URL=zookeeper://127.0.0.1:2181 pnpm --filter dubbo-node-example server
DUBBO_REGISTRY_URL=zookeeper://127.0.0.1:2181 DUBBO_SHOW_POLICY=1 pnpm --filter dubbo-node-example client Ada
```

[settings.ts](https://github.com/apache/dubbo-js/blob/dubbo3/example/dubbo-node-example/settings.ts) also accepts `DUBBO_REGISTRY_URL` set to `nacos://127.0.0.1:8848?namespace=public&nacosApiVersion=v3`. Quote the entire value in the shell. Set `DUBBO_REGISTRY_USERNAME` and `DUBBO_REGISTRY_PASSWORD` for runtime access. For Nacos 3.2 v3 configuration writes, supply `DUBBO_NACOS_WRITER_USERNAME` and `DUBBO_NACOS_WRITER_PASSWORD` only to publishers. Align namespaces, instance groups and mapping data across both peers.

## One or more registries

Use `registry: zookeeper("127.0.0.1:2181")` for one registry. Name multiple entries under `registries` and select them through `target.registries` on clients or `registries` on services. The example merges both directories. With `zoneAware` the client chooses a registry before balancing its providers. For a single registry, remove the other entry and adjust the target list.

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { nacos } from "@apachedubbo/dubbo-node/nacos";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "example-consumer",
  registries: {
    east: nacos({ address: "127.0.0.1:8848", apiVersion: "v3", zone: "east", emptyProtectionMs: 1500 }),
    west: zookeeper({ address: "127.0.0.1:2181", zone: "west" }),
  },
  connection: {
    connectTimeoutMs: 2500, tcpKeepAliveMs: 30000, tcpNoDelay: true,
    maxConnectionsPerAddress: 2, maxConcurrentCallsPerConnection: 64,
    health: { failureThreshold: 3, recoveryInitialDelayMs: 500, recoveryMaxDelayMs: 10000 },
  },
});
const ref = app.createReference(ExampleService, {
  group: "dubbo", version: "1.0.0",
  target: { registries: ["east", "west"], strategy: "merge", providedBy: "example-provider" },
  routing: { preferReady: true },
  startup: { mode: "subscribe", timeoutMs: 5000 },
  loadBalance: "roundRobin",
});
try {
  await app.start();
  const stop = ref.watch(list => console.log(list.map(item => item.url)));
  try {
    await ref.ready({ timeoutMs: 5000 });
    console.log(ref.endpoints().length);
    console.log(await ref.client.say({ sentence: "Ada" }, { timeoutMs: 1000 }));
    console.log(app.connectionStatus().map(({ state, activeCalls }) => ({ state, activeCalls })));
  } finally {
    stop();
    await ref.close();
  }
} finally {
  await app.close();
}
```

Set `providedBy` when the application is known or omit it to use the interface mapping. To watch addresses alone, after startup use `app.subscribe({ name: ExampleService.typeName, group: "dubbo", version: "1.0.0" }, { providedBy: "example-provider" })`. Read `current()`, register `watch()` or await `ready({ timeoutMs, signal })`. Finish with `await subscription.close()`. Log only necessary fields because metadata can contain tokens.

### Separate instance registration and metadata

For example, keep instances in Nacos and metadata in ZooKeeper. Use the same `metadataReport.registry` on both sides. With `remote`, clients need access to the metadata center. With `local`, expose the provider’s Triple metadata service. Give the two applications different names.

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { nacos } from "@apachedubbo/dubbo-node/nacos";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";

const app = createDubbo({
  name: "orders",
  metadata: { type: "remote" },
  registries: {
    instances: nacos({ address: "127.0.0.1:8848", roles: { metadata: false } }),
    metadata: zookeeper({ address: "127.0.0.1:2181", register: false, subscribe: false }),
  },
  metadataReport: { registry: "metadata", check: true, retries: 3, backoffMs: 1000 },
});
```

Bound stale addresses during source failures with `discovery.maxStaleMs`. For restart recovery configure `directory`, `key` and `maxAgeMs` under `discovery.cache`, isolating tenants and environments. Nacos `emptyProtectionMs` allows time to confirm a transient empty list. Withdrawn services must still disappear. ZooKeeper uses native watches and resubscribes after session recovery.

## Selection and connection recovery

Choose `random`, `roundRobin`, `leastActive`, `shortestResponse`, `adaptive` or `consistentHash` for random, rotating, activity-based, latency-based, feedback-driven or key-based selection. See [method policies](../rpc-policy/) for hashing. Combine `target.strategy: "zoneAware"` with `routing.zone`. Set `requireZone: true` to prevent cross-zone fallback. Exclude origins with `routing.excludedEndpoints`.

The shared pool reuses HTTP/2 sessions by destination. Use `connection: { poolSize: 2 }` on a reference to isolate its sessions. Repeated connection failures quarantine the affected endpoint. Probes back off between the initial and maximum delays and return healthy connections to service. Business errors differ from TCP failures. Use `app.status()` for discovery, `app.connectionStatus()` for pool state and `diagnostics.onSelection` to distinguish filtered candidates from dispatches.

### When the directory has addresses but a call fails

Verify reachability from the client, TLS hostnames, group/version, path and instance [message formats](../content-type/). Use listener `advertise` for the external address and `http1.advertisedPort` for cleartext HTTP/1.1. Configure trust roots and client certificates under `connection.tls`. Inspect quarantine and recovery events and each attempt’s origin before changing retry policy, especially for writes.
