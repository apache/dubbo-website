---
title: "Choose a Dubbo Admin installation profile"
linkTitle: "Profiles and components"
description: "Combine development, demo or production settings with Nacos, ZooKeeper, Prometheus, Grafana and Jaeger."
type: docs
weight: 1
no_list: true
---

Follow [Install and verify](../../../reference/setup/install/) to download and extract the release. Choose an environment first, then select services and size the deployment. Run all commands from the extracted directory.

## Choose a single-cluster profile

| Profile | Replicas | CPU / memory request per Pod | Defaults and use case |
| --- | ---: | --- | --- |
| `minimal` | 1 | 50m / 96Mi | Small Kubernetes Service development environment |
| `dev` | 1 | 50m / 96Mi | Development with standalone Nacos |
| `default` | 1 | 100m / 128Mi | Standalone Nacos, used when no profile is specified |
| `kubernetes` | 1 | 100m / 128Mi | Kubernetes discovery with Nacos disabled |
| `demo` | 1 | 100m / 128Mi | Evaluate Nacos, ZooKeeper, Prometheus, Grafana and Jaeger together |
| `production` | 2 | 250m / 256Mi | Supply an authenticated external Nacos endpoint or explicitly disable Nacos |

Resource requests apply to each Admin and controller replica. Allow extra capacity for Istio, add-ons and applications. The CLI installs Istio by default. Production requires at least two replicas and uses disruption budgets and topology spreading. Configure availability separately for an existing Istio installation.

```sh
./dubbo-admin profile list
./dubbo-admin profile diff dev production
./dubbo-admin profile dump dev > custom.yaml
./install.sh -f custom.yaml --dry-run
```

Use `profile dump` to create an editable CLI configuration and `profiles.yaml` as a reference. The installer selects a base profile, merges `-f` files from left to right and applies `--set` overrides last. An explicit `--profile` overrides the profile name in a file. Previews redact secrets and cannot be applied directly.

## Combine components

Set `mode` independently for `nacos`, `zookeeper`, `prometheus`, `grafana` and `jaeger`. Choose `managed` to install the service, `existing` to reuse a backend or `disabled` to omit it. Bundled services run as single instances with ephemeral storage. Use them in isolated development or evaluation environments and keep their ports private. Production rejects `managed` for all five services.

Choose one command for a new installation.

```sh
# Full demo
./install.sh --profile demo --timeout 15m

# Low-resource development with ZooKeeper in place of Nacos
./install.sh -f platform-dev-zookeeper.yaml

# Add metrics and dashboards to the development setup and omit tracing
./install.sh -f platform-dev-zookeeper.yaml -f platform-observability.yaml --set jaeger.mode=disabled

# Production with Kubernetes discovery and custom sizing
./install.sh -f platform-production.yaml --set replicas=3,requests.cpu=500m,requests.memory=512Mi
```

The development file is equivalent to `--profile dev --set nacos.mode=disabled,zookeeper.mode=managed,source=zookeeper`. The production file explicitly disables Nacos. For metrics alone, add `--set prometheus.mode=managed` to `dev`. Bundled Grafana requires Prometheus or Jaeger as a data source.

With existing Istio, [prepare both namespaces and labels](../architecture/) first. A Helm-managed installation accepts the three bundled values files or `--set profile=demo`. The complete CLI dump contains installer-only fields. Pass only chart values to Helm.

```sh
helm upgrade --install dubbo-admin ./dubbo-admin-0.8.0.tgz -n dubbo-system \
  -f platform-dev-zookeeper.yaml -f platform-observability.yaml \
  --set jaeger.mode=disabled --wait --timeout 15m
```

## Discover managed xDS instances through ZooKeeper

On a new cluster, run `./install.sh -f platform-dev-zookeeper.yaml`. To include Nacos and observability components, use `./install.sh --profile demo --set source=zookeeper --timeout 15m` instead. Both commands select ZooKeeper as the default managed source. The plain `demo` profile keeps Kubernetes as the default.

| Goal | Settings |
| --- | --- |
| Opt in per service | Enable `zookeeper.xds=true`, keep `source=kubernetes` and label the provider Pod template `dubbo.apache.org/source: zookeeper` |
| Migrate from Kubernetes in stages | Label all versions of the service `dubbo.apache.org/source: dual-zookeeper`, then [compare and switch sources](../governance/) in Admin |
| Use managed xDS alone | Enable `zookeeper.xds`, set `zookeeper.traditional=false` and omit `zookeeper.secret` |
| Use ZooKeeper for the traditional catalog alone | Set `zookeeper.traditional=true` and `zookeeper.xds=false`, omit `zookeeper.xdsSecret` and select Kubernetes or an enabled Nacos registry as the default |

Bundled ZooKeeper enables both roles. External ZooKeeper defaults to the traditional catalog alone. Choose `source=zookeeper`, supply `zookeeper.xdsSecret` or enable `zookeeper.xds` explicitly to add managed registration. Both roles use the same endpoint.

Follow the [application guide](../applications/) to enable xDS in the SDK and leave the registry address unset. The agent creates an ephemeral node at `/dubbo-xds/<cluster>/<application-namespace>/<application>/<pod-uid>`. The controller checks Pod readiness, UID, IP, Triple port and SDK declarations before generating a ServiceEntry for Istio to distribute to consumers. Traditional instances under `/services` stay in their own catalog.

## Connect traditional ZooKeeper applications

For bundled ZooKeeper, set the Pod template label `dubbo.apache.org/managed: "false"` in `dubbo-apps`. Include ZooKeeper support in the Dubbo SDK and use these application settings.

```properties
dubbo.registry.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
dubbo.config-center.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
dubbo.metadata-report.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
```

Start the provider and consumer and make a call. In Admin, select `local / ZooKeeper (traditional)` and check the application, interface and instances. Save a condition route on a test service, reopen it and delete it. With `demo` you can also switch to the Nacos catalog. Each traditional registry stores its own rules.

## Configure application metadata automatically

`source` selects the instance source. `metadataCenter.mode` selects a shared metadata center for all managed applications. The following example uses Kubernetes Service discovery and ZooKeeper for interface mappings and application metadata.

```sh
./install.sh --profile demo --set source=kubernetes,metadataCenter.mode=zookeeper
```

| `metadataCenter.mode` | Selection |
| --- | --- |
| `auto` (default) | Choose ZooKeeper when `source=zookeeper`. Otherwise prefer enabled Nacos, then xDS-enabled ZooKeeper. With neither available, use direct reads. |
| `nacos` | Require Nacos and use `nacos.namespace`. The naming group `nacos.group` is independent of the `mapping` configuration group. |
| `zookeeper` | Require `zookeeper.xds=true`. Dubbo metadata paths are independent of ephemeral agent registrations. |
| `disabled` | Keep workload declarations and direct metadata reads. |

For authenticated registries create a dedicated Secret in the application namespace. Use `NACOS_USERNAME` and `NACOS_PASSWORD` for Nacos or `ZOOKEEPER_USERNAME` and `ZOOKEEPER_PASSWORD` for ZooKeeper. Grant access to the intended mapping and metadata records. Enrolled applications share this credential. Keep them in one trust domain and use a separate account from Admin, the controller and the agent.

```sh
kubectl -n dubbo-apps create secret generic sdk-metadata --from-env-file=metadata.env
```

Append `--set metadataCenter.secret=sdk-metadata` to your external registry installation command. Without an application Secret, `auto` uses direct reads for an authenticated backend and explicit backend selection fails validation. Roll out existing Deployments after changing centers or rotating credentials.

## Reuse external services in production

This example assumes existing Istio and ZooKeeper. [Create and label the namespaces](../architecture/). Store `ZOOKEEPER_USERNAME` and `ZOOKEEPER_PASSWORD` on separate `KEY=value` lines in a protected `zk.env` file. Give the digest user permission to read registrations and metadata and manage rules. Supply credentials to the applications separately.

If applications use separate identities, add `ZOOKEEPER_READER_DIGESTS` to `zk.env`. Use comma-separated ZooKeeper digest ACL IDs in `user:base64Digest` form supplied by the registry administrator. These grant read access to new rules. Keep application passwords out of this file. Without these IDs only the creating identity can read and write newly created authenticated rules. Manage ACLs on parent and existing nodes separately.

This example enables both roles. Prepare a separate protected `zk-xds.env` with only `ZOOKEEPER_USERNAME` and `ZOOKEEPER_PASSWORD` for a dedicated digest account. The controller and agent use matching Secrets with the same name in both namespaces. The application container needs no registry credentials. Enroll trusted workloads only, restrict network access and protect registry traffic in transit. On shared servers, provision `/dubbo-xds/<cluster>/<application-namespace>` and its parents first. Grant the account read, create and delete access in its own subtree. When rotating identities, update existing ACLs and both Secrets, then restart the controller and managed workloads.

```sh
kubectl -n dubbo-system create secret generic dubbo-zk --from-env-file=zk.env
for ns in dubbo-system dubbo-apps; do
  kubectl -n "$ns" create secret generic dubbo-zk-xds --from-env-file=zk-xds.env
done
```

Save the following as `external.yaml` and substitute your endpoints. Use one reachable `host:port` for ZooKeeper. Use HTTP(S) origins without credentials or paths for observability services.

```yaml
zookeeper:
  mode: existing
  address: zk.registry.svc:2181
  traditional: true
  secret: dubbo-zk
  xds: true
  xdsSecret: dubbo-zk-xds
source: zookeeper
prometheus:
  mode: existing
  url: http://prometheus.monitoring.svc:9090
grafana:
  mode: existing
  url: https://grafana.example.com
jaeger:
  mode: existing
  url: http://jaeger-query.monitoring.svc:16686
```

```sh
./install.sh -f platform-production.yaml -f external.yaml \
  --set existingNamespaces=true,istio.mode=existing --timeout 15m
```

The browser needs access to Grafana. Admin and Grafana must reach Prometheus. Grafana uses the Jaeger query endpoint. Configure OTLP export separately. Provision data sources, dashboards and embedding permissions on external Grafana. Plan storage, access controls, high availability and backups separately for external systems.

## Verify the installation

```sh
kubectl -n dubbo-system get deployments,services
kubectl -n dubbo-system get pdb
```

With `demo` expect seven ready Deployments, each at `1/1`. For production check the configured replica count and disruption budgets for Admin and the controller. Run `./dubbo-admin verify` for a live RPC on CLI installations. For Helm use the [sample applications](../../../reference/setup/install/). Then [check metrics and traces](../observability/). Keep the full configuration for upgrades. CLI upgrades cannot switch Nacos modes or add or remove bundled ZooKeeper. Plan a separate migration.
