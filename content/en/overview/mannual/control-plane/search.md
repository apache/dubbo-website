---
aliases:
  - /en/overview/reference/admin/search/
title: "Find services, instances and interface bindings"
linkTitle: "Find and bind services"
description: "Identify discovery sources and versions and resolve missing or ambiguous interface mappings."
type: docs
weight: 3
no_list: true
---

In the [packaged example](../../../reference/setup/install/), `order` calls `inventory` by interface. Start with the cluster, namespace and discovery source, then inspect how the consumer selects a provider.

## Find a managed service

1. Sign in and open **Traffic Management → xDS services**. The default cluster ID is `local` and the application namespace is `dubbo-apps`.
2. Select `inventory` and check the protocol, port, interface and discovery source. Compare registered and ready counts for `v1` and `v2`. A registered instance may still be starting.
3. Check for `order` in the client section. If it is absent, inspect the binding, consumer availability and SDK reports.

Inspect a provider's metadata revision in the instance list. Hover for the full value. Expand a consumer to see revision confirmations, center reads and direct reads. Replicas with the same revision can share one full read. The metadata revision is independent of the traffic policy version.

Run `./dubbo-admin diagnose` for `metadataRevisions`, `confirmed`, `centerReads` and `directReads`. If a configured center shows only direct reads, check the Secret, permissions and connectivity. The SDK watches mapping updates and deletions and reconciles every 15 seconds. When several providers qualify, consumer replicas must agree on the mapping.

## Resolve an interface binding

A reference matches by fully qualified interface name, group, interface version and protocol. Under **Interface bindings**, find the consumer and service account for that reference and select **Inspect**.

| Situation | Action |
| --- | --- |
| One candidate | Keep automatic binding and check that the reference resolves |
| No provider | Check provider readiness, interface, group, interface version and protocol |
| Several candidates | Verify the target application and port, choose **Pin target** and save |
| Pinned target unavailable | Restore the target or choose a new one explicitly. There is no automatic fallback |
| Stop discovery for the reference | Disable the binding and save. Select a binding mode to resume discovery |

Pinning selects a service. To split traffic between releases of the same service, keep the binding and [edit the traffic policy](../governance/).

## Compare with Kubernetes resources

```sh
kubectl -n dubbo-apps get deployments,pods -L app,version
kubectl -n dubbo-apps get dubboworkloads,dubbobindings
kubectl -n dubbo-apps get services,endpointslices
kubectl -n dubbo-apps get serviceentries.networking.istio.io
```

For Kubernetes, check the Service and ready endpoints. For Nacos, check the namespace, group and instance health. For managed ZooKeeper or `dual-zookeeper`, compare the ZooKeeper membership of `inventory` with the following resources.

```sh
kubectl -n dubbo-apps get pods -l app=inventory -o custom-columns=NAME:.metadata.name,UID:.metadata.uid,IP:.status.podIP
kubectl -n dubbo-apps get serviceentry.networking.istio.io dubbo-inventory -o yaml
```

Check child names under `/dubbo-xds/local/dubbo-apps/inventory` against Pod UIDs in the default installation. The ServiceEntry `spec.endpoints` reflects available addresses from the selected source. The two lists may differ during dual registration. Edit bindings and policies through Admin. The controller regenerates managed resources.

## Find traditional Nacos services

When `nacos.traditional` is enabled, select the traditional catalog, named `local / Nacos (traditional)` by default. Search by application or interface and verify the registration group and addresses. Traditional consumers use their existing rules and do not appear in the managed xDS client list.

## Find traditional ZooKeeper services

After enabling the [traditional ZooKeeper catalog](../profiles/), select `local / ZooKeeper (traditional)` and check applications, interfaces and instances. For an empty list, verify the registry endpoint and read permissions on `/services`, `/dubbo/metadata` and `/dubbo/mapping`. If a rule fails to save, check permissions under `/dubbo/config`. Nacos and ZooKeeper maintain separate catalogs and rules.
