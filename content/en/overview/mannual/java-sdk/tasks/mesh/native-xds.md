---
description: Configure grpc-agent, Kubernetes Services and Dubbo metadata, then verify Triple discovery
linkTitle: Native Istio xDS
title: Connect to Istio with native xDS
type: docs
weight: 1
---

The [optional dubbo-xds module on the 3.3 development branch](https://github.com/apache/dubbo/tree/3.3/dubbo-xds) lets the Java SDK consume Istio resources. The SDK subscribes through the local `pilot-agent` and sends business calls directly to workloads. This guide targets the Istio 1.31.1 `grpc-agent` deployment. Check that your build includes the module and that your control plane generates the required gRPC resources.

## Choose the integration

- **Triple** supports discovery, routing, deadlines, bounded unary retries, balancing, mTLS and inbound ALLOW/DENY. Managed inbound ports accept HTTP/2 only. Evaluate dependencies on general proxy filters, JWT or CUSTOM authorization separately.
- **Binary Dubbo** uses xDS for discovery only and retains Dubbo clustering and balancing. Include `dubbo-rpc-dubbo`. A binary cluster requiring xDS TLS is rejected without plaintext fallback.
- Leave DNS-based direct Service mode (`mesh-enable`) off for these references. Native xDS uses application discovery and per-instance MetadataService V1.

## Prepare workloads

Add this module alongside the existing Dubbo and Triple dependencies at the same version. Align gRPC dependencies with the Dubbo BOM.

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-xds</artifactId>
  <version>${dubbo.version}</version>
</dependency>
```

Enable Istio injection in the namespace. Add these Pod template annotations to the provider and consumer Deployments.

```yaml
spec:
  template:
    metadata:
      annotations:
        inject.istio.io/templates: grpc-agent
        proxy.istio.io/config: '{"holdApplicationUntilProxyStarts": true}'
```

Inspect the injected Pods for the agent, the application environment variable `GRPC_XDS_BOOTSTRAP` and shared volumes. The application needs Linux epoll to access the local ADS Unix socket. The agent authenticates to Istiod and maintains certificate files. Preserve the bootstrap Node identity and `GENERATOR=grpc`. The application needs no kubeconfig.

## Publish and call the orders service

Create a Kubernetes Service called `orders` in namespace `shop`. Select the order Pods and configure `name: grpc-triple`, `port: 7070` and `targetPort: 17070`. Use this helper in the two applications. Start the provider with `XdsExample.serve(OrderService.class, new OrderServiceImpl())`. Call `XdsExample.connect(OrderService.class)` once at consumer startup and use `get()` on the returned reference for the proxy. Substitute your own interface and implementation.

```java
import java.util.HashMap;
import java.util.Map;
import org.apache.dubbo.config.ApplicationConfig;
import org.apache.dubbo.config.ProtocolConfig;
import org.apache.dubbo.config.ReferenceConfig;
import org.apache.dubbo.config.RegistryConfig;
import org.apache.dubbo.config.ServiceConfig;
import org.apache.dubbo.config.bootstrap.DubboBootstrap;

class XdsExample {
    static RegistryConfig registry() {
        RegistryConfig config = new RegistryConfig("xds://localhost");
        config.setRegisterMode("instance");
        config.setUseAsConfigCenter(false);
        config.setUseAsMetadataCenter(false);
        Map<String, String> params = new HashMap<>();
        params.put("registry-type", "service");
        params.put("file-cache", "false");
        config.setParameters(params);
        return config;
    }

    static <T> void serve(Class<T> api, T implementation) {
        ApplicationConfig app = new ApplicationConfig("orders-app");
        app.setOnlyUseMetadataV2(false);
        app.setMetadataServiceProtocol("tri");
        app.setMetadataServicePort(17070);
        ServiceConfig<T> service = new ServiceConfig<>();
        service.setInterface(api);
        service.setRef(implementation);
        DubboBootstrap bootstrap = DubboBootstrap.newInstance()
                .application(app).registry(registry())
                .protocol(new ProtocolConfig("tri", 17070)).service(service);
        bootstrap.start();
        bootstrap.await();
    }

    static <T> ReferenceConfig<T> connect(Class<T> api) {
        ReferenceConfig<T> ref = new ReferenceConfig<>();
        ref.setInterface(api);
        ref.setProtocol("tri");
        ref.setProvidedBy("orders.shop.svc.cluster.local");
        Map<String, String> params = new HashMap<>();
        params.put("provider-port", "7070");
        params.put("xds.metadata.application", "orders-app");
        ref.setParameters(params);
        ref.setCheck(false);
        DubboBootstrap.newInstance().application(new ApplicationConfig("checkout"))
                .registry(registry()).reference(ref).start();
        return ref;
    }
}
```

Here `7070` is the **Service port** used by the control plane. EDS returns the **workload port** `17070`. Set `xds.metadata.application` because `orders-app` differs from the Service name. With `check=false` startup can precede availability. Verify a real call before accepting traffic. Short names can use `provider-namespace`. The namespace defaults to the bootstrap value and `xds.cluster-domain` defaults to `cluster.local`.

## Separate metadata ports and cross-Service routes

The example reads metadata on the business port. A separate metadata port must be exposed by a Kubernetes Service with a corresponding LDS listener. Set the provider's `metadataServicePort` to the listening port and the reference's `xds.metadata.service-port` to the Service port. Changing `xds.metadata.protocol` requires the latter. Each business endpoint must match exactly one healthy metadata endpoint on the same host. Allow the caller on both ports.

For routes that can also select payments, supply the following JSON string as `xds.metadata.targets` on the registry or reference. Keys use the **actual destination** protocol, Service FQDN and business Service port. Values are strings. This example assumes separate metadata Service ports 7071 and 8081. Entries merge by field with reference settings taking precedence.

```json
{
  "tri://orders.shop.svc.cluster.local:7070": {
    "application": "orders-app", "service-port": "7071", "protocol": "tri"
  },
  "tri://payments.shop.svc.cluster.local:8080": {
    "application": "payments-app", "service-port": "8081"
  }
}
```

## Verify in isolation

The [runnable example](https://github.com/apache/dubbo/tree/3.3/dubbo-test/xds/istio#native-dubbo-application-assembly) has its own echo service. These commands build from the Java repository root and create the `dubbo-xds-native` namespace and fixtures on the selected Istio test cluster. Use a dedicated environment and check for existing resources first.

```sh
mvn -P xds-native-test -pl dubbo-test/xds -am -Dmaven.test.skip=true package
python3 dubbo-test/xds/istio/native-smoke.py \
  --kubeconfig /path/to/kubeconfig --deploy \
  --bundle "$PWD/dubbo-test/xds/target" \
  --output "$PWD/native-smoke-report.json"
```

Check both Triple and binary calls in the report. The example uses strict mTLS on Triple and a separate discovery-only binary port. The script uploads a test bundle to the Pods. Clean up only resources created by this run. Continue with [traffic, recovery and operations](../xds-operations/).
