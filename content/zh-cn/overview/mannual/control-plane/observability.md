---
description: 验证 Prometheus、Grafana 和 Jaeger，接入应用指标、链路与日志。
linkTitle: 日志与指标
title: 在 Admin 中关联日志、调用链和指标
type: docs
weight: 7
---

## 验证安装包中的监控和链路

使用 [`demo` 配置](../profiles/)或在开发环境叠加 `-f platform-observability.yaml`。只执行已安装组件的命令，每个端口转发单独占用一个终端。

```sh
kubectl -n dubbo-system port-forward svc/dubbo-prometheus 9090:9090
kubectl -n dubbo-system port-forward svc/dubbo-grafana 3000:3000
kubectl -n dubbo-system port-forward svc/dubbo-jaeger 16686:16686
```

在另一个受保护的终端中检查控制器指标并读取 Grafana 管理员密码。

```sh
curl -fsS 'http://127.0.0.1:9090/api/v1/query?query=dubbo_controller_leader'
kubectl -n dubbo-system get secret dubbo-grafana-auth -o go-template='{{index .data "password" | base64decode}}{{"\n"}}'
```

1. **Prometheus** 等待两次采集，查询结果中应有一个值为 `1` 的主控制器。空结果时，在 [Targets](http://127.0.0.1:9090/targets) 检查 `dubbo-controller` 的发现和抓取错误。
2. **Grafana** 使用 `admin` 和刚才读取的密码登录 [Grafana](http://127.0.0.1:3000)，打开 **Dubbo control plane** 查看实例和服务数量。两个数据源均开启时还有应用、实例、服务三个维度的指标和链路看板。用同一个浏览器登录 Admin。若嵌入页面为空，先检查浏览器能否直接访问看板。
3. **Jaeger** 向已开启采样和上报的应用发起请求，在 [Jaeger](http://127.0.0.1:16686) 按服务名和时间查询，检查提供者和消费者的 Span。

## 让业务应用提供数据

内置 Prometheus 自动采集 Controller。在 `dubbo-apps` 中，先让应用通过 HTTP `/metrics` 导出 Dubbo 指标，再为就绪 Pod 的应用容器声明名为 `dubbo-qos` 的端口。下面假设应用在 22222 端口提供指标。请按实际监听配置调整端口，并通过网络策略仅允许授权的监控端访问。

```yaml
ports:
  - name: dubbo-qos
    containerPort: 22222
```

应用已接入支持 OTLP 的 OpenTelemetry SDK 或 Java Agent 时，可按以下方式设置链路导出环境变量。HTTP 使用 4318，gRPC 使用 4317。仅设置变量不会为应用添加埋点。安装器的 RPC 验证也不会自动生成业务看板所需的全部数据。

```yaml
env:
  - {name: OTEL_SERVICE_NAME, value: inventory}
  - {name: OTEL_TRACES_EXPORTER, value: otlp}
  - {name: OTEL_EXPORTER_OTLP_TRACES_PROTOCOL, value: http/protobuf}
  - {name: OTEL_EXPORTER_OTLP_TRACES_ENDPOINT, value: "http://dubbo-jaeger.dubbo-system.svc:4318/v1/traces"}
```

如复用外部 Grafana，可从发行包的 chart 提取六个业务看板。导入时保留原 UID，数据源 UID 使用 `dubbo-prometheus` 和 `dubbo-jaeger`。确认用户有读取权限并允许从 Admin 嵌入。日志和自定义跳转需要另行配置。

```sh
mkdir -p dashboards
tar -xzf dubbo-admin-0.8.0.tgz -C dashboards dubbo-admin/files/dashboards
ls dashboards/dubbo-admin/files/dashboards
```

## 准备日志后端

Dubbo Admin 通过 Grafana 展示应用和实例日志。先准备 Loki 或 Elasticsearch、日志采集管道和 Grafana 数据源。Admin 提供页面和仪表盘，日志后端由部署方维护。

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
