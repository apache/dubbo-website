---
description: Inspect resources, metadata, certificates, load and recovery with getXdsConfig
linkTitle: xDS operations
title: Verify xDS policies and recovery
type: docs
weight: 2
---

After [native xDS setup](../native-xds/), make a real Triple request and inspect the application that sent it. If the consumer sees `orders` endpoints in EDS but returns `UNAVAILABLE`, work through these checks in order.

## Follow discovery to the workload

Connect to [local QoS](../../../reference-manual/qos/overview/) in the application's host or container. The read-only `getXdsConfig` command requires `PRIVATE` permission. Read the summary first. Replace `1.1` and `0` with the internal application ID and registry index. The resource page ends with an offset and page size. Use 1–64 entries and expect a 512 KiB response cap.

```text
getXdsConfig
getXdsConfig --app 1.1 0 resources 0 16
getXdsConfig --app 1.1 0 targets
getXdsConfig --app 1.1 0 load
getXdsConfig --app 1.1 0 certificates
getXdsConfig --app 1.1 0 serving
```

| View | Next check |
| --- | --- |
| Summary | For ADS `BACKOFF`, inspect the agent, shared socket and Istiod connection. Sustained `adsFlowControl.pendingResponses` with increasing `pendingMillis` suggests a slow callback. Subscriptions may share a connection |
| `resources` | Follow listeners (LDS), routes (RDS), clusters (CDS) and endpoints (EDS). For `REQUESTED` or `ABSENT` check FQDN, Service port and dependency names. `NACKED_WITH_LAST_GOOD` retains a previous version. `NACKED_WITHOUT_RESOURCE` has no usable version. Compare each accepted version with its latest rejection |
| `targets` | `ACKED` means the resource passed validation. Compare `candidateGeneration` with `routeGeneration` and inspect `waitingFor`. The previous route may serve while its replacement waits. If discovered endpoints exceed available instances, check metadata application, group, protocol and port |
| `certificates` and `serving` | Inspect validity dates, refresh errors, inbound policy and actual listener state. Initial inbound LDS and certificate readiness use `xds.bootstrap.wait`, default 30000 ms. Separate metadata ports also need inbound rules |
| `load` | Compare real calls, active attempts, circuit limits and drops. Endpoints may still be waiting for transport readiness. Enable registry metrics for `dubbo.xds.*` |

Registry `xds.metadata.concurrency` defaults to 4 and `xds.metadata.max-endpoints` to 2048. Refresh defaults to 30000 ms and `xds.metadata.ttl` to 60000 ms. An initial failure isolates the instance and triggers retries. A failed refresh can reuse only unexpired metadata for that instance. Withdrawal removes it immediately.

## Exercise traffic policies

- Match VirtualService rules against actual RPC paths and headers. Route weights select a cluster before priority, locality and endpoint selection. With a 90/10 split and an empty second subset, calls selecting it fail. Its share stays assigned to it. `xds.router-combination` defaults to `strict` and reports a conflict when another router changes the set. `restrict` permits narrowing only.
- `ROUND_ROBIN` and `LEAST_REQUEST` ignore endpoint weights. Locality weights remain independent. `RING_HASH` defaults to a `xds.ring-size-cap` of 4096. `MAGLEV` is rejected. A newly connecting priority has a ten-second grace period. Explicit failure can trigger earlier fallback. Waiting, fault delays and unary retries consume the original deadline. Streams are never replayed.
- The DEFAULT CDS `max_requests` bounds active attempts and defaults to 1024. Local admission and EDS drops do not trigger upstream retries. Supported `outlier_detection` fields can temporarily eject endpoints by success rate or failure percentage. Inspect the actual CDS to see which fields the control plane generated.
- For mTLS changes, establish a new connection and verify certificate identity and SANs. New calls use the current inbound policy. Admitted streams can continue. DENY takes precedence and both business and metadata requests must pass ALLOW checks.

## Distinguish disconnects, withdrawals and reporting gaps

The first successful default bootstrap from `GRPC_XDS_BOOTSTRAP` or `GRPC_XDS_BOOTSTRAP_CONFIG` is cached for the process. Restart to change that default. Certificate files rotate independently. The client supports ordered servers under a single authority and v3 state-of-the-world ADS. A connection failure before the first response can trigger fallback while a required resource is missing. A higher priority server can resume ownership on a watched response. Disconnection retains accepted resources. An accepted withdrawal removes them.

Load reporting (LRS) starts only for CDS `lrs_server: { self: {} }`. `PAUSED` indicates a zero interval and `RATE_LIMITED` a positive interval below 10 ms. Inspect `loadReportBacklog` and `evictedWindows` for backlog and loss. LRS reconnects independently of ADS. After recovery verify the accepted version, available instances and a new business response together. See the [operations reference](https://github.com/apache/dubbo/blob/3.3/dubbo-xds/OPERATIONS.md).
