---
description: Configure Loki or Elasticsearch, inspect instance logs and navigate from Jaeger to Prometheus
linkTitle: Logs and metrics
title: Connect logs, traces and metrics in Admin
type: docs
weight: 8
---

[Admin develop](https://github.com/apache/dubbo-admin/tree/develop) displays application and instance logs through Grafana. Provide Loki or Elasticsearch, an ingestion pipeline and a Grafana datasource. Admin supplies the pages and dashboards. Operators manage the logging backend.

## Configure log views

1. Select one Collector example from the [log integration guide](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-log-integration.md). Adjust namespaces, source paths, endpoints and credentials. Preserve the existing trace pipeline. New logs need an `app` name, a `pod_ip` matching Admin and a timestamp.
2. Configure Grafana URLs reachable by the user's browser. This example uses Loki. For Elasticsearch replace all three URLs as shown in the guide.

```yaml
console:
  logDashboards:
    application: https://grafana.example.com/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
    instance: https://grafana.example.com/d/dubbo-instance-loki-logs/dubbo-instance-logs?theme=light
    trace: https://grafana.example.com/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
```

3. Emit a fresh log line. Find it in Grafana first, then in the application log view and finally by IP on the instance page. For empty views check ingestion start position, time range, field mappings and browser access to Grafana.

## Inspect request rates around a slow span

Open a Jaeger trace from the application trace page. On a Dubbo RPC span select **Provider Request Rate** or **Consumer Request Rate**. Grafana opens the aggregate rate for five minutes either side of the span start. Matching uses application, interface and method. Different groups and versions may contribute to that rate. Pick the link for the side you need.

The [shared Java and Go dashboards](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-metric-compatibility.md) use bare IP addresses for instance selection. Where RPC series lack `ip`, check that `dubbo_application_info_total` maps to the same scrape target. After changing Collector configuration and Grafana datasource provisioning, restart the corresponding components and [verify span attributes and Prometheus labels](https://github.com/apache/dubbo-admin/blob/develop/docs/observability-trace-to-metric.md) with a new trace.
