---
description: Configure application-level discovery and call policies for the Node.js SDK
linkTitle: Discovery and Call Policies
title: Discovery and Call Policies
type: docs
weight: 2
---

The Node.js SDK resolves Triple addresses through application-level discovery. The provider registers its application instance and publishes service metadata. The consumer uses the interface-to-application mapping, instance addresses, and revisioned metadata to select matching services by group, version, and protocol.

## Run application-level discovery

Build the examples as described in the [Quick Start](../quick-start/) and prepare a reachable ZooKeeper or Nacos server. Use the same registry address for the provider and consumer.

| Registry | `DUBBO_REGISTRY_URL` |
| --- | --- |
| ZooKeeper | `zookeeper://127.0.0.1:2181` |
| Nacos 3.2 HTTP v3 | `nacos://127.0.0.1:8848?nacosApiVersion=v3` |
| Nacos 2.x HTTP v2 | `nacos://127.0.0.1:8848?nacosApiVersion=v2` |

For example, run these commands in separate terminals.

```sh
export DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181'
pnpm --filter dubbo-node-example server
```

```sh
export DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181'
pnpm --filter dubbo-node-example client
```

The consumer reads an address snapshot with `subscribe().ready()` and invokes the service through the client returned by `reference()`. Set `DUBBO_PROVIDER_APP=example-provider` to select that application explicitly. Set `DUBBO_URL` to use direct addresses, with semicolons between multiple addresses.

Across hosts or containers, use `DUBBO_HOST` for the provider's bind address and `DUBBO_ADVERTISED_HOST` for the address consumers can reach.

### Nacos v3 authentication

Set `DUBBO_REGISTRY_USERNAME` and `DUBBO_REGISTRY_PASSWORD` on the provider and consumer. The SDK uses the runtime identity for Naming and Config reads. When publishing through Nacos v3 and using it as the metadata center, set `DUBBO_NACOS_WRITER_USERNAME` and `DUBBO_NACOS_WRITER_PASSWORD` on the provider to supply a Config identity with the required write permissions. Consumers only require the runtime identity. [Nacos v3 configuration reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#nacos-http-apis)

### Configuration center

Set `DUBBO_CONFIG_CENTER=1` to pass `configCenter: { registry: "main" }` to `createDubbo()`. The SDK reads `dubbo.properties` in the `dubbo` group and the application properties in the group named after the application. Explicit JS settings override matching configuration-center values. Per-call options override method and reference defaults.

```properties
dubbo.consumer.sticky=true
dubbo.reference.apache.dubbo.demo.example.v1.ExampleService.say.parameters.zone=local
```

## Publication, reference, and call options

| Where | Example options |
| --- | --- |
| `publish()` | `group`, `version`, `delayMs`, `weight`, and `parameters`. Set the provider's `timeoutMs` and `executes` in `methods.say`. |
| `reference()` | `check: true` and `checkTimeoutMs` control startup verification. Select addresses with `loadbalance: "roundrobin"` or `"leastactive"` and prefer open connections with available capacity through `preferReady`. |
| `methods.say` in reference options | Use `actives` to bound concurrent calls. For idempotent methods, configure `idempotent: true`, `retries`, and `retryBackoffMs`. |
| `client.say(request, options)` | Set `timeoutMs`, `signal`, `headers`, or `waitForReady` for this call. Waiting for readiness and retrying both count toward the call deadline. |
| `createDubbo({ connection })` | Configure `connectTimeoutMs`, `tcpKeepAliveMs`, `tcpNoDelay`, and `recoveryInitialDelayMs` for connection setup, keepalive, and recovery. Inspect the pool with `connectionStatus()`. |

The example's `Say` method has no side effects, so it can opt into idempotent retries. Match each policy to the semantics of the RPC. The SDK also supports subscription updates, releasing references, and selecting available connections. [Node.js SDK API reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md)
