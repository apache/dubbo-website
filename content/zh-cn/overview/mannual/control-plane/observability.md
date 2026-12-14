---
description: 配置 Loki 或 Elasticsearch，按实例查日志并从 Jaeger 跳转到 Prometheus
linkTitle: 日志与指标
title: 在 Admin 中关联日志、调用链和指标
type: docs
weight: 8
---

[Admin develop](https://github.com/apache/dubbo-admin/tree/develop) 通过 Grafana 展示应用和实例日志。先准备 Loki 或 Elasticsearch、日志采集管道和 Grafana 数据源。Admin 提供页面和仪表盘，日志后端由部署方维护。

## 配置日志入口

1. 从[日志集成示例](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-log-integration.md)选择一种 Collector 配置，替换命名空间、采集路径、端点和凭据。保留现有链路采集管道。确保新日志带有应用名 `app`、与 Admin 一致的 `pod_ip` 和时间戳。
2. 在 Admin 配置中指定浏览器可访问的 Grafana 地址。下例使用 Loki。使用 Elasticsearch 时按上面的示例一并替换三个 URL。

```yaml
console:
  logDashboards:
    application: https://grafana.example.com/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
    instance: https://grafana.example.com/d/dubbo-instance-loki-logs/dubbo-instance-logs?theme=light
    trace: https://grafana.example.com/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
```

3. 产生一条新日志，先在 Grafana 查询，再从应用日志页查看，并在实例页按 IP 缩小范围。没有数据时核对采集起点、时间窗口、字段映射和浏览器对 Grafana 的访问权限。

## 从慢请求查看整体请求速率

从应用链路页打开 Jaeger trace，在对应 RPC span 中选择 **Provider Request Rate** 或 **Consumer Request Rate**。Grafana 在右侧查询该 span 开始前后各五分钟的聚合速率。匹配维度为应用、接口和方法，同名接口的不同分组或版本可能合并。根据实际调用侧选择链接。

复用 [Java 与 Go 的指标看板](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-metric-compatibility.md)时，实例选择使用不带端口的 IP。若 RPC 序列缺少 `ip`，检查 `dubbo_application_info_total` 能否关联到相同的抓取目标。已有部署更换 Collector 配置和 Grafana 数据源后，需要重启对应组件，按[链路与指标配置](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-trace-to-metric.md)核对新 span 的属性和 Prometheus 标签。
