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

Use `methods.say` for the method-specific provider deadline, cap, execution limit, published weight, balancing, retries, or parameters. Service and method `executes` limits both apply when configured. Pass the handler's `context.signal` to asynchronous work or downstream RPCs to propagate cancellation and the deadline. Call `provider.close()` on shutdown to withdraw registrations and drain connections.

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

One RPC deadline covers discovery, connection setup, queueing and retries. Set `idempotent: true` and `retries` together for ordinary retries of dispatched unary calls before a response starts. `retryBackoffMs` delays these retries within the same deadline. Streaming RPCs stay with one provider once dispatched. The transport can retry once under `failover` if HTTP/2 proves a unary call was unprocessed, such as `REFUSED_STREAM`.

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

For RPC policies such as timeout, retries, and load balancing, the consumer checks per-call options, explicit JS method settings, explicit JS Reference settings, then configuration-center values. Application properties take precedence over global properties. Headers and extension parameters merge by key, with per-call values applied last. Provider properties are read on startup. Reference identity and subscription settings are read when the subscription is created. Recreate the reference to apply changes to its service group, version, or provider applications. The SDK reads supported per-RPC policies on each call.

[Node.js SDK options and configuration-center reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#application-configuration)
