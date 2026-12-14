---
title: 使用 Kubernetes Service 与 xDS 部署 Dubbo 应用
linkTitle: Kubernetes Service 与 xDS
description: 通过 Dubbo Admin 和 Istio 使用 Kubernetes 服务发现，配置应用健康探针。
type: docs
weight: 3
---

在这种部署方式下，提供者和消费者通过 Dubbo SDK 声明接口，Controller 维护 Kubernetes Service 并跟踪就绪端点。Istiod 通过 xDS 下发服务发现和流量配置。应用可以省去独立的 Nacos 注册中心。

## 安装并验证控制面

按[安装 Dubbo Admin](/zh-cn/overview/reference/setup/install/)下载并解压发布包。在新集群使用 Kubernetes 配置安装。已安装 Admin 的集群直接进入应用接入步骤。

```sh
./install.sh --profile kubernetes --timeout 15m
./dubbo-admin status
```

## 接入应用

参考[接入 Java 应用](/zh-cn/overview/mannual/control-plane/applications/)为双方添加 `dubbo-xds`，删除显式注册中心，在专用命名空间部署带有 `app` 和 `version` 标签的 Deployment。控制台中的[接口绑定](/zh-cn/overview/mannual/control-plane/search/)可以确认消费方解析到了哪个服务。

以下探针是可选的应用健康检查。采用前先确认镜像已启用对应的 QoS HTTP 端点，并限制其访问范围。应用健康检查通过后，还需用真实请求验证服务发现与路由。

## 特性说明
[Pod 的生命周期](https://kubernetes.io/zh/docs/concepts/workloads/pods/pod-lifecycle/)  与服务调度息息相关，通过对 Kubernetes 官方探针的实现，能够使 Dubbo3 乃至整个应用的生命周期与 Pod 的生命周期，在 Pod 的整个生命周期中，影响到 Pod 的就只有健康检查这一部分, 我们可以通过配置 liveness probe（存活探针）和 readiness probe（可读性探针）来影响容器的生命周期。

通过 Dubbo3 的 SPI 机制，在内部实现多种“探针”，基于 Dubbo3 QOS 运维模块的 HTTP 服务，使容器探针能够获取到应用内对应探针的状态。另外，SPI 的实现机制也利于用户自行拓展内部“探针”，使整个应用的生命周期更有效的进行管控。

**三种探针对应的 SPI 接口**

-   livenessProbe:  `org.apache.dubbo.qos.probe.LivenessProbe`
-   readinessProbe:  `org.apache.dubbo.qos.probe.ReadinessProbe`
-   startupProbe:  `org.apache.dubbo.qos.probe.StartupProbe`

接口将自动获取当前应用所有 SPI 的实现，对应接口的 SPI 实现均成功就绪则接口返回成功。

Dubbo3 SPI 更多扩展的介绍见 [Dubbo SPI扩展](/zh-cn/overview/mannual/java-sdk/reference-manual/spi/description/)

## 使用场景
`liveness probe` 来确定你的应用程序是否正在运行，查看是否存活。

`readiness probe` 来确定容器是否已经就绪可以接收流量过来,是否准备就绪,是否可以开始工作。

`startup probe` 来确定容器内的应用程序是否已启动，如果提供了启动探测则禁用所有其他探测，直到它成功为止，如果启动探测失败则杀死容器，容器将服从其重启策略。如果容器没有提供启动探测，则默认状态为成功。

## 使用方式

### 存活检测

对于 livenessProbe 存活检测，由于 Dubbo3 框架本身无法获取到应用的存活状态，因此本接口无默认实现，且默认返回成功。开发者可以根据 SPI 定义对此 SPI 接口进行拓展，从应用层次对是否存活进行判断。

关于 [liveness 存活探针](/zh-cn/overview/mannual/java-sdk/reference-manual/spi/description/liveness/) 扩展示例
### 就绪检测

对于 readinessProbe 就绪检测，目前 Dubbo3 默认提供了两个检测维度，一是对 Dubbo3 服务自身是否启停做判断，另外是对所有服务是否存在已注册接口，如果所有服务均已从注册中心下线（可以通过 QOS 运维进行操作）将返回未就绪的状态。

关于 [readiness 就绪探针](/zh-cn/overview/mannual/java-sdk/reference-manual/spi/description/readiness/) 扩展示例

### 启动检测

对于 startupProbe 启动检测，目前 Dubbo3 默认提供了一个检测维度，即是在所有启动流程（接口暴露、注册中心写入等）均结束后返回已就绪状态。

关于 [startup 启动探针](/zh-cn/overview/mannual/java-sdk/reference-manual/spi/description/startup/) 扩展示例

### 参考示例
```yaml
livenessProbe:
  httpGet:
    path: /live
    port: 22222
  initialDelaySeconds: 5
  periodSeconds: 5
readinessProbe:
  httpGet:
    path: /ready
    port: 22222
  initialDelaySeconds: 5
  periodSeconds: 5
startupProbe:
  httpGet:
    path: /startup
    port: 22222
  failureThreshold: 30
  periodSeconds: 10
```
> QOS 当计算节点检测到内存压力时，kuberentes 会 BestEffort -> Burstable -> Guaranteed 依次驱逐 Pod。

目前三种探针均有对应的接口，路径为 QOS 中的命令，端口信息请根据 QOS 配置进行对应修改（默认端口为 22222）。其他参数请参考 [Kubernetes官方文档说明](https://kubernetes.io/zh/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)。
