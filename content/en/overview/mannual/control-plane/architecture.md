---
aliases:
  - /en/overview/reference/admin/architecture/
title: "Choose how to install Dubbo Admin"
linkTitle: "Architecture and installation options"
description: "Compare CLI and Helm installations, reuse Istio and configure dedicated namespaces and external Nacos or ZooKeeper."
type: docs
weight: 1
no_list: true
---

For a new cluster, start with [install and verify](../../../reference/setup/install/). Run these commands from the extracted release. Use one tool for an installation and keep using it for upgrades and removal.

| Environment | Entry point | Istio owner | Verification |
| --- | --- | --- | --- |
| New cluster | `./install.sh` | Dubbo CLI | Automatic check, then `dubbo-admin verify` |
| Existing Istio | `./install.sh --set istio.mode=existing` | Existing operator | CLI injection checks and a real RPC |
| Existing Istio with Helm releases | `helm upgrade --install` | Existing operator | Readiness and `verify-demo.sh` |

CLI and Helm share [profiles and component settings](../profiles/). Connect both traditional Nacos and ZooKeeper catalogs, and selectively install or reuse Prometheus, Grafana and Jaeger.

## How the components work together

- In `dubbo-system`, Admin serves the console and governance APIs. The controller enrolls applications, collects services and instances, manages interface bindings and writes policies to Istio resources.
- In `dubbo-apps`, each managed Deployment receives a `dubbo-agent`. At startup the SDK declares exports and references over a local socket. The controller works with Kubernetes Services and EndpointSlices, Nacos instances or [ZooKeeper ephemeral nodes](../profiles/) according to the discovery source.
- Istiod generates xDS configuration from registry and routing resources. The Istio `grpc-agent` template supplies bootstrap configuration and workload identity. The Dubbo SDK performs discovery and routing. Business RPCs flow between applications without passing through the console.

## Reuse Istio with Helm

This example uses Istio 1.31.1 with its default revision and Helm 3.19 or later. Check for the `networking.istio.io/v1` and `security.istio.io/v1` APIs and a working `grpc-agent` injection template. For a named revision, replace `istio-injection=enabled` below with `istio.io/rev=<revision>`. Use just one injection label. The corresponding CLI option is `--set istio.revision=<revision>`.

Prepare two dedicated namespaces. If they exist, inspect their labels and workloads first to avoid changing injection for other users.

```sh
kubectl create namespace dubbo-system
kubectl label namespace dubbo-system istio-injection=disabled
kubectl create namespace dubbo-apps
kubectl label namespace dubbo-apps istio-injection=enabled dubbo.apache.org/enroll=dubbo-system
```

Choose the chart that matches your Admin release. The default includes standalone Nacos. Append `--set nacos.mode=disabled` to the installation command for Kubernetes discovery alone.

```sh
CHART=./dubbo-admin-0.8.0.tgz
helm show values "$CHART"
helm upgrade --install dubbo-admin "$CHART" -n dubbo-system --wait --timeout 15m
helm status dubbo-admin -n dubbo-system
kubectl -n dubbo-system get deployments
kubectl -n dubbo-apps create -f platform-demo.yaml
./verify-demo.sh
```

Check for successful calls from `order`, then [sign in](../../../reference/setup/install/). Helm reports deployment status. The sample verifies real requests. If you changed `apps`, use that namespace when creating the sample and running `./verify-demo.sh <namespace>`.

Helm installs the Dubbo CRDs, components and admission webhook, and generates console credentials and management certificates. Upgrades query the cluster to reuse them. Protect release history and Secrets. Offline `helm template` generates fresh sensitive values. Keep that output out of version control and never apply it over an existing installation.

## Use existing Nacos

Prepare both namespaces as above. In a local file named `nacos.env` with restricted permissions, supply `NACOS_USERNAME` and `NACOS_PASSWORD` on separate `KEY=value` lines. Create a Secret with the same name in both namespaces. Allow the control plane and applications to reach the Nacos server and gRPC ports, typically 8848 and 9848.

```sh
for ns in dubbo-system dubbo-apps; do
  kubectl -n "$ns" create secret generic dubbo-nacos-auth --from-env-file=nacos.env
done
```

Save the following as `nacos-values.yaml`. Substitute your address and Nacos namespace ID. Leave the ID empty for the default namespace. `source` determines the default discovery source for managed applications. `traditional` also connects the traditional catalog. Use distinct groups.

```yaml
source: nacos
nacos:
  mode: existing
  address: nacos.registry.svc:8848
  namespace: ""
  secret: dubbo-nacos-auth
  group: DUBBO_XDS
  traditional: true
  traditionalGroup: DEFAULT_GROUP
```

Choose one of these methods with existing Istio. The CLI `production` profile starts two replicas each of Admin and the controller. It requires authenticated external Nacos or explicitly disabled Nacos. Omit `--set istio.mode=existing` to let the CLI install Istio.

```sh
./install.sh --profile production --set existingNamespaces=true \
  --set istio.mode=existing -f nacos-values.yaml --timeout 15m
```

For a Helm-managed installation, use the following command instead.

```sh
helm upgrade --install dubbo-admin ./dubbo-admin-0.8.0.tgz -n dubbo-system \
  -f nacos-values.yaml --set profile=production --wait --timeout 15m
```

CLI settings such as `--profile`, `existingNamespaces` and `istio.mode` belong to the installer. Helm accepts the values defined by the chart. Plan availability, access control and backups for external registries separately.
