---
title: "Register and discover Dubbo Java applications automatically"
linkTitle: "Onboard applications"
description: "Add xDS to the Java SDK, deploy a provider and consumer, and choose Kubernetes, Nacos or ZooKeeper discovery."
type: docs
weight: 2
no_list: true
---

Suppose `inventory` exports a stock service and `order` calls it. Both sides use normal Dubbo exports and references. [Install and verify Admin](../../../reference/setup/install/) first. Remove the packaged demo before using the same resource names below.

## 1. Prepare the provider and consumer

Add `dubbo-xds` to the existing Dubbo runtime on both sides. Set `dubbo.version` to the **Dubbo Java version** in the `sdk` line of the bundled `VERSIONS` file. Use that version across Dubbo dependencies. Package all runtime dependencies, including `grpc-netty-shaded` and its Linux epoll transport for the node architecture.

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-xds</artifactId>
  <version>${dubbo.version}</version>
</dependency>
```

Use JDK 17 or later. If you assemble the runtime from individual modules, keep `dubbo-config-api` and `dubbo-rpc-dubbo` as well.

### Choose an optional metadata dependency

Choose the runtime dependency for the **metadata center** selected at installation. Use the same version as `dubbo-xds` on both sides and package the transitive client libraries. The Pod agent registers managed instances. The SDK reuses Dubbo's metadata reporting and service mapping APIs.

| Metadata source | Additional dependency |
| --- | --- |
| Direct MetadataService V1 lookup on the provider | None |
| Nacos | `org.apache.dubbo:dubbo-metadata-report-nacos` |
| ZooKeeper | `org.apache.dubbo:dubbo-metadata-report-zookeeper` |

For example, add the following dependency when Kubernetes Services supply instances and Nacos stores metadata. You can omit it when only the agent uses Nacos or ZooKeeper for registration.

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-metadata-report-nacos</artifactId>
  <version>${dubbo.version}</version>
  <scope>runtime</scope>
</dependency>
```

If the adapter or client is missing in automatic mode, the SDK still discovers addresses over xDS and reads metadata directly from the provider. Explicitly requiring a metadata center with `dubbo.xds.managed.metadata-center=true` makes startup fail when a required dependency is missing.

### Application configuration

The Deployments below use the default Triple port 50051 and supply the application name via the `app` label. **You can omit the entire configuration block** and use ordinary Dubbo exports and references. Match the fully qualified interface name, Dubbo group, interface version and protocol on both sides.

If you prefer explicit settings, use the following values for the provider and change `dubbo.application.name` to `order` for the consumer.

```properties
dubbo.application.name=inventory
dubbo.protocol.name=tri
dubbo.protocol.port=50051
```

Managed applications use one Triple protocol on a fixed port with MetadataService V1 on that port. Remove explicit registry and direct URLs from configuration files, environment variables and startup arguments. The injected components supply xDS targets, bootstrap and credentials. See the traditional mode below if you need to keep application-managed registration.

The SDK preserves any existing application name. Otherwise it uses the Pod template annotation `dubbo.apache.org/application` or the logical Service name. The webhook checks the labels `dubbo.apache.org/service`, `app.kubernetes.io/name` and `app` in that order, then uses the Deployment name. If you set the application annotation, the SDK must report the same name.

The admission webhook injects the selected metadata address, Nacos namespace and authorized Secret references. Leave `dubbo.metadata-report.address`, interface mappings and revisions unset. The SDK keeps injected credentials separate from application-defined addresses. To reuse a single explicit Nacos or ZooKeeper report, set `dubbo.xds.managed.metadata-center=true`. Set it to `false` to skip managed metadata reporting and mapping subscriptions while retaining direct discovery.

## 2. Deploy the provider

Save this manifest as `inventory.yaml` and substitute your provider image. Run one Dubbo application per Deployment. The example uses `app` as the shared Service name across releases. Share one service account across releases of the same application. The Pod `version` label identifies a traffic target and can differ from the Dubbo interface version.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: inventory
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inventory-v1
spec:
  replicas: 1
  selector:
    matchLabels: {app: inventory, version: v1}
  template:
    metadata:
      labels:
        app: inventory
        version: v1
        dubbo.apache.org/source: kubernetes
    spec:
      serviceAccountName: inventory
      containers:
        - name: inventory
          image: registry.example.org/shop/inventory:v1
          ports:
            - name: tri
              containerPort: 50051
```

```sh
kubectl -n dubbo-apps apply -f inventory.yaml
kubectl -n dubbo-apps rollout status deployment/inventory-v1 --timeout=5m
kubectl -n dubbo-apps get pods -l app=inventory \
  -o custom-columns='POD:.metadata.name,CONTAINERS:.spec.containers[*].name'
kubectl -n dubbo-apps get dubboworkloads,dubbobindings
```

Look for `dubbo-agent` and `istio-proxy` alongside the application container. For multiple application containers, set `dubbo.apache.org/container: inventory` under `spec.template.metadata.annotations` to select the SDK container. Injection runs when you create or update a Deployment. Relabeling a live Pod alone will not trigger injection.

## 3. Deploy the consumer and make a call

Create a separate service account and Deployment for `order`. Replace `inventory` with `order` in the example and use the consumer image. Reference the exported interface in your application and trigger a request through your business endpoint. Check that the [interface binding](../search/) resolves `order` to `inventory`. Consumers can start first. Allow dependencies to become available later in your startup probes, then verify the business call.

For example, the Dubbo application `trade-orders` can expose the inventory interface under a Kubernetes Service named `inventory`. Under the provider’s `spec.template.metadata`, set label `dubbo.apache.org/service: inventory` and annotation `dubbo.apache.org/application: trade-orders`. The consumer references the interface. The controller resolves `tri://inventory.dubbo-apps.svc.cluster.local:50051` and xDS supplies the actual endpoint and workload port. Resolve remaining ambiguities in [interface bindings](../search/).

## 4. Choose discovery per application

Set these labels in `spec.template.metadata.labels`. Omitting `dubbo.apache.org/source` uses the installation default. Pick a source at deployment time. To change it, redeploy from a fresh, uninjected template.

| Scenario | Label | Discovery and governance |
| --- | --- | --- |
| Kubernetes Service | `dubbo.apache.org/source: kubernetes` | The controller manages services and endpoints. The SDK subscribes to xDS. |
| Managed Nacos | `dubbo.apache.org/source: nacos` | The agent registers in the managed group. The controller collects Nacos instances and the SDK uses xDS. |
| Managed ZooKeeper | `dubbo.apache.org/source: zookeeper` | The agent maintains ephemeral nodes. The controller checks instances and the SDK uses xDS. |
| Kubernetes and Nacos | `dubbo.apache.org/source: dual` | Start on Kubernetes and [switch sources in Admin](../governance/). |
| Kubernetes and ZooKeeper | `dubbo.apache.org/source: dual-zookeeper` | Start on Kubernetes, compare registrations and [switch sources in Admin](../governance/). |
| Traditional Nacos | `dubbo.apache.org/managed: "false"` | Skip managed injection and keep the application's Nacos registration and governance settings. |
| Traditional ZooKeeper | `dubbo.apache.org/managed: "false"` | Use ZooKeeper for registration and configuration. See the [application example](../profiles/). |

For `zookeeper` or `dual-zookeeper`, [enable managed ZooKeeper registration](../profiles/) first. Replace `dubbo.apache.org/source: kubernetes` in the provider Pod template above with the selected label. Omit the label to inherit an installation default of `source=zookeeper`. Keep all versions on the same source. Consumers still reference the interface and need no ZooKeeper client dependency or registry address.

Enable Nacos at installation for `nacos` or `dual`. Traditional applications may stay in their original namespace. For bundled Nacos use `nacos://dubbo-nacos.dubbo-system.svc:8848` and `DEFAULT_GROUP` where network policy permits. Managed instances require mutual TLS. Keep `DUBBO_XDS` separate from the traditional group.
