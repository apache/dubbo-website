---
title: "让 Dubbo Java 应用自动注册与发现"
linkTitle: "接入应用"
description: "为 Java SDK 添加 xDS 依赖，把提供者和消费者部署到托管命名空间，选择 Kubernetes、Nacos 或 ZooKeeper。"
type: docs
weight: 2
no_list: true
---

假设 `inventory` 提供库存接口，`order` 引用它。两端仍使用普通 Dubbo 服务导出和引用。先完成[安装与验证](../../../reference/setup/install/)。如果已部署发布包中的示例，先删除示例，避免与下面的同名资源冲突。

## 1. 准备提供者和消费者

在提供者和消费者已有的 Dubbo 运行时中分别添加 `dubbo-xds`。将 `dubbo.version` 设为发布包 `VERSIONS` 中 `sdk` 行记录的 **Dubbo Java 版本**，并统一其他 Dubbo 依赖的版本。确保最终容器带上运行时依赖，包括 `grpc-netty-shaded` 和匹配 Linux 架构的 epoll 传输实现。

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-xds</artifactId>
  <version>${dubbo.version}</version>
</dependency>
```

使用 JDK 17 或更高版本。使用模块化依赖时，请同时保留应用运行所需的 `dubbo-config-api` 和 `dubbo-rpc-dubbo`。

### 选择可选的元数据依赖

根据安装时选定的**元数据中心**，在提供者和消费者中按需添加下表中的运行时依赖。版本与 `dubbo-xds` 一致，打包时保留传递引入的客户端库。`dubbo-agent` 负责托管实例注册，SDK 复用 Dubbo 的元数据上报和接口映射能力。

| 元数据读取方式 | 额外依赖 |
| --- | --- |
| 直接向提供者查询 MetadataService V1 | 无 |
| Nacos | `org.apache.dubbo:dubbo-metadata-report-nacos` |
| ZooKeeper | `org.apache.dubbo:dubbo-metadata-report-zookeeper` |

例如，使用 Kubernetes Service 发现实例、用 Nacos 保存元数据时，添加下面这一项即可。仅通过 agent 将实例注册到 Nacos 或 ZooKeeper 的应用可以省略这项依赖。

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-metadata-report-nacos</artifactId>
  <version>${dubbo.version}</version>
  <scope>runtime</scope>
</dependency>
```

自动模式下缺少相应的适配器或客户端时，SDK 仍通过 xDS 发现地址，并直接向提供者查询元数据。显式启用 `dubbo.xds.managed.metadata-center=true` 时，缺少所需依赖会导致启动失败。

### 应用配置

下面的 Deployment 使用默认的 Triple 端口 50051，SDK 从 `app` 标签取得应用名。两端只需正常导出和引用服务，**可以省略整段 Dubbo 配置**。双方的接口全名、Dubbo 分组、接口版本和协议应一致。

如需显式配置，提供者可以使用以下设置，消费者将 `dubbo.application.name` 改成 `order`。

```properties
dubbo.application.name=inventory
dubbo.protocol.name=tri
dubbo.protocol.port=50051
```

托管模式使用单一 Triple 协议、固定端口和同端口的 MetadataService V1。移除应用配置、环境变量和启动参数中显式设置的注册中心和直连 URL。无需手工设置 xDS 目标、引导文件或凭据。已有应用要保留自主注册时，见下文的传统接入方式。

SDK 保留应用已有名称。未配置名称时，优先使用 Pod 模板注解 `dubbo.apache.org/application`，其次使用逻辑 Service 名。Webhook 按顺序检查 `dubbo.apache.org/service`、`app.kubernetes.io/name`、`app` 标签，均未设置时使用 Deployment 名作为 Service 名。若设置了应用名注解，SDK 上报的名称必须与它一致。

托管命名空间的准入 Webhook 会注入元数据中心地址、Nacos 命名空间和已授权的凭据引用。应用无需配置 `dubbo.metadata-report.address`、接口与应用映射或 revision。保留现有元数据配置时，SDK 不会把注入的账号用于自定义地址。要使用已有的单个 Nacos 或 ZooKeeper 元数据中心，显式设置 `dubbo.xds.managed.metadata-center=true`。设为 `false` 可关闭托管元数据上报与映射订阅，仍可点对点获取元数据。

## 2. 部署提供者

将以下清单保存为 `inventory.yaml`，把镜像替换为你自己的提供者镜像。一个 Deployment 运行一个 Dubbo 应用。示例使用 `app` 作为不同发布版本共用的服务名。不同发布版本共用同一个 ServiceAccount，用 Pod 的 `version` 标签区分。该标签用于分流，与 Dubbo 接口版本可以不同。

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

应用容器之外应看到 `dubbo-agent` 和 `istio-proxy`。多个业务容器共用 Pod 时，在 `spec.template.metadata.annotations` 中设置 `dubbo.apache.org/container: inventory`，指向运行 SDK 的容器。注入发生在创建或更新 Deployment 时，单独给正在运行的 Pod 打标签不会执行注入。

## 3. 部署消费者并发起调用

为 `order` 创建独立的 ServiceAccount 和 Deployment，把示例中的 `inventory` 换成 `order`，使用消费者镜像。在应用中引用提供者导出的接口，通过自己的业务入口发起一次调用。控制台的[接口绑定](../search/)应显示 `order` 已解析到 `inventory`。消费者可以先启动，提供者就绪后再验证业务调用。应用的启动探针应允许依赖服务稍后上线。

例如，应用 `trade-orders` 暴露库存接口，Kubernetes Service 名是 `inventory`。在提供者的 `spec.template.metadata` 下设置标签 `dubbo.apache.org/service: inventory` 和注解 `dubbo.apache.org/application: trade-orders`。消费者只引用库存接口。Controller 解析到 `tri://inventory.dubbo-apps.svc.cluster.local:50051`，实际连接地址和工作负载端口由 xDS 下发。多个应用提供同一接口且无法唯一确定时，在 Admin 的[接口绑定](../search/)中选择目标。

## 4. 为应用选择发现来源

以下设置放在 `spec.template.metadata.labels`。省略 `dubbo.apache.org/source` 时使用安装时的 `source`。首次部署时选好来源，变更来源时使用原始、未注入的模板重新部署。

| 场景 | 标签 | 发现与治理方式 |
| --- | --- | --- |
| Kubernetes Service | `dubbo.apache.org/source: kubernetes` | Controller 维护服务及端点，SDK 订阅 xDS |
| 托管 Nacos | `dubbo.apache.org/source: nacos` | Agent 注册到托管分组，Controller 从 Nacos 汇总实例，SDK 仍走 xDS |
| 托管 ZooKeeper | `dubbo.apache.org/source: zookeeper` | Agent 维护临时节点，Controller 校验实例，SDK 通过 xDS 发现服务 |
| Kubernetes 与 Nacos 双注册 | `dubbo.apache.org/source: dual` | 从 Kubernetes 开始，在控制台[切换来源](../governance/) |
| Kubernetes 与 ZooKeeper 双注册 | `dubbo.apache.org/source: dual-zookeeper` | 从 Kubernetes 开始，核对临时节点后[切换来源](../governance/) |
| 传统 Nacos | `dubbo.apache.org/managed: "false"` | 不注入托管代理，应用保留自己的 Nacos 注册和治理配置 |
| 传统 ZooKeeper | `dubbo.apache.org/managed: "false"` | 应用直接使用 ZooKeeper 注册与配置。参阅[接入示例](../profiles/)。 |

使用 `zookeeper` 或 `dual-zookeeper` 时，先[启用 ZooKeeper 托管注册](../profiles/)。将上例提供者 Pod 模板中的 `dubbo.apache.org/source: kubernetes` 替换成所选标签。若安装时已指定 `source=zookeeper`，可直接省略来源标签。保持所有版本的来源一致。消费者仍按接口引用服务，无需增加 ZooKeeper 客户端依赖或配置注册中心地址。

使用 `nacos` 或 `dual` 需要安装时启用 Nacos。传统应用也可以留在原命名空间。连接内置 Nacos 时，传统应用使用 `nacos://dubbo-nacos.dubbo-system.svc:8848` 和 `DEFAULT_GROUP`，需满足网络策略。托管实例要求双向 TLS，请保持托管分组 `DUBBO_XDS` 与传统分组隔离。
