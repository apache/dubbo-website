---
aliases:
  - /en/overview/reference/admin/documentation/
title: "Operate and troubleshoot Dubbo Admin"
linkTitle: "Operations and troubleshooting"
description: "Check an installation, diagnose injection and RPC failures, back up governance records, upgrade and uninstall."
type: docs
weight: 5
no_list: true
---

Check `kubectl config current-context` and the namespaces first. The examples use `dubbo-system` and `dubbo-apps`. For CLI installations run `./dubbo-admin status` for health and certificate expiry and `./dubbo-admin diagnose` for redacted diagnostics. For Helm installations run `helm status dubbo-admin -n dubbo-system`.

## Start with the symptom

| Symptom | Checks and actions |
| --- | --- |
| Resource conflict or insufficient permissions | Check cluster and namespace ownership, CRD, webhook, RBAC and TokenReview permissions. Select reuse mode for existing Istio |
| Components ready but CLI verification failed | Check quotas, image pulls and injection events in the application namespace. After fixing the issue, rerun `./dubbo-admin verify --timeout 15m` |
| Production settings rejected | Check `./dubbo-admin profile dump production`. Use `-f platform-production.yaml` to omit Nacos and review [external service settings](../profiles/) |
| Application cannot read a ZooKeeper rule | Check the registry and configuration endpoints, application digest identity and rule ACL. Restart Admin after changing the Secret. Update existing rule ACLs separately |
| Empty dashboards | Verify [Prometheus targets and Jaeger results](../observability/), then check Grafana data sources, sign-in and time range |
| Application Pod missing agents | Check namespace enrollment and Istio labels, the Deployment Pod template, and both injection webhooks. Check for explicit opt-out |
| Pod running but service missing | Check `dubbo-xds` and runtime dependencies, registry settings, service name, port and [interface bindings](../search/). For Nacos check group, credentials and port 9848 |
| Missing managed ZooKeeper instances | Check `zookeeper.xds`, agent logs, connectivity to port 2181, `zookeeper.xdsSecret` in both namespaces and managed path ACLs. [Compare ephemeral nodes, Pod UIDs and IPs](../search/) |
| ZooKeeper snapshot unavailable | Inspect `dubbo_controller_unavailable_zookeeper_snapshots` on the controller. A failed read retains only previously verified instances with a valid identity, readiness and lease. A confirmed empty directory withdraws those instances |
| Traffic unchanged after publication | Check ready versions, write status, SDK reports and recent receipts using the [policy guide](../governance/) |
| Console unreachable | Keep the port forward open and use `/admin/`. If local port 8888 is busy, forward `18888:8888` and open local port 18888 |

```sh
kubectl -n dubbo-system get pods
kubectl -n dubbo-system logs deployment/dubbo-controller --tail=80
kubectl -n dubbo-apps get pods,dubboworkloads,dubbobindings,dubbopolicies
kubectl -n dubbo-apps get events --sort-by=.lastTimestamp
```

## Maintain a CLI installation

Write the **complete desired settings** to `settings.yaml`, including your profile, namespaces and dependency settings. Use the same release to adjust parameters such as replica count. The CLI rejects incompatible versions and changes of dependency ownership in place.

```sh
./dubbo-admin backup --snapshot before.json
./dubbo-admin upgrade -f settings.yaml --dry-run
./dubbo-admin upgrade -f settings.yaml --timeout 15m
./dubbo-admin verify --timeout 15m
```

- `./dubbo-admin rollback --timeout 15m` restores the previous compatible installation settings. Use console history for a single traffic policy.
- `./dubbo-admin restore --snapshot before.json --yes` recreates missing histories for the original installation and Service UIDs. It rejects conflicting records. Use a new filename for each backup.
- Snapshots contain policy and binding history. Protect cluster data, keys, certificates, external registries and telemetry data separately. Reapply the original installation settings to renew managed certificates nearing expiry. Plan root rotation separately.

## Maintain a Helm installation

Keep the original values and version. Back up release history, Secrets and Dubbo resources before upgrading. Compare CRDs with the new chart because Helm does not automatically upgrade definitions under `crds/`. Keep both namespaces stable. Rerun `helm upgrade --install` with the complete values and check the sample RPC. To restore compatible settings, find a revision with `helm history dubbo-admin -n dubbo-system` and run `helm rollback dubbo-admin <revision> -n dubbo-system --wait`.

The controller management certificate lasts one year. Before expiry, increase `controllerTLSRevision` from 1 to 2 in your Helm values and upgrade to issue a new certificate under the same CA. Keep the new value and increment it for each renewal. Helm rollback also restores historical Secrets, so check their validity first.

Before enabling managed ZooKeeper on an upgrade, check that the `DubboWorkload` source enum includes `zookeeper` and `dual-zookeeper`. Review and apply the updated CRDs before upgrading the control plane and deploying new applications. Coordinate changes affecting other workloads with the cluster administrator.

```sh
helm show crds ./dubbo-admin-0.8.0.tgz > dubbo-crds.yaml
kubectl diff -f dubbo-crds.yaml
```

After reviewing the changes, run `kubectl apply --server-side -f dubbo-crds.yaml`.

## Uninstall

Back up first, migrate managed applications away and wait for their Pods to exit. If you used the sample, run `kubectl -n dubbo-apps delete -f platform-demo.yaml` first. Removing bundled Nacos, ZooKeeper, Prometheus, Grafana or Jaeger discards their ephemeral data.

- **CLI** runs `./dubbo-admin uninstall --yes`. Namespaces, Secrets, CRDs, application Services and platform records remain.
- **Helm** runs `helm uninstall dubbo-admin -n dubbo-system --wait`. Helm deletes release-managed Secrets. Precreated namespaces, Istio and CRDs remain. Inspect residual application resources and namespace labels before reusing the namespace.

External Nacos and ZooKeeper data remains under your control. Deleting a shared CRD affects other namespaces. Check for dependencies before cleanup.
