---
title: "按环境和组件安装 Dubbo Admin"
linkTitle: "安装 Profile 与组件"
description: "选择开发、演示或生产配置，组合 Nacos、ZooKeeper、Prometheus、Grafana 和 Jaeger。"
type: docs
weight: 1
no_list: true
---

从[一键安装](../../../reference/setup/install/)下载并解压发行包。在同一个集群中，开发者可以只安装所需的组件，运维人员也可以复用已有的注册中心和监控平台。先选一套环境默认值，再调整组件和容量。以下命令均在解压目录执行。

## 选择单集群配置

| Profile | 副本数 | 每个 Pod 的 CPU / 内存请求 | 默认组件和用途 |
| --- | ---: | --- | --- |
| `minimal` | 1 | 50m / 96Mi | 用最少的组件开发 Kubernetes Service 应用 |
| `dev` | 1 | 50m / 96Mi | 快速开发，带单机 Nacos |
| `default` | 1 | 100m / 128Mi | 不指定 Profile 时的配置，带单机 Nacos |
| `kubernetes` | 1 | 100m / 128Mi | 只用 Kubernetes 发现托管服务，禁用 Nacos |
| `demo` | 1 | 100m / 128Mi | 同时试用 Nacos、ZooKeeper、Prometheus、Grafana 和 Jaeger |
| `production` | 2 | 250m / 256Mi | 提供外部 Nacos 地址和凭据，或明确禁用 Nacos |

表中资源请求适用于 Admin 和 Controller 的每个副本，不能作为整个集群的容量估算。CLI 默认同时安装 Istio。生产配置至少两个副本，使用 PodDisruptionBudget 和跨节点分布策略。自行安装的 Istio 需要单独配置可用性。

```sh
./dubbo-admin profile list
./dubbo-admin profile diff dev production
./dubbo-admin profile dump dev > custom.yaml
./install.sh -f custom.yaml --dry-run
```

`profile dump` 输出完整的 CLI 配置，可编辑后再用 `-f` 加载。包内 `profiles.yaml` 用来查阅默认值。安装器先选择 Profile，再按从左到右的顺序合并多个 `-f` 文件，最后应用 `--set`。显式指定的 `--profile` 优先于文件中的 `profile`。预览会隐藏密钥，不能用作部署清单。

## 组合组件

`nacos`、`zookeeper`、`prometheus`、`grafana`、`jaeger` 分别配置 `mode`。`managed` 随安装包部署，`existing` 连接外部服务，`disabled` 关闭。内置组件为临时单实例，重建 Pod 可能丢失数据。仅用于实施网络隔离的开发或演示环境，避免向公网开放端口。生产配置会拒绝这五个组件的 `managed` 模式。

首次安装时，从下面的命令中选择一条。

```sh
# 完整演示
./install.sh --profile demo --timeout 15m

# 低资源开发环境，使用 ZooKeeper 代替 Nacos
./install.sh -f platform-dev-zookeeper.yaml

# 在上述开发配置上增加指标和看板，关闭链路追踪
./install.sh -f platform-dev-zookeeper.yaml -f platform-observability.yaml --set jaeger.mode=disabled

# 只用 Kubernetes 的生产环境，调整副本数和资源请求
./install.sh -f platform-production.yaml --set replicas=3,requests.cpu=500m,requests.memory=512Mi
```

`platform-dev-zookeeper.yaml` 等效于 `--profile dev --set nacos.mode=disabled,zookeeper.mode=managed,source=zookeeper`。`platform-production.yaml` 已明确关闭 Nacos。只需指标服务时，在 `dev` 上指定 `--set prometheus.mode=managed`。启用内置 Grafana 至少要有 Prometheus 或 Jaeger 作为数据源。

已有 Istio 时，先按[安装选项](../architecture/)准备命名空间和标签。如果选择 Helm 管理安装，可复用上述三个组件配置文件。用 `--set profile=demo` 选择演示配置。CLI 导出的完整配置包含专属参数，不能直接作为 Helm values。

```sh
helm upgrade --install dubbo-admin ./dubbo-admin-0.8.0.tgz -n dubbo-system \
  -f platform-dev-zookeeper.yaml -f platform-observability.yaml \
  --set jaeger.mode=disabled --wait --timeout 15m
```

## 用 ZooKeeper 发现托管 xDS 实例

在新集群中运行 `./install.sh -f platform-dev-zookeeper.yaml`。如需同时启用 Nacos 和可观测组件，改用 `./install.sh --profile demo --set source=zookeeper --timeout 15m`。两种方式都将 ZooKeeper 设为托管应用的默认实例来源。单独使用 `demo` 时，默认来源仍为 Kubernetes。

| 需求 | 配置 |
| --- | --- |
| 仅由部分服务使用 ZooKeeper | 启用 `zookeeper.xds=true`，默认保留 `source=kubernetes`，在提供者的 Pod 模板上设置 `dubbo.apache.org/source: zookeeper` |
| 逐步从 Kubernetes 迁移到 ZooKeeper | 为同一服务的所有版本设置 `dubbo.apache.org/source: dual-zookeeper`，在 Admin [核对并切换来源](../governance/) |
| 只用托管 xDS | 开启 `zookeeper.xds`，设置 `zookeeper.traditional=false`，省略 `zookeeper.secret` |
| 只接入传统 ZooKeeper 目录 | 设置 `zookeeper.traditional=true` 和 `zookeeper.xds=false`，省略 `zookeeper.xdsSecret`，默认来源选 Kubernetes 或已启用的 Nacos |

内置 ZooKeeper 默认开启两种用途。外部 ZooKeeper 默认只接入传统目录，选择 `source=zookeeper`、提供 `zookeeper.xdsSecret` 或显式开启 `zookeeper.xds` 可启用托管注册。两种用途共享同一个服务地址。

按[应用接入指南](../applications/)启用 SDK 的 xDS 支持，保持注册中心地址为空。Agent 在 `/dubbo-xds/<集群>/<应用命名空间>/<应用名>/<Pod UID>` 创建临时节点。Controller 核对就绪 Pod、UID、IP、Triple 端口和 SDK 声明后生成 ServiceEntry，由 Istio 向消费者下发。传统 `/services` 中的实例不会自动进入托管服务。

## 接入传统 ZooKeeper 应用

使用内置 ZooKeeper 时，在 `dubbo-apps` 中为应用的 Pod 模板设置标签 `dubbo.apache.org/managed: "false"`。使用带 ZooKeeper 扩展的 Dubbo SDK，在应用配置中填写以下地址。

```properties
dubbo.registry.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
dubbo.config-center.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
dubbo.metadata-report.address=zookeeper://dubbo-zookeeper.dubbo-system.svc:2181
```

启动提供者和消费者，发起调用。在 Admin 选择 `local / ZooKeeper (traditional)`，按应用和接口检查实例。在测试服务上保存一条条件路由，重新打开检查规则，再删除测试规则。使用 `demo` 时还可切换到 Nacos 目录。传统规则保存在各自的注册配置中心。

## 自动配置应用元数据中心

`source` 选择服务实例来源，`metadataCenter.mode` 选择托管应用共用的元数据中心。两者可以独立选择。例如，下面的配置用 Kubernetes Service 发现实例，用 ZooKeeper 共享接口映射与应用元数据。

```sh
./install.sh --profile demo --set source=kubernetes,metadataCenter.mode=zookeeper
```

| `metadataCenter.mode` | 选择规则 |
| --- | --- |
| `auto`，默认 | `source=zookeeper` 时使用 ZooKeeper。其他情况优先选择已启用的 Nacos，其次选择已开启托管 xDS 的 ZooKeeper。没有可用中心时使用点对点查询。 |
| `nacos` | 要求启用 Nacos，沿用 `nacos.namespace`。注册实例的 `nacos.group` 不会改变接口映射的 `mapping` 分组。 |
| `zookeeper` | 要求 `zookeeper.xds=true`。元数据使用 Dubbo 标准路径，与 Agent 注册的临时实例节点分开。 |
| `disabled` | 仅使用工作负载声明和点对点查询。 |

外部注册中心启用鉴权时，由运维人员在应用命名空间创建独立的元数据 Secret。Nacos 使用 `NACOS_USERNAME` 和 `NACOS_PASSWORD`，ZooKeeper 使用 `ZOOKEEPER_USERNAME` 和 `ZOOKEEPER_PASSWORD`。为账号授予对应元数据和映射的读写权限。该凭据会提供给此命名空间的托管业务容器，限定在同一信任范围内使用。不要复用 Admin、Controller 或 Agent 的 Secret。

```sh
kubectl -n dubbo-apps create secret generic sdk-metadata --from-env-file=metadata.env
```

使用认证中心时，在已有的外部注册中心安装参数上追加 `--set metadataCenter.secret=sdk-metadata`。未指定应用凭据时，`auto` 会回到点对点查询，显式指定认证中心会触发安装校验错误。更改中心或轮换账号后，滚动更新现有 Deployment 以刷新环境变量。

## 生产环境复用外部服务

以下示例使用已有 Istio 和外部 ZooKeeper。按[安装选项](../architecture/)创建并标记两个命名空间。将 `ZOOKEEPER_USERNAME` 和 `ZOOKEEPER_PASSWORD` 分两行写入权限受限的 `zk.env`，格式为 `KEY=value`。为该 digest 用户授予读取注册和元数据、读写规则所需的权限。为业务应用单独准备凭据。

业务应用使用独立账号读取新规则时，在 `zk.env` 增加 `ZOOKEEPER_READER_DIGESTS`。值为 ZooKeeper 管理员提供的 digest ACL 标识，格式为 `user:base64Digest`，多个标识用英文逗号隔开。不要填写应用明文密码。若省略此项，带认证的 Admin 新建规则仅创建者可读写。请单独维护父节点和存量规则的 ACL。

本例同时使用两种目录。为托管注册单独准备 `zk-xds.env`，只含 `ZOOKEEPER_USERNAME` 和 `ZOOKEEPER_PASSWORD`，使用独立的 digest 账号。Controller 和 Agent 使用两个命名空间中同名且内容一致的 Secret，业务容器无需配置此账号。只接入可信工作负载，限制到 ZooKeeper 的网络访问并保护传输链路。共享集群中应预先创建 `/dubbo-xds/<集群>/<应用命名空间>` 和父目录，授予该账号在对应子树下读取、创建及删除节点的权限。轮换身份时同步调整存量节点的 ACL 和两个 Secret，再滚动重启 Controller 和托管应用。

```sh
kubectl -n dubbo-system create secret generic dubbo-zk --from-env-file=zk.env
for ns in dubbo-system dubbo-apps; do
  kubectl -n "$ns" create secret generic dubbo-zk-xds --from-env-file=zk-xds.env
done
```

保存为 `external.yaml`，替换示例地址。ZooKeeper 使用一个可达的 `host:port` 入口。三个可观测地址均使用不含路径和凭据的 HTTP(S) 地址。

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

浏览器需要能访问 Grafana，Admin 和 Grafana 需要能访问 Prometheus。Jaeger 地址用于 Grafana 查询，应用另配 OTLP 上报地址。外部 Grafana 由管理员配置数据源、看板和嵌入访问权限。外部注册中心和监控数据的持久化、访问控制、高可用与备份需单独规划。

## 核对安装结果

```sh
kubectl -n dubbo-system get deployments,services
kubectl -n dubbo-system get pdb
```

`demo` 应看到 Admin、Controller 和五个组件的 Deployment 均为 `1/1`。生产配置应看到 Admin 和 Controller 达到所选副本数，且都有中断预算。CLI 安装执行 `./dubbo-admin verify` 验证实际 RPC，Helm 安装使用[示例应用](../../../reference/setup/install/)验证。接着[核对指标和链路](../observability/)。升级时保留完整配置。CLI 升级不允许切换 Nacos 模式或增删内置 ZooKeeper，请提前选择并单独安排迁移。
