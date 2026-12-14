---
aliases:
  - /zh/overview/reference/admin/documentation/
  - /zh-cn/overview/reference/admin/documentation/
title: "运维 Dubbo Admin 与排查故障"
linkTitle: "运维与故障排查"
description: "检查安装、诊断注入与调用失败、备份治理记录、升级和卸载。"
type: docs
weight: 5
no_list: true
---

先确认 `kubectl config current-context` 和命名空间。以下示例使用 `dubbo-system` 和 `dubbo-apps`。使用 CLI 安装时，运行 `./dubbo-admin status` 查看状态和证书有效期，运行 `./dubbo-admin diagnose` 获取脱敏诊断信息。使用 Helm 安装时，运行 `helm status dubbo-admin -n dubbo-system`。

## 从现象定位问题

| 现象 | 检查与处理 |
| --- | --- |
| 安装时报资源已存在或权限不足 | 确认集群和命名空间归属，检查 CRD、Webhook、RBAC、TokenReview 权限。已有 Istio 请选择复用模式 |
| 组件就绪但安装验证失败 | 检查应用命名空间配额、镜像拉取和注入事件。修复后执行 `./dubbo-admin verify --timeout 15m`，无需重新安装 |
| 生产配置拒绝安装 | 用 `./dubbo-admin profile dump production` 核对默认值。无 Nacos 时使用 `-f platform-production.yaml`，检查[外部组件配置](../profiles/) |
| ZooKeeper 中已有规则但应用读不到 | 确认注册与配置地址一致，核对应用的 digest 身份和规则节点的读取权限。调整 Secret 后滚动重启 Admin，存量节点的 ACL 需单独更新 |
| 指标或链路看板为空 | 先检查 [Prometheus 采集目标和 Jaeger 查询](../observability/)，再检查 Grafana 数据源、登录状态和时间窗口 |
| 应用 Pod 缺少代理 | 检查命名空间的 enroll 和 Istio 标签、Deployment 的 Pod 模板、Controller 和 Istio 的注入 Webhook。确认应用没有主动退出托管 |
| Pod 运行正常但找不到服务 | 检查 `dubbo-xds` 及运行时依赖、注册中心配置、服务名、端口和[接口绑定](../search/)。Nacos 来源还需核对分组、认证及 9848 端口 |
| 托管 ZooKeeper 实例缺失 | 检查 `zookeeper.xds`、Agent 日志、2181 连通性、两个命名空间的 `zookeeper.xdsSecret` 和托管目录 ACL。按[查询步骤](../search/)核对临时节点、Pod UID 和 IP |
| ZooKeeper 快照不可用 | 检查 Controller 指标 `dubbo_controller_unavailable_zookeeper_snapshots`。读取失败时只保留上次快照中身份、就绪状态和租约仍有效的实例。成功读到空目录会撤销对应实例 |
| 发布后流量没有变化 | 检查就绪版本、规则下发状态、SDK 上报和近期调用回执，按[治理步骤](../governance/)逐项核对 |
| 控制台无法访问 | 保持端口转发运行，使用 `/admin/` 路径。若本机 8888 已占用，改为 `18888:8888` 并访问本机 18888 端口 |

```sh
kubectl -n dubbo-system get pods
kubectl -n dubbo-system logs deployment/dubbo-controller --tail=80
kubectl -n dubbo-apps get pods,dubboworkloads,dubbobindings,dubbopolicies
kubectl -n dubbo-apps get events --sort-by=.lastTimestamp
```

## CLI 安装的维护

升级前把**完整目标配置**写入 `settings.yaml`，包括首次安装的 profile、命名空间和依赖设置。使用同一发行版调整参数，例如副本数。安装器会拒绝不兼容的版本变化和原地切换依赖归属。

```sh
./dubbo-admin backup --snapshot before.json
./dubbo-admin upgrade -f settings.yaml --dry-run
./dubbo-admin upgrade -f settings.yaml --timeout 15m
./dubbo-admin verify --timeout 15m
```

- `./dubbo-admin rollback --timeout 15m` 恢复上一份兼容的安装配置。只需要撤销一条流量规则时，使用控制台的变更历史。
- `./dubbo-admin restore --snapshot before.json --yes` 仅在原安装身份和 Service UID 匹配时重建缺失的治理历史，不覆盖冲突记录。使用新文件名做后续备份。
- 备份包含策略和接口绑定历史。另行保护 Kubernetes 集群数据、密钥、证书、外部注册中心和监控数据。管理证书临近过期时，用相同安装参数重新执行安装以续期，根证书轮换需单独规划。

## Helm 安装的维护

保存首次使用的 values 文件和版本。升级前备份 Helm 发布记录、Secret 和 Dubbo 资源，核对新 chart 的 CRD，Helm 不会自动升级 `crds/` 中的定义。保持安装和应用命名空间不变。用完整 values 重新执行 `helm upgrade --install`，再检查示例调用。需要恢复兼容的安装配置时，用 `helm history dubbo-admin -n dubbo-system` 查找修订号，再执行 `helm rollback dubbo-admin 修订号 -n dubbo-system --wait`。

Controller 的管理证书有效期为一年。到期前在 Helm values 中将 `controllerTLSRevision` 从 1 增至 2，后续续期继续递增并保留该值，执行升级即可使用原 CA 签发新证书。Helm 回滚也会恢复旧版 Secret，回滚前先核对其有效期。

升级到支持 ZooKeeper 托管注册的版本时，先检查 `DubboWorkload` 的 `source` 枚举是否包含 `zookeeper` 和 `dual-zookeeper`。旧版本需先审阅并更新 CRD，再升级控制面和部署新应用。若差异涉及其他服务使用的字段，请先协调集群管理员。

```sh
helm show crds ./dubbo-admin-0.8.0.tgz > dubbo-crds.yaml
kubectl diff -f dubbo-crds.yaml
```

审阅差异后，运行 `kubectl apply --server-side -f dubbo-crds.yaml`。

## 卸载

先备份，迁走托管应用并等待 Pod 退出。若使用了本指南的示例，先运行 `kubectl -n dubbo-apps delete -f platform-demo.yaml`。卸载内置的 Nacos、ZooKeeper、Prometheus、Grafana 或 Jaeger 会丢失相应的临时数据。

- **CLI 安装**运行 `./dubbo-admin uninstall --yes`。命名空间、Secret、CRD、应用 Service 和平台记录会保留。
- **Helm 安装**运行 `helm uninstall dubbo-admin -n dubbo-system --wait`。发布管理的 Secret 会随之删除。预建命名空间、Istio 和 CRD 保留。检查残留的应用资源和命名空间标签，再决定是否继续使用该命名空间。

卸载不会替你清理外部 Nacos 或 ZooKeeper 数据。共享集群中删除 CRD 会影响其他命名空间，清理前请先确认全部依赖。
