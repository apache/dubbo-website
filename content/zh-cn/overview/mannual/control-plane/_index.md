---
aliases:
  - /zh/overview/reference/admin/
  - /zh-cn/overview/reference/admin/
title: "Dubbo Admin 控制台使用指南"
linkTitle: "Dubbo Admin"
description: "从安装控制面到接入应用、查询服务、发布流量规则和排查问题。"
type: docs
weight: 20
no_list: true
---

托管 xDS 服务可从 Kubernetes、Nacos 或 ZooKeeper 获取实例。在 Dubbo Admin 中可以查询实例、切换双注册服务的来源、发布和回滚流量规则，也能管理传统 Nacos 和 ZooKeeper 服务。先根据应用实际的发现方式选择入口。

| 我想做什么 | 从这里开始 |
| --- | --- |
| 在空集群体验从安装到第一次调用 | [一键安装并验证](../../reference/setup/install/) |
| 复用 Istio、使用 Helm 或接入已有 Nacos | [架构与安装选项](architecture/) |
| 选择开发、演示或生产配置，接入 ZooKeeper 和可观测组件 | [安装 Profile 与组件](profiles/) |
| 检查指标、看板和调用链 | [验证可观测组件](observability/) |
| 发布 Java 提供者和消费者 | [接入应用](applications/) |
| 确认实例来自哪里，解决接口匹配歧义 | [服务查询与绑定](search/) |
| 给新版本分配 10% 流量，确认生效并回滚 | [xDS 服务治理](governance/) |
| 检查安装、备份配置或卸载组件 | [运维与故障排查](documentation/) |

已有传统 Nacos 和 ZooKeeper 应用可以继续使用原来的注册中心和规则。需要排查具体方法或实例时，参阅[服务调试与路由](service-debug/)和[日志与指标](observability/)。
