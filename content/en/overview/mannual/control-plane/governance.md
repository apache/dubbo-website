---
title: "Publish, verify and roll back xDS policies"
linkTitle: "Manage xDS traffic"
description: "Use inventory and order to try version splits, timeouts, concurrency limits, verification and rollback."
type: docs
weight: 4
no_list: true
---

Start with all `inventory` traffic on `v1`, send 10% to `v2` and return to the first revision. [Start the demo and verify a successful RPC](../../../reference/setup/install/). The policy applies to managed Triple traffic on one service and port.

## Establish a baseline for rollback

1. In **Traffic Management → xDS services**, select `inventory`. Check that both versions have available instances and the [binding for order](../search/) is resolved.
2. Under **Traffic policy**, add two versions. Associate subset `stable` with Pod label `version=v1` and `canary` with `version=v2`. Use the first column below.
3. Enter a reason and click **Preview changes**. Compare the previous and proposed policies and generated Istio resources. Check the service, port and consumers, then click **Publish changes**. If reviews are enabled, submit for review. Another reviewer must approve within 30 minutes. The previous policy stays active pending approval.
4. Record the first revision number. Confirm the configuration and calls, then publish the second revision using the same steps.

| Setting | First revision | Second revision |
| --- | ---: | ---: |
| `stable` weight | 100% | 90% |
| `canary` weight | 0% | 10% |
| Timeout in milliseconds | 750 | 750 |
| Maximum concurrent requests | 32 | 32 |

Weights must total 100%. Set a timeout or concurrency limit to 0 to leave it unset. Choose production limits based on latency and capacity.

## Check how far the change has propagated

| Evidence | What it establishes |
| --- | --- |
| The policy status shows a write to Istio | The controller wrote the corresponding Istio resources |
| The client row for `order` shows a matching policy | This instance reported configuration matching the current revision. Check the other instances too |
| Effective weights, counters and provider receipts | After the second revision, look for successful unary calls to both `v1` and `v2` |

The demo logs every 50 successes. The log shows that requests succeeded. Use console receipts to identify the actual version. A small sample may miss `v2`. A receipt confirms a recent hit on a target. To measure a long-term ratio, collect a larger sample. Streaming and metadata calls are excluded from the business unary RPC counters.

```sh
kubectl -n dubbo-apps get dubbopolicies
kubectl -n dubbo-apps get virtualservices.networking.istio.io,destinationrules.networking.istio.io
kubectl -n dubbo-apps logs deployment/order-v1 -c order --tail=10
```

If SDK confirmation is missing, check that all bound local consumers report their SDK version and `triple-v1` support. Preview again if a caller or SDK changed. On failure inspect the status details before resubmitting.

## Roll back

In the change history select the first revision, click **Preview rollback**, verify the 100/0 split, enter a reason and confirm. Recheck the write status, client configuration and receipts for new requests. Historical counters remain cumulative.

## Switch a dual-source service

`dubbo.apache.org/source: dual` pairs Kubernetes with Nacos. `dual-zookeeper` pairs Kubernetes with ZooKeeper. Start dual registration with a fresh Deployment template. The webhook rejects a source label change on an already injected template. If a native Kubernetes Service already owns the hostname, give the dual-registered service a distinct name, check bindings and migrate callers. Dual registration creates `inbound-<service>` and one ServiceEntry for consumers. The ServiceEntry needs its own hostname.

1. Start on Kubernetes. Compare Pods, readiness and version counts for both sources in the service details.
2. Select the paired registry or `union`. A Pod present in both lists counts once. Preview and publish, then verify client acceptance and successful calls.
3. Roll back from history or publish Kubernetes again. Switching requires available instances at the target. During a registry outage you can return to a healthy Kubernetes source. Restore the snapshot before selecting the registry or union.

Traditional Nacos and ZooKeeper applications retain condition routing, tag routing and dynamic configuration in their own catalog. This xDS form handles version weights, timeouts and concurrency limits. It does not update traditional consumers or edit method, header, retry or script rules.
