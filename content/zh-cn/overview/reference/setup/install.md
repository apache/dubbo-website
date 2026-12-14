---
title: "在 Kubernetes 上安装 Dubbo Admin"
linkTitle: "安装 Dubbo Admin"
description: "用一个命令安装 Admin、Controller、Istio 和 Nacos，通过一次真实的 Triple 调用验证服务发现。"
type: docs
weight: 50
---

从空集群开始，解压发布包后运行 `./install.sh`。安装器会部署 Admin 控制台、Dubbo Controller、Istio 和单机 Nacos，并启动临时应用验证服务注册、发现和调用。已有 Istio 的集群也可以使用 [Helm 安装](../../../mannual/control-plane/architecture/)。

## 准备环境

- 准备一个 Kubernetes 集群和能访问该集群的 `kubectl`。安装帐号需要创建命名空间、CRD、集群 RBAC 和准入 Webhook 的权限，还需要允许 Pod 端口转发。确保 API Server 可以访问 Webhook。
- 在 Linux 或 macOS 上准备 Bash、`tar` 和 `sha256sum` 或 `shasum`。使用 CLI 时无需另装 Helm 或 `istioctl`。
- 默认安装使用 `dubbo-system`、`dubbo-apps`、`istio-system` 三个新命名空间。请为应用预留专用命名空间。节点需要能拉取包内 `IMAGES` 所列镜像。
- 内置 Nacos 使用临时存储，适合在支持 NetworkPolicy 的隔离测试集群中试用。长期运行请[接入外部 Nacos 或只用 Kubernetes 服务发现](../../../mannual/control-plane/architecture/)。

```sh
kubectl config current-context
kubectl get nodes -L kubernetes.io/arch
```

## 获取发布包

从 [Dubbo Admin 发布页](https://github.com/apache/dubbo-admin/releases) 下载同一版本的 `dubbo-platform-*.tar.gz` 和同名的 `.tar.gz.sha256` 文件，放在同一目录。文件名的前一组系统和架构对应运行安装器的电脑，最后的 `linux-架构` 对应集群节点。

下面以 0.8.0、Apple 芯片的 Mac 和 Linux AMD64 节点为例。在 Linux AMD64 电脑上操作时，把 `darwin-arm64` 换成 `linux-amd64`。版本和架构以下载的文件为准。

```sh
VERSION=0.8.0
BUNDLE=dubbo-platform-${VERSION}-darwin-arm64-linux-amd64
shasum -a 256 -c "$BUNDLE.tar.gz.sha256"
tar -xzf "$BUNDLE.tar.gz"
cd "$BUNDLE"
```

仅在校验结果为 `OK` 后解压。Linux 上也可以运行 `sha256sum -c "$BUNDLE.tar.gz.sha256"`。保留整份目录，安装器会读取其中的 Istio chart，`VERSIONS` 记录配套的 Java SDK。

## 选择一种安装方式

首次体验直接执行以下命令。脚本先校验包内文件，再把参数传给 `dubbo-admin install`。安装成功后终端会给出访问控制台的命令。

```sh
./install.sh --timeout 15m
```

如需更换默认组件，请在首次安装时从下表**选一条**命令。下面的命令都在当前 Kubernetes 上下文执行。

| 目标 | 命令 |
| --- | --- |
| 默认用 Kubernetes 发现服务，同时保留 Nacos | `./install.sh --timeout 15m` |
| 只用 Kubernetes，省去 Nacos | `./install.sh --profile kubernetes --timeout 15m` |
| 默认从内置 Nacos 发现托管服务 | `./install.sh --set source=nacos --timeout 15m` |
| 复用已有 Istio，只用 Kubernetes | `./install.sh --profile kubernetes --set istio.mode=existing --timeout 15m` |
| 最小化安装，仅使用 Kubernetes | `./install.sh --profile minimal` |
| 快速开发，默认使用 ZooKeeper 发现托管 xDS 实例，同时接入传统目录 | `./install.sh -f platform-dev-zookeeper.yaml` |
| 保留完整演示组件，默认使用 ZooKeeper 发现托管服务 | `./install.sh --profile demo --set source=zookeeper --timeout 15m` |
| 体验两种注册中心、Prometheus、Grafana 和 Jaeger | `./install.sh --profile demo --timeout 15m` |
| 生产配置，仅使用 Kubernetes 发现服务 | `./install.sh -f platform-production.yaml --timeout 15m` |

执行 `./dubbo-admin profile list` 查看副本、资源和组件默认值。需要组合配置文件或连接已有 ZooKeeper 和监控平台时，参阅[安装 Profile 与组件](../../../mannual/control-plane/profiles/)。内置的注册中心和监控组件使用临时存储，仅供隔离环境试用。

安装前可以追加 `--dry-run` 预览脱敏清单。预览会移除凭据，请勿用 `kubectl apply` 部署预览输出。多集群环境要先确认上下文，或为 CLI 命令指定 `--kubeconfig` 和 `--context`，后续 `kubectl` 命令也要指向同一集群。

## 验证安装

```sh
./dubbo-admin status
kubectl -n dubbo-system get deployments,pods
./dubbo-admin verify --startup all --timeout 30m
```

默认安装中，`dubbo-admin`、`dubbo-controller`、`dubbo-nacos` 应达到期望的就绪副本数。安装时已验证消费者先启动的场景。`verify --startup all` 还会验证提供者先启动、双方互相引用，检查真实的 Triple 调用和 Admin 目录，并回收临时应用。验证结束后目录可能为空。

使用 `platform-dev-zookeeper.yaml` 时，应看到 `dubbo-zookeeper` 就绪。CLI 会分别验证 Kubernetes 和 ZooKeeper，若同时启用了 Nacos 也会验证 Nacos。部署下文的示例后，在**流量管控 → xDS 服务治理**中打开 `inventory`，核对实例的 ZooKeeper 注册状态和 `order` 调用结果。

默认安装使用 Kubernetes Service 发现实例，自动注入内置 Nacos 元数据中心。`verify` 同时核对业务回执、提供者 revision 和消费者的元数据读取来源。使用 `kubernetes` 或 `minimal` 且未启用元数据中心时，预期看到 `metadataCenter=disabled`，探针会直接从提供者读取元数据。更多选择见[安装 Profile 与组件](../../../mannual/control-plane/profiles/)。

## 登录 Admin

在一个终端将控制台转发到本机，保持命令运行。

```sh
kubectl -n dubbo-system port-forward svc/dubbo-admin 8888:8888
```

在另一终端读取本次安装生成的密码。请勿把密码粘贴到工单或共享日志。

```sh
kubectl -n dubbo-system get secret dubbo-admin-config \
  -o go-template='{{index .data "password" | base64decode}}{{"\n"}}'
```

打开 [http://127.0.0.1:8888/admin/](http://127.0.0.1:8888/admin/)，用户名为 `admin`。

## 留下一组可操作的示例服务

在没有同名应用和 ServiceAccount 的 `dubbo-apps` 中执行以下命令。示例会持续产生少量真实请求，方便观察路由变化。

```sh
kubectl -n dubbo-apps create -f platform-demo.yaml
./verify-demo.sh
```

看到 `Verified reservations for demo = 50` 或更大的计数，表示 `order` 收到了 `inventory` 的正确响应。在 **流量管控 → xDS 服务治理** 中打开 `inventory`，检查 `v1`、`v2` 和调用方 `order`，继续[发布和回滚流量规则](../../../mannual/control-plane/governance/)。

体验结束后，在同一目录删除本次创建的示例。

```sh
kubectl -n dubbo-apps delete -f platform-demo.yaml
```

接下来可以[接入自己的 Dubbo 应用](../../../mannual/control-plane/applications/)，或查看[诊断、备份和卸载说明](../../../mannual/control-plane/documentation/)。
