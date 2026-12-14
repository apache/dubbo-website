---
description: Verify Prometheus, Grafana and Jaeger and connect application metrics, traces and logs.
linkTitle: Logs and metrics
title: Connect logs, traces and metrics in Admin
type: docs
weight: 7
---

## Verify the bundled monitoring and tracing services

Use the [`demo` profile](../profiles/) or add `-f platform-observability.yaml` to a development installation. Start a separate terminal for each installed service.

```sh
kubectl -n dubbo-system port-forward svc/dubbo-prometheus 9090:9090
kubectl -n dubbo-system port-forward svc/dubbo-grafana 3000:3000
kubectl -n dubbo-system port-forward svc/dubbo-jaeger 16686:16686
```

Check the controller metric and retrieve the Grafana password in a separate, protected terminal.

```sh
curl -fsS 'http://127.0.0.1:9090/api/v1/query?query=dubbo_controller_leader'
kubectl -n dubbo-system get secret dubbo-grafana-auth -o go-template='{{index .data "password" | base64decode}}{{"\n"}}'
```

1. **Prometheus** After two scrapes expect one elected controller with value `1`. For an empty result inspect the `dubbo-controller` job under [Targets](http://127.0.0.1:9090/targets).
2. **Grafana** Sign in to [Grafana](http://127.0.0.1:3000) as `admin` and open **Dubbo control plane** for instance and service counts. With both data sources you also get metrics and trace dashboards for applications, instances and services. Sign in to Admin in the same browser. If an embedded panel is blank, open the dashboard directly first.
3. **Jaeger** Send a request to instrumented applications with sampling enabled. Search [Jaeger](http://127.0.0.1:16686) by service and time range and inspect the client and server spans.

## Provide application telemetry

Bundled Prometheus scrapes the controller automatically. For applications in `dubbo-apps`, enable the Dubbo HTTP `/metrics` exporter and name its container port `dubbo-qos`. The example assumes port 22222. Match the actual listener and restrict access to authorized monitoring clients through network policy.

```yaml
ports:
  - name: dubbo-qos
    containerPort: 22222
```

For applications instrumented with an OTLP-capable OpenTelemetry SDK or Java agent, configure trace export as below. Use port 4318 for HTTP or 4317 for gRPC. Environment variables alone do not instrument an application. The installer RPC check does not populate all application dashboards.

```yaml
env:
  - {name: OTEL_SERVICE_NAME, value: inventory}
  - {name: OTEL_TRACES_EXPORTER, value: otlp}
  - {name: OTEL_EXPORTER_OTLP_TRACES_PROTOCOL, value: http/protobuf}
  - {name: OTEL_EXPORTER_OTLP_TRACES_ENDPOINT, value: "http://dubbo-jaeger.dubbo-system.svc:4318/v1/traces"}
```

For external Grafana, extract the six application dashboards from the release chart. Preserve their UIDs and use data source UIDs `dubbo-prometheus` and `dubbo-jaeger`. Give users read access and allow embedding from Admin. Configure logs and custom links separately.

```sh
mkdir -p dashboards
tar -xzf dubbo-admin-0.8.0.tgz -C dashboards dubbo-admin/files/dashboards
ls dashboards/dubbo-admin/files/dashboards
```

## Prepare a logging backend

Dubbo Admin displays application and instance logs through Grafana. Provide Loki or Elasticsearch, an ingestion pipeline and a Grafana datasource. Admin supplies the pages and dashboards. Operators manage the logging backend.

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
