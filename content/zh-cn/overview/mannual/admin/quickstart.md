---
aliases:
  - /zh/overview/reference/admin/quickstart/
  - /zh-cn/overview/reference/admin/quickstart/
description: "在 Kubernetes 集群中部署 Dubbo Admin 和示例微服务集群"
linkTitle: 快速开始
no_list: true
title: 安装 Admin 并开始使用
type: docs
weight: 1
---

本文带你在 Kubernetes 集群中完成以下事情：

1. 部署 Nacos（注册中心 / 配置中心 / 元数据中心）和 Dubbo Admin 控制台；
2. 部署一套示例微服务（线上商城）；
3. 通过浏览器访问商城和控制台。

## 部署 Dubbo Admin

### 先决条件

开始之前，请确认：

- 有一个可用的 Kubernetes 集群，并且本机的 `kubectl` 已经能访问它（可用 `kubectl get nodes` 验证）。
- 本机已安装 `git`、`openssl`、`docker`（用于构建镜像）。
- 你的账号有权限创建命名空间、Secret、Deployment、ClusterRole 等资源。

### 1. 获取源码

```sh
git clone https://github.com/apache/dubbo-admin.git
cd dubbo-admin
```

后续命令均在 `dubbo-admin` 仓库根目录下执行。

### 2. 构建并推送 Dubbo Admin 镜像

> **为什么需要自己构建镜像？** 当前官方镜像更新较慢，建议基于仓库默认分支（`develop`）最新源码自行构建镜像，并通过 `DUBBO_ADMIN_IMAGE` 指定显式的自定义版本标签。

```sh
# 请替换为你自己的镜像仓库地址和自定义版本标签（例如 dev-20261214）
export DUBBO_ADMIN_IMAGE=<your-registry>/dubbo-admin:<tag>

docker build -t "$DUBBO_ADMIN_IMAGE" .
docker push "$DUBBO_ADMIN_IMAGE"
```

注意事项：

- 构建时会同时编译前端（`ui-vue3`）和后端，首次构建耗时较长。
- 如果构建机器与集群节点的 CPU 架构不同（例如在 Apple Silicon 上构建、集群为 amd64），请使用 `docker buildx build --platform linux/amd64 ...` 指定目标架构。
- 如果你使用 minikube、kind 等本地集群，可以不推送到远程仓库，而是将镜像加载到集群中（例如 `kind load docker-image "$DUBBO_ADMIN_IMAGE"`）。

### 3. 执行部署脚本

```sh
./release/kubernetes/dubbo-system/deploy.sh
```

脚本会依次完成：

1. 校验 `DUBBO_ADMIN_IMAGE`，并把它渲染进 Deployment；
2. 创建 `dubbo-system` 命名空间（如果不存在）；
3. 首次部署时生成随机的 `session-secret`，保存到 Secret `dubbo-admin-auth` 中。再次执行脚本时会沿用已有的密钥，不会覆盖；
4. 部署 Nacos（`nacos`）和 Dubbo Admin（`dubbo-admin`）以及所需的 RBAC 权限。

### 4. 确认部署成功

```sh
kubectl get pods -n dubbo-system
```

当 `nacos-*` 和 `dubbo-admin-*` 两个 Pod 都处于 `Running` 且 `READY` 为 `1/1` 时，说明部署完成。如果 Pod 状态异常，可以查看日志排查：

```sh
kubectl logs -n dubbo-system deploy/dubbo-admin
```

### 5. 访问控制台

将 Admin 服务端口映射到本地：

```sh
kubectl port-forward -n dubbo-system service/dubbo-admin 8888:8888
```

在浏览器打开 <http://localhost:8888/admin>，使用默认账号登录：

- 用户名：`admin`
- 密码：`dubbo@2025`

> 默认账号密码配置在 `release/kubernetes/dubbo-system/dubbo-admin.yaml` 的 ConfigMap（`console.auth`）中。生产环境请务必修改。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="admin overview" src="/imgs/v3/reference/admin/console-new/overview.png"/>

此时控制台中还没有任何应用，接下来部署示例微服务。

### 可选：部署可观测组件

Admin 的监控（Metrics）、链路追踪（Trace）和日志（Log）看板依赖 Prometheus、Grafana、OpenTelemetry Collector、Jaeger 等组件。如果只想体验资源管理和流量管控，可以跳过这一步；跳过后相关看板页面将无数据。

如需开启可观测能力，可按以下命令部署内置组件（详细的指标、链路和日志后端配置请参考[配置说明](../configuration/)）：

```sh
cd release/kubernetes/monitoring
kubectl apply -f setup/namespace.yaml
kubectl apply --server-side -f setup
kubectl wait --for condition=Established --all CustomResourceDefinition --timeout=120s
kubectl apply -f .
cd ../../..
```

## 部署示例微服务集群

[使用教程](../tutorial/)围绕一个简单的线上商城微服务系统展开，用来演示资源管理和流量管控能力。

线上商城的架构图如下：

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="shop-arc" src="/imgs/v3/traffic/shop-arc.png"/>

系统由 5 个微服务应用组成：

- **Frontend**：商城主页，面向用户的 Web 界面，通过调用 User、Detail、Order 等服务提供用户登录、商品展示和订单管理。
- **User**：用户服务，负责用户数据管理、身份校验等。
- **Order**：订单服务，提供订单创建、订单查询等功能，依赖 Detail 服务校验商品库存等信息。
- **Detail**：商品详情服务，提供商品详情，并调用 Comment 服务展示商品评论。
- **Comment**：评论服务，管理用户对商品的评论数据。

为了便于演示流量管控，Order、Detail、Comment 各有 v1、v2 两个版本，User、Order、Detail、Comment 还各有一个灰度（`gray`）版本的部署。

### 部署商城系统

示例资源位于 `release/kubernetes/dubbo-samples-shop/dubbo-samples-shop-all.yaml`，会创建命名空间 `dubbo-samples-shop` 并部署全部应用。

示例应用通过 `-Ddubbo.registry.address=nacos://nacos.dubbo-system.svc:8848...` 等启动参数连接上一步部署的 Nacos，服务提供者应用还通过以下 Pod 标签让 Admin 识别它们（`shop-frontend` 为纯消费端，未配置后两个标签）：

| 标签 | 作用 |
| --- | --- |
| `app` | 应用名 |
| `org.apache.dubbo/dubbo-rpc-port` | Dubbo RPC 端口 |
| `org.apache.dubbo/registry` | 实例所属的注册中心，需与 Admin 配置中的 `discovery.id`（`nacos2.5`）一致 |

> Admin 默认只监听 `dubbo-samples-shop` 命名空间下的 Pod（`engine.properties.podWatchSelector`）。如需让 Admin 管理其他命名空间的应用，请修改 `dubbo-admin.yaml` 中的该配置。

执行部署：

```sh
kubectl apply -f release/kubernetes/dubbo-samples-shop/dubbo-samples-shop-all.yaml
```

确认所有 Pod 都已正常运行（首次拉取镜像可能需要几分钟）：

```sh
kubectl get pods -n dubbo-samples-shop
```

### 访问商城和控制台

新开一个终端，将商城前端端口映射到本地：

```sh
kubectl port-forward -n dubbo-samples-shop service/shop-frontend 8080:8080
```

保持上一节中 Admin 的 `port-forward` 命令仍在运行，即可通过以下地址访问：

- 商城首页：<http://localhost:8080>

  <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="samples-shop" src="/imgs/v3/reference/admin/console-new/samples-shop.png"/>

- Dubbo Admin 控制台：<http://localhost:8888/admin>

  登录后，应用列表中会出现 `shop-frontend`、`shop-user`、`shop-order`、`shop-detail`、`shop-comment`。服务实例注册到 Nacos 后需要一小段时间才会在控制台显示，稍等片刻并刷新即可。

## 卸载

按与部署相反的顺序清理本次示例创建的资源：

```sh
# 示例商城
kubectl delete -f release/kubernetes/dubbo-samples-shop/dubbo-samples-shop-all.yaml --ignore-not-found

# 监控组件（如果部署过；不含 setup/ 中的命名空间和集群级 CRD）
kubectl delete -f release/kubernetes/monitoring/ --ignore-not-found

# Dubbo Admin 和 Nacos
kubectl delete -f release/kubernetes/dubbo-system/ --ignore-not-found
kubectl delete secret dubbo-admin-auth -n dubbo-system --ignore-not-found
kubectl delete namespace dubbo-system --ignore-not-found
```

> **仅适用于独占演示/测试集群**：如果确认集群中没有其他业务共用 Prometheus Operator 及 `monitoring` 命名空间，可按需额外清理 `setup/` 下的命名空间与集群级 CRD（在共享集群中删除这些 CRD 会连带删除其他命名空间的 `ServiceMonitor`、`PrometheusRule` 等资源）：
>
> ```sh
> kubectl delete -f release/kubernetes/monitoring/setup/ --ignore-not-found
> ```

## What's Next

接下来，你可以：

1. 通过 [Admin 架构](../architecture/)了解 Dubbo Admin 的整体设计；
2. 通过[使用教程](../tutorial/)熟悉控制台的使用；
3. 通过[配置说明](../configuration/)了解监控、链路追踪和日志的详细配置。
