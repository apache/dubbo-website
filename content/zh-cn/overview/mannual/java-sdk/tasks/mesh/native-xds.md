---
description: 配置 grpc-agent、Kubernetes Service 和 Dubbo 元数据，验证 Triple 服务发现
linkTitle: 原生 Istio xDS
title: 使用原生 xDS 接入 Istio
type: docs
weight: 1
---

[Dubbo 3.3.8 的可选模块 dubbo-xds](https://github.com/apache/dubbo/tree/3.3.8/dubbo-xds) 让 Java SDK 直接消费 Istio 下发的 xDS 资源。应用通过本机 `pilot-agent` 订阅控制面，业务请求由 SDK 直接发往工作负载。本文针对 Istio 1.31.1 的 `grpc-agent` 部署方式。使用前确认所选构建包含该模块，且控制面生成所需的 gRPC 资源。

## 先选接入方式

- **Triple** 支持发现、路由、超时、有限的一元重试、负载均衡、mTLS 和入站 ALLOW/DENY。托管入站端口只接收 HTTP/2。依赖通用代理过滤器、JWT 或 CUSTOM 鉴权的部署需单独评估。
- **Dubbo 二进制协议** 只用 xDS 发现地址，继续使用 Dubbo 的集群和负载均衡。需要 `dubbo-rpc-dubbo`。要求 xDS TLS 的二进制集群会被拒绝，不会降级为明文。
- 已经通过 Kubernetes DNS 直连 Service 的引用，不要同时开启 `mesh-enable`。这里使用应用级服务发现和逐实例 MetadataService V1。

## 准备工作负载

在应用原有 Dubbo 和 Triple 依赖之外，加入同版本模块。保持 gRPC 依赖与 Dubbo BOM 一致。

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-xds</artifactId>
  <version>${dubbo.version}</version>
</dependency>
```

在启用 Istio 注入的命名空间中，为提供者和消费者的 Deployment 增加 Pod 模板注解。

```yaml
spec:
  template:
    metadata:
      annotations:
        inject.istio.io/templates: grpc-agent
        proxy.istio.io/config: '{"holdApplicationUntilProxyStarts": true}'
```

检查注入后的 Pod 中有 agent、应用的 `GRPC_XDS_BOOTSTRAP` 环境变量和共享卷。应用通过 Linux epoll 访问本地 ADS Unix socket。agent 负责与 Istiod 认证和维护证书。保留 bootstrap 中的 Node 身份与 `GENERATOR=grpc`，应用无需 kubeconfig。

## 发布和调用订单服务

在 `shop` 命名空间创建名为 `orders` 的 Kubernetes Service，选择订单 Pod，设置 `name: grpc-triple`、`port: 7070` 和 `targetPort: 17070`。以下辅助类分别放到提供者和消费者中。提供者入口调用 `XdsExample.serve(OrderService.class, new OrderServiceImpl())`，消费者启动时调用一次 `XdsExample.connect(OrderService.class)`，通过返回引用的 `get()` 获取代理。使用业务项目自己的接口和实现。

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

此处 `7070` 是控制面中的 **Service 端口**，`17070` 是 EDS 返回的 **工作负载端口**。`orders-app` 与 Service 名称不同，因此显式设置 `xds.metadata.application`。`check=false` 允许应用先启动，开始接流量前仍需确认真实调用成功。引用可用短名和 `provider-namespace`，默认命名空间来自 bootstrap，`xds.cluster-domain` 默认 `cluster.local`。

## 独立元数据端口和跨服务路由

上例通过业务端口读取元数据。若另设元数据端口，必须由 Kubernetes Service 暴露并能生成对应的 LDS，提供者的 `metadataServicePort` 指向实际监听端口，引用的 `xds.metadata.service-port` 填 Service 端口。更换 `xds.metadata.protocol` 时必须指定该端口。每个业务端点需要在同一主机上唯一匹配健康的元数据端点，两个端口都要允许调用方访问。

若路由还会指向 payments，可将以下 JSON 字符串设置在注册中心或引用的 `xds.metadata.targets`。键使用**实际目标**的协议、Service 全名和业务 Service 端口。值为字符串，示例假设已另行暴露 7071 和 8081 两个元数据端口。相同目标按字段合并，引用优先。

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

## 在隔离环境验证

[可运行示例](https://github.com/apache/dubbo/tree/3.3.8/dubbo-test/xds/istio#native-dubbo-application-assembly) 使用独立的 echo 接口。以下命令从 Java 仓库根目录构建，在指定 Istio 测试集群创建 `dubbo-xds-native` 命名空间及测试资源。仅在专用环境执行，先确认同名空间未被占用。

```sh
mvn -P xds-native-test -pl dubbo-test/xds -am -Dmaven.test.skip=true package
python3 dubbo-test/xds/istio/native-smoke.py \
  --kubeconfig /path/to/kubeconfig --deploy \
  --bundle "$PWD/dubbo-test/xds/target" \
  --output "$PWD/native-smoke-report.json"
```

检查报告中 Triple 与二进制调用的结果。示例对 Triple 启用严格 mTLS，二进制端口单独配置为仅发现。部署脚本会向 Pod 上传测试包。按示例说明清理本次创建的资源。业务应用的排查步骤见[流量、恢复与运维](../xds-operations/)。
