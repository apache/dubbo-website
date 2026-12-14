---
aliases:
  - /zh/overview/reference/admin/architecture/
  - /zh-cn/overview/reference/admin/architecture/
title: "选择 Dubbo Admin 的安装方式"
linkTitle: "架构与安装选项"
description: "比较 CLI 与 Helm 的安装范围，复用 Istio，配置独立的应用命名空间和外部 Nacos、ZooKeeper。"
type: docs
weight: 1
no_list: true
---

第一次安装请从[一键安装与验证](../../../reference/setup/install/)开始。以下命令都在解压后的发布包目录执行。选择一个工具管理同一套安装，后续升级和卸载也使用它。

| 环境 | 入口 | 谁管理 Istio | 如何验证 |
| --- | --- | --- | --- |
| 空集群 | `./install.sh` | Dubbo CLI | 安装时自动验证，之后用 `dubbo-admin verify` |
| 已有 Istio | `./install.sh --set istio.mode=existing` | 原有运维工具 | CLI 检查注入配置并运行示例调用 |
| 已有 Istio，使用 Helm 管理发布 | `helm upgrade --install` | 原有运维工具 | 检查就绪状态并运行 `verify-demo.sh` |

CLI 与 Helm 共享[环境配置和组件选项](../profiles/)。可同时管理传统 Nacos 和 ZooKeeper 应用，也可以按需启用 Prometheus、Grafana、Jaeger，或指定已有服务地址。

## 各组件如何协作

- `dubbo-system` 中的 Admin 提供控制台和治理 API。Controller 负责接入应用、汇总服务与实例、维护接口绑定，并把治理策略写成 Istio 资源。
- `dubbo-apps` 中每个托管 Deployment 都会获得 `dubbo-agent`。应用启动时，SDK 通过本地套接字声明自身提供和引用的接口。Controller 根据发现来源处理 Kubernetes Service、EndpointSlice、Nacos 实例或 [ZooKeeper 临时节点](../profiles/)。
- Istiod 从服务目录和路由资源生成 xDS 配置。Istio 的 `grpc-agent` 模板为 Pod 提供引导配置与工作负载身份，Dubbo SDK 执行服务发现和路由。业务 RPC 在应用之间传输，控制台不转发请求。

## 使用 Helm 复用 Istio

本例使用 Istio 1.31.1、默认修订版和 Helm 3.19 或更高版本。确认已有 `networking.istio.io/v1`、`security.istio.io/v1` API 和可用的 `grpc-agent` 注入模板。命名修订版需要把下面的 `istio-injection=enabled` 换成 `istio.io/rev=修订名`，不要同时设置两个标签。CLI 对应选项为 `--set istio.revision=修订名`。

准备两个专用命名空间。已有命名空间先检查标签和工作负载，避免更改其他团队的注入范围。

```sh
kubectl create namespace dubbo-system
kubectl label namespace dubbo-system istio-injection=disabled
kubectl create namespace dubbo-apps
kubectl label namespace dubbo-apps istio-injection=enabled dubbo.apache.org/enroll=dubbo-system
```

使用包内与 Admin 版本一致的 chart。以下示例使用内置单机 Nacos。只需要 Kubernetes 时，在安装命令中追加 `--set nacos.mode=disabled`。

```sh
CHART=./dubbo-admin-0.8.0.tgz
helm show values "$CHART"
helm upgrade --install dubbo-admin "$CHART" -n dubbo-system --wait --timeout 15m
helm status dubbo-admin -n dubbo-system
kubectl -n dubbo-system get deployments
kubectl -n dubbo-apps create -f platform-demo.yaml
./verify-demo.sh
```

确认 `order` 的成功调用计数，再按[登录步骤](../../../reference/setup/install/)访问控制台。`helm status` 显示部署状态，示例脚本验证真实请求。若更改了 `apps`，创建示例和运行 `./verify-demo.sh 应用命名空间` 时也要使用新名称。

Helm 首次安装会创建 Dubbo CRD、组件、准入 Webhook、控制台密码和管理证书。升级通过集群查询复用已有凭据。保护 Helm 发布历史和 Secret，离线 `helm template` 会生成新的敏感值，不要把输出提交到仓库或用来覆盖现有安装。

## 使用已有 Nacos

先准备上面的两个命名空间。在权限受限的本地文件 `nacos.env` 中，用两行 `KEY=value` 分别填写 `NACOS_USERNAME` 和 `NACOS_PASSWORD`。在两个命名空间创建同名 Secret。确认控制面和应用均能访问 Nacos 的服务端口和 gRPC 端口，默认分别为 8848 和 9848。

```sh
for ns in dubbo-system dubbo-apps; do
  kubectl -n "$ns" create secret generic dubbo-nacos-auth --from-env-file=nacos.env
done
```

将以下内容保存为 `nacos-values.yaml`，替换地址和 Nacos 命名空间 ID。留空使用默认命名空间。`source` 指定托管应用默认发现来源。`traditional` 额外接入传统服务目录，两个分组必须不同。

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

在已有 Istio 环境选择以下一种方式。CLI 的 `production` 配置启动两个 Admin 和两个 Controller 副本，并要求外部 Nacos 提供凭据，或明确禁用 Nacos。需要 CLI 同时安装 Istio 时，去掉 `--set istio.mode=existing`。

```sh
./install.sh --profile production --set existingNamespaces=true \
  --set istio.mode=existing -f nacos-values.yaml --timeout 15m
```

如果由 Helm 管理，请改用以下命令。

```sh
helm upgrade --install dubbo-admin ./dubbo-admin-0.8.0.tgz -n dubbo-system \
  -f nacos-values.yaml --set profile=production --wait --timeout 15m
```

CLI 的 `--profile`、`existingNamespaces` 和 `istio.mode` 属于安装器参数。Helm 只读取 chart 中的值。两种方式都应单独规划外部注册中心的高可用、备份和访问控制。
