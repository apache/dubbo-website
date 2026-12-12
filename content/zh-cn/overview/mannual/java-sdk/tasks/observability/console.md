---
aliases:
    - /zh/docs3-v2/java-sdk/advanced-features-and-usage/observability/
    - /zh-cn/docs3-v2/java-sdk/advanced-features-and-usage/observability/
description: 使用 Dubbo Admin 控制台可视化观测与治理集群
linkTitle: 控制台
title: 控制台
type: docs
weight: 1
---

管理与观测 Dubbo 微服务集群最直接的方式是通过 **Dubbo Admin** 提供的可视化控制台。

**Dubbo Admin 支持多注册中心接入，提供集群资源观测、服务在线调试、监控指标 / 链路追踪 / 日志可视化，以及实时下发与回滚流量管控规则。**

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="admin-overview" src="/imgs/v3/reference/admin/console-new/overview.png"/>

## 安装与配置

- 如需在 Kubernetes 集群中快速部署 Dubbo Admin 与示例商城集群，请参考 [安装 Admin 并开始使用](/zh-cn/overview/mannual/admin/quickstart/)。
- 如需配置多注册中心（Nacos / Zookeeper）、Kubernetes 运行引擎、认证鉴权（账号密码 / GitHub / OIDC）以及监控、链路追踪和日志看板，请参考 [配置说明](/zh-cn/overview/mannual/admin/configuration/)。

## 核心功能介绍

Dubbo Admin 控制台主要涵盖以下四类能力：

- 资源管理与依赖拓扑（应用、实例、服务与生命周期事件）
- 服务在线调试（泛化调用与 Triple IDL 反射调用）
- 统一可观测性（监控指标、链路追踪与日志检索）
- 流量管控与版本历史（场景配置、原子路由规则与一键回滚）

### 资源管理与依赖拓扑

控制台围绕 **应用（Application）**、**实例（Instance）**、**服务（Service）** 三个核心维度组织集群数据，融合展示注册中心元数据与 Kubernetes 运行态状态：

- 支持按应用、实例 IP、服务名快速检索集群资源，查看部署分布与调用参数；
- 提供应用级与服务级调用拓扑图，直观梳理上下游依赖关系；
- 提供统一事件时间线，聚合展示 Kubernetes Pod 事件与注册中心实例/订阅变更事件。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="application-topology" src="/imgs/v3/reference/admin/console-new/application/application-topology.png"/>

更多使用细节请参考 [应用](/zh-cn/overview/mannual/admin/tutorial/application/)、[实例](/zh-cn/overview/mannual/admin/tutorial/instance/) 和 [服务](/zh-cn/overview/mannual/admin/tutorial/service/) 使用教程。

### 服务在线调试

在服务详情的「调试」Tab 中，开发者无需编写客户端代码即可直接验证服务端接口：

- 左侧自动列出当前服务的全部方法与参数个数，支持关键字过滤；
- 自动解析入参 / 出参类型结构，填写 JSON 请求参数即可发起 Dubbo 泛化调用或基于反射的 Triple IDL 一元调用，实时查看响应结果。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-debug" src="/imgs/v3/reference/admin/console-new/service/service-debug.png"/>

### 监控指标、链路追踪与日志

Dubbo Admin 以可插拔方式集成 Prometheus、Grafana、OpenTelemetry Collector、Jaeger 以及 Loki / Elasticsearch，在应用、实例、服务维度提供开箱即用的可观测看板：

- **监控指标（Metrics）**：按应用 / 实例 / 服务聚合展示 QPS、响应耗时（RT）、成功率等核心指标；

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="application-metric" src="/imgs/v3/reference/admin/console-new/application/application-metric.png"/>

- **链路追踪（Trace）**：筛选并下钻查看分布式调用链与各 Span 耗时分布；

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="application-trace" src="/imgs/v3/reference/admin/console-new/application/application-trace.png"/>

- **日志（Log）**：展示应用与实例维度日志，支持按 Trace ID 反查整条调用链的关联日志。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="application-log" src="/imgs/v3/reference/admin/console-new/application/application-log.png"/>

详细部署与看板配置方式请参考 [配置说明](/zh-cn/overview/mannual/admin/configuration/#可观测性配置监控链路追踪日志)。

### 流量管控与版本历史

Dubbo Admin 同时提供**场景化配置**（访问日志、流量权重、灰度隔离、超时时间、重试次数、同区域优先、参数路由、实例流量禁用）与**原子规则管理**（[条件路由](/zh-cn/overview/mannual/admin/tutorial/condition-rule/)、[标签路由](/zh-cn/overview/mannual/admin/tutorial/tag-rule/)、[动态配置](/zh-cn/overview/mannual/admin/tutorial/dynamic-configurator/)、[亲和路由](/zh-cn/overview/mannual/admin/tutorial/affinity-rule/)、[脚本路由](/zh-cn/overview/mannual/admin/tutorial/script-rule/)）：

- 支持表单视图与 YAML 视图双向联动编辑；
- 支持记录规则变更历史、查看版本 Diff 及一键回滚到历史版本。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="condition-rule-form" src="/imgs/v3/reference/admin/console-new/condition-rule/condition-rule-form.png"/>

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="rule-history" src="/imgs/v3/reference/admin/console-new/rule-version/rule-history.png"/>

更多流量治理实战场景请参考 [流量管控任务](../../traffic-management/) 与 [Admin 使用教程](/zh-cn/overview/mannual/admin/tutorial/)。
