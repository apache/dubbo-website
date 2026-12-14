---
title: "Install Dubbo Admin on Kubernetes"
linkTitle: "Install Dubbo Admin"
description: "Install Admin, the Dubbo controller, Istio and Nacos in one command and verify discovery with a Triple RPC."
type: docs
weight: 50
---

On a new cluster, run `./install.sh` from the extracted release. It installs the console, Dubbo controller, Istio and standalone Nacos, then starts temporary applications to verify registration, discovery and a real RPC. If you already run Istio, you can also [install with Helm](../../../mannual/control-plane/architecture/).

## Prerequisites

- Use `kubectl` with access to your cluster. The installer needs permissions for namespaces, CRDs, cluster RBAC, admission webhooks and Pod port forwarding. Allow the API server to reach the webhooks.
- On Linux or macOS, install Bash, `tar` and either `sha256sum` or `shasum`. The CLI includes the Istio charts and works without Helm or `istioctl`.
- Reserve three new namespaces, `dubbo-system`, `dubbo-apps` and `istio-system`. Dedicate the application namespace to enrolled workloads. Nodes must be able to pull the images in `IMAGES`.
- Bundled Nacos uses ephemeral storage. Use it for trials on isolated clusters that enforce NetworkPolicy. For long-running services, [use external Nacos or Kubernetes discovery alone](../../../mannual/control-plane/architecture/).

```sh
kubectl config current-context
kubectl get nodes -L kubernetes.io/arch
```

## Download and verify the release

Download `dubbo-platform-*.tar.gz` and its matching `.tar.gz.sha256` file from [Dubbo Admin releases](https://github.com/apache/dubbo-admin/releases) into the same directory. The first OS and architecture pair describes the machine running the installer. The final `linux-<arch>` describes your cluster nodes.

This example uses 0.8.0, an Apple silicon Mac and Linux AMD64 nodes. Replace `darwin-arm64` with `linux-amd64` for an AMD64 Linux workstation. Match the version and architectures to your download.

```sh
VERSION=0.8.0
BUNDLE=dubbo-platform-${VERSION}-darwin-arm64-linux-amd64
shasum -a 256 -c "$BUNDLE.tar.gz.sha256"
tar -xzf "$BUNDLE.tar.gz"
cd "$BUNDLE"
```

Extract only after the checksum reports `OK`. Linux users can also run `sha256sum -c "$BUNDLE.tar.gz.sha256"`. Keep the directory intact. The installer reads the bundled Istio charts and `VERSIONS` identifies the matching Java SDK.

## Choose one installation

For a first installation run the following command. The script verifies the files and forwards your arguments to `dubbo-admin install`. On success, the installer prints the command to access the console.

```sh
./install.sh --timeout 15m
```

To customize the first install, **pick one** command below. Each uses your current Kubernetes context.

| Goal | Command |
| --- | --- |
| Default to Kubernetes discovery and include Nacos | `./install.sh --timeout 15m` |
| Use Kubernetes discovery alone and omit Nacos | `./install.sh --profile kubernetes --timeout 15m` |
| Default to managed discovery through bundled Nacos | `./install.sh --set source=nacos --timeout 15m` |
| Reuse existing Istio with Kubernetes discovery only | `./install.sh --profile kubernetes --set istio.mode=existing --timeout 15m` |
| Minimal Kubernetes development setup | `./install.sh --profile minimal` |
| Develop with ZooKeeper as the default xDS source and traditional registry | `./install.sh -f platform-dev-zookeeper.yaml` |
| Keep all demo components and default to ZooKeeper for managed discovery | `./install.sh --profile demo --set source=zookeeper --timeout 15m` |
| Try both registries, Prometheus, Grafana and Jaeger | `./install.sh --profile demo --timeout 15m` |
| Production settings with Kubernetes discovery | `./install.sh -f platform-production.yaml --timeout 15m` |

Run `./dubbo-admin profile list` to compare replicas, resource requests and components. See [Profiles and components](../../../mannual/control-plane/profiles/) to combine settings or reuse ZooKeeper and monitoring services. Bundled registries and observability services use ephemeral storage for isolated trials.

Append `--dry-run` to preview a redacted plan before installation. The preview omits credentials and cannot be applied with `kubectl apply`. Check the context first or pass `--kubeconfig` and `--context` to the CLI. Point subsequent `kubectl` commands at the same cluster.

## Verify the installation

```sh
./dubbo-admin status
kubectl -n dubbo-system get deployments,pods
./dubbo-admin verify --startup all --timeout 30m
```

On a default installation, `dubbo-admin`, `dubbo-controller` and `dubbo-nacos` should reach their desired ready replica counts. Installation checks consumer-first startup. The full verification also checks provider-first startup and mutual references. It verifies actual Triple calls and the Admin catalog, then removes its temporary applications. The catalog may be empty afterwards.

With `platform-dev-zookeeper.yaml`, check that `dubbo-zookeeper` is ready. The CLI verifies Kubernetes and ZooKeeper separately and includes Nacos when enabled. After deploying the sample below, open `inventory` in **Traffic Management → xDS services** and check ZooKeeper membership and successful calls from `order`.

The default installation discovers instances through Kubernetes Services and injects the bundled Nacos metadata center. `verify` checks business receipts, the provider revision and the source of the consumer's metadata read. With `kubernetes` or `minimal` and no metadata center, expect `metadataCenter=disabled` and a direct read from the provider. See [Profiles and components](../../../mannual/control-plane/profiles/).

## Sign in

Keep this port forward running in one terminal.

```sh
kubectl -n dubbo-system port-forward svc/dubbo-admin 8888:8888
```

Read the generated password in a second terminal. Keep the output out of shared logs and tickets.

```sh
kubectl -n dubbo-system get secret dubbo-admin-config \
  -o go-template='{{index .data "password" | base64decode}}{{"\n"}}'
```

Open [http://127.0.0.1:8888/admin/](http://127.0.0.1:8888/admin/) and sign in as `admin`.

## Run the sample services

Check that `dubbo-apps` has no applications or service accounts with the sample names. The sample generates a small stream of real requests so you can observe route changes.

```sh
kubectl -n dubbo-apps create -f platform-demo.yaml
./verify-demo.sh
```

A line such as `Verified reservations for demo = 50` or a higher count confirms that `order` received correct replies from `inventory`. Open `inventory` in **Traffic Management → xDS services**, check `v1`, `v2` and caller `order`, then [publish and roll back a traffic policy](../../../mannual/control-plane/governance/).

Remove the sample you created from the same directory when finished.

```sh
kubectl -n dubbo-apps delete -f platform-demo.yaml
```

Next, [onboard your own applications](../../../mannual/control-plane/applications/) or [diagnose, back up and uninstall](../../../mannual/control-plane/documentation/).
