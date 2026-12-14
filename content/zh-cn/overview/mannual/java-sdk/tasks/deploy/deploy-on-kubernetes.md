---
description: "部署 Dubbo 应用到 Kubernetes 环境，使用 Nacos 或者 Zookeeper 等作为注册中心。"
linkTitle: Kubernetes
title: 部署 Dubbo 应用到 Kubernetes 环境
type: docs
weight: 2
---
这种模式与传统的非 Kubernetes 部署并无太大差异，如下图所示，仍然使用 Nacos 或者 Zookeeper 等作为注册中心，只不过将 Kubernetes 作为应用生命周期调度的底层平台。

<img src="/imgs/v3/manual/java/tutorial/kubernetes/kubernetes.png" style="max-width:650px;height:auto;" />

## 选择注册方式

如果希望由平台管理注册和发现，请参考[安装 Dubbo Admin](/zh-cn/overview/reference/setup/install/)和[托管应用接入](/zh-cn/overview/mannual/control-plane/applications/)。在 Pod 模板上设置 `dubbo.apache.org/source: nacos` 后，SDK 仍通过 xDS 发现服务。

下文介绍传统注册方式。应用保留自己的注册中心配置和原有路由规则。使用已有的 Nacos，或者在隔离的体验环境中使用 Admin 安装包提供的单机 Nacos。

## 部署传统应用

1. 在提供者和消费者中配置相同的注册中心地址、命名空间和分组。例如，使用默认内置 Nacos 时设置 `dubbo.registry.address=nacos://dubbo-nacos.dubbo-system.svc:8848`，使用传统分组 `DEFAULT_GROUP`。请勿将传统实例写入托管分组 `DUBBO_XDS`。
2. 构建应用镜像并更新 Deployment。将应用部署到未启用托管的命名空间，或在专用应用命名空间使用下面的 Pod 模板标签。访问内置 Nacos 时，使用默认的 `dubbo-apps` 命名空间和该标签以符合网络策略。
3. 确认业务网络能访问注册中心和提供者。登录 Admin，在[传统 Nacos 目录](/zh-cn/overview/mannual/control-plane/search/)中检查注册的实例，通过业务入口验证调用。

```yaml
spec:
  template:
    metadata:
      labels:
        dubbo.apache.org/managed: "false"
```

## 优雅上下线

新实例完成初始化后再向注册中心注册。下线时，先撤销注册，再等待正在执行的请求完成。让 `terminationGracePeriodSeconds` 覆盖注销、流量收敛和 Dubbo 停机等待时间。使用应用自己的就绪探针控制 Kubernetes 流量，并单独检查注册中心里的实例状态。
