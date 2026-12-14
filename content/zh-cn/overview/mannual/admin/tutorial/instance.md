---
aliases:
  - /zh/overview/reference/admin/tutorial/resources/instance/
  - /zh-cn/overview/reference/admin/tutorial/resources/instance/
description: ""
linkTitle: 实例
no_list: true
title: 实例
type: docs
weight: 2
---

在 Dubbo 中，实例是服务提供者或消费者的最小运行单元（如一个 JVM 进程），通过注册中心暴露自身的服务地址与接口信息，直接参与服务调用与治理。而在云原生场景中，​Pod 是资源调度的最小原子单位，负责承载容器化进程（如 Dubbo 实例）的运行环境（网络、存储等）。两者的核心差异在于：​Dubbo 实例是业务逻辑的服务单元，聚焦服务暴露与调用，而Pod 是基础设施的资源单元，聚焦容器生命周期管理。在Admin Console中展示的实例，则是两者之间的结合。


## 详情

实例详情 Tab 将注册中心的 RPC 实例数据与 Kubernetes 运行态信息合并展示，帮助快速核对单机状态：

- **RPC 元数据**：实例 IP、RPC 端口、所属应用、注册状态、Dubbo 版本、协议与自定义标签（如 `region`、`env` 等）；
- **基础设施信息**：对应的 Pod 名称、所属工作负载、所在节点、容器镜像与部署状态等。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-detail" src="/imgs/v3/reference/admin/console-new/instance/instance-detail.png"/>

## 监控

监控 Tab 通过嵌入的 Grafana 看板展示**单实例维度**的聚合指标（配置方式见[配置说明](../../configuration/#监控指标)）：

- 包含该实例的 QPS、响应耗时、成功率及运行态资源指标；
- 适合在应用整体出现抖动时，快速对比并定位是否存在单机热点、慢节点或异常实例。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-metric-dashboard" src="/imgs/v3/reference/admin/console-new/instance/instance-metric.png"/>

## 链路追踪

链路追踪 Tab 按当前实例过滤分布式调用链记录（配置方式见[配置说明](../../configuration/#链路追踪)）：

- 可直接查看经过该实例的请求链路与耗时分布；
- 便于排查特定节点上的超时、重试或下游依赖异常。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-trace-dashboard" src="/imgs/v3/reference/admin/console-new/instance/instance-trace.png"/>

## 日志

日志 Tab 通过嵌入的 Grafana 看板展示当前实例维度的运行日志（配置方式见[配置说明](../../configuration/#日志)）：

- 默认按当前实例 IP 自动过滤日志流，展示时间、日志级别、Pod 名称、Trace ID 及日志内容；
- 支持按 Trace ID 精准筛选并在 `Message` 列展开查看完整堆栈或报文。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-log" src="/imgs/v3/reference/admin/console-new/instance/instance-log.png"/>

## 事件

事件 Tab 以时间线形式展示仅与当前实例关联的生命周期事件：

- 涵盖该 Pod 的 Kubernetes 调度、镜像拉取、启停事件，以及注册中心的实例注册、下线与元数据变更事件（查看 Pod 事件需确保 Dubbo Admin 具备 `events` 资源的 `list`/`watch` 权限，最新部署清单已内置）；
- 支持按「全部 / 正常 / 告警」筛选，便于快速复盘单实例重启、探针失败或流量摘除过程。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-event" src="/imgs/v3/reference/admin/console-new/instance/instance-event.png"/>

## 场景配置

### 访问日志
实例的访问日志Tab与应用的访问日志功能相同，区别在于实例的 tab 可以单独指定当前实例开启访问日志。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-accesslog" src="/imgs/v3/reference/admin/console-new/instance/instance-accesslog.png"/>

开启后Dubbo Admin会下发一个动态配置规则，其中`{ip}` 为具体的实例地址。

```yaml
configVersion: v3.0
enabled: true
configs:
  - match:
      address:
        oneof:
          - wildcard: "{ip}:*"
    side: provider
    parameters:
      accesslog: true
```
### 流量禁用 
在 Dubbo 实例出现异常、需要临时下线维护或有安全风险时，通过​**​流量禁用功能​**​可立即切断该实例的请求接收，避免故障扩散或资源耗尽，同时通过页面底部的​**​提交​**​按钮使配置即时生效，保障服务整体稳定性。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="instance-traffic-disable.png" src="/imgs/v3/reference/admin/console-new/instance/instance-traffic-disable.png"/>

> 由于流量禁用背后的动态配置规则不会随着实例下线而删除，在排查完问题后，需要手动恢复实例流量！