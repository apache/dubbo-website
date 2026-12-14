---
description: "Deploy Dubbo applications to Kubernetes environments, using Nacos or Zookeeper as the registry."
linkTitle: Kubernetes
title: Deploying Dubbo Applications to Kubernetes Environments
type: docs
weight: 2

---
This model is not much different from traditional non-Kubernetes deployments. As shown in the picture below, Nacos or Zookeeper is still used as the registry, but Kubernetes is used as the underlying platform for application lifecycle scheduling.

<img src="/imgs/v3/manual/java/tutorial/kubernetes/kubernetes.png" style="max-width:650px;height:auto;" />

## Choose a registration mode

For managed discovery, [install Dubbo Admin](/en/overview/reference/setup/install/) and [onboard the applications](/en/overview/mannual/control-plane/applications/). A Pod template label of `dubbo.apache.org/source: nacos` selects Nacos while the managed SDK still uses xDS for discovery.

This page covers traditional registration. Applications retain their registry configuration and routing rules. Use an existing Nacos server or the standalone instance bundled with Admin in an isolated trial environment.

## Deploy traditional applications

1. Set the same registry address, namespace and group on providers and consumers. With default bundled Nacos use `dubbo.registry.address=nacos://dubbo-nacos.dubbo-system.svc:8848` and the traditional group `DEFAULT_GROUP`. Keep traditional instances out of the managed group `DUBBO_XDS`.
2. Build application images and update their Deployments. Use an unenrolled namespace or the Pod template label below in the enrolled namespace. To reach bundled Nacos under its network policy, use the default `dubbo-apps` namespace with this label.
3. Verify connectivity to the registry and provider. Check instances in the [traditional Nacos catalog](/en/overview/mannual/control-plane/search/) in Admin and make a real request through your application.

```yaml
spec:
  template:
    metadata:
      labels:
        dubbo.apache.org/managed: "false"
```

## Graceful startup and shutdown

Register a new instance after initialization. On shutdown, withdraw it from the registry and allow in-flight requests to finish. Size `terminationGracePeriodSeconds` to cover deregistration, traffic convergence and Dubbo shutdown. Use readiness probes to control Kubernetes traffic and check the registry membership separately.
