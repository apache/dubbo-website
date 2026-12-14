---
aliases:
  - /zh/overview/reference/admin/configuration/
  - /zh-cn/overview/reference/admin/configuration/
description: "Dubbo Admin 完整配置说明，涵盖服务发现、运行引擎、控制台与认证、可观测性（监控/链路追踪/日志）、存储、规则版本管理、事件总线、日志与诊断端口"
linkTitle: 配置说明
no_list: true
title: 配置说明
type: docs
weight: 4
---

Dubbo Admin 启动时通过 `-c` 参数加载 YAML 配置文件：

```sh
/app/dubbo-admin run -c /etc/dubbo-admin/dubbo-admin.yaml
```

在 Kubernetes 部署场景下，配置位于 `release/kubernetes/dubbo-system/dubbo-admin.yaml` 的 ConfigMap `dubbo-admin-config` 中。

## 顶层配置概览

- `discovery`（**必填**）：注册中心 / 配置中心 / 元数据中心配置，支持同时接入多个集群（`nacos2`、`zookeeper`、`mock`）。
- `console`（**必填**）：控制台 HTTP 服务、认证鉴权（密码 / GitHub / OIDC）以及可观测看板地址。
- `engine`（可选）：基础设施运行引擎配置（`kubernetes` / `mock`），默认 `mock`。
- `observability`（可选）：Grafana、Prometheus、Jaeger 等可观测性后端地址。
- `store`（可选）：Admin 内部资源存储引擎（`memory` / `mysql` / `postgres`），默认 `memory`。
- `ruleVersioning`（可选）：流量治理规则的版本历史保留策略，默认每条规则保留 `20` 个版本。
- `eventBus`（可选）：内部事件总线缓冲区大小配置，默认 `1024`。
- `log`（可选）：Dubbo Admin 自身进程日志级别与轮转配置。
- `diagnostics`（可选）：健康检查与就绪探针服务端口配置，默认 `5680`。

---

## 服务发现（`discovery`）

`discovery` 为列表类型，支持同时接入多个注册中心（每个 `discovery` 必须具有唯一的 `id`）。

### 配置示例

```yaml
discovery:
  - id: nacos2.5
    name: nacos2.5-standalone
    type: nacos2
    address:
      registry: nacos://nacos.dubbo-system.svc:8848?username=nacos&password=nacos
      configCenter: nacos://nacos.dubbo-system.svc:8848?username=nacos&password=nacos
      metadataReport: nacos://nacos.dubbo-system.svc:8848?username=nacos&password=nacos
    properties:
      configWatchPeriod: 30
      serviceWatchPeriod: 30

  # Zookeeper 示例
  # - id: zk3.6
  #   name: localhost-zookeeper
  #   type: zookeeper
  #   address:
  #     registry: zookeeper://127.0.0.1:2181
  #     configCenter: zookeeper://127.0.0.1:2181
  #     metadataReport: zookeeper://127.0.0.1:2181
```

### 参数说明

- `id`（**必填**）：集群唯一标识（对应多集群切换时的 Mesh ID，需与 K8s Pod 标签 `org.apache.dubbo/registry` 一致）。
- `name`（**必填**）：控制台展示名称。
- `type`（**必填**）：类型，可选 `nacos2`、`zookeeper`、`mock`（`mock` 仅用于开发测试）。
- `address.registry`（非 `mock` 时**必填**）：注册中心地址。
- `address.configCenter`（可选，默认同 `address.registry`）：配置中心地址。
- `address.metadataReport`（可选，默认同 `address.registry`）：元数据中心地址。
- `properties.configWatchPeriod`（可选，默认 `30`）：仅 Nacos2，定时拉取全量配置的周期（单位：秒）。
- `properties.serviceWatchPeriod`（可选，默认 `30`）：仅 Nacos2，定时拉取全量服务列表的周期（单位：秒）。

---

## 运行引擎（`engine`）

`engine` 用于对接基础设施运行时（目前支持 Kubernetes），将容器/Pod 状态与注册中心中的 RPC 实例合并展示。未配置时默认使用 `mock`（不启用基础设施发现）。

### 配置示例

```yaml
engine:
  id: default
  name: default
  type: kubernetes
  properties:
    # 集群外运行时可指定 kubeconfig 路径；集群内运行留空即可自动使用 In-Cluster 配置
    # kubeConfigPath: /path/to/kubeconfig
    podWatchSelector: metadata.namespace=dubbo-samples-shop
    dubboAppIdentifier:
      type: ByLabel
      labelKey: app
    dubboRPCPortIdentifier:
      type: ByLabel
      labelKey: org.apache.dubbo/dubbo-rpc-port
    dubboDiscoveryIdentifier:
      type: ByLabel
      labelKey: org.apache.dubbo/registry
    mainContainerChooseStrategy:
      type: ByIndex
      index: 0
```

### 参数说明

- `id` / `name`：引擎唯一标识与展示名称。
- `type`：引擎类型，支持 `kubernetes`、`mock`。
- `properties.kubeConfigPath`：Kubernetes 配置文件路径；在集群内以 Pod 运行时可不配置。
- `properties.podWatchSelector`：Pod 监听过滤条件（Kubernetes Field Selector，例如 `metadata.namespace=dubbo-samples-shop`），不填则监听全部 Pod。
- `properties.dubboAppIdentifier`：识别 Pod 所属 Dubbo 应用名的规则，支持 `ByLabel`（`labelKey`）和 `ByAnnotation`（`annotationKey`）。
- `properties.dubboRPCPortIdentifier`：识别 Pod 暴露的 Dubbo RPC 端口的规则，支持 `ByLabel` 和 `ByAnnotation`。
- `properties.dubboDiscoveryIdentifier`：识别 Pod 所属注册中心（对应 `discovery[].id`）的规则，支持 `ByLabel` 和 `ByAnnotation`。
- `properties.mainContainerChooseStrategy`：多容器 Pod 中选择业务主容器的策略：
  - `ByIndex`（默认）：按容器下标选择（默认 `index: 0`）。
  - `ByLast`：选择最后一个容器。
  - `ByName`：按容器名选择（需配置 `name`）。
  - `ByAnnotation`：按注解值选择（需配置 `annotationKey`）。

---

## 控制台与认证（`console`）

`console` 用于配置控制台 HTTP 服务端口、运行模式、登录认证方式以及嵌入式可观测看板地址。

### 基础服务与认证配置

```yaml
console:
  port: 8888
  ginMode: release
  auth:
    methods:
      - password
    user: admin
    password: dubbo@2025
    # 建议留空并通过环境变量 DUBBO_ADMIN_SESSION_SECRET 注入不少于 32 字节的随机密钥
    sessionCookieSecure: false
    expirationTime: 3600
```

- `port`（**必填**，示例值 `8888`）：控制台 HTTP 监听端口（`1~65535`）。
- `ginMode`（**必填**，示例值 `release`）：Gin 运行模式，可选 `debug`、`release`、`test`。
- `auth.methods`（可选，默认 `["password"]`）：内置登录方式，目前支持 `password`（第三方登录通过 `auth.providers` 配置）。
- `auth.user` / `auth.password`（启用 `password` 时**必填**）：控制台登录用户名与密码。
- `auth.sessionSecret`（**必填**，或通过环境变量注入）：会话 Cookie 签名密钥，不少于 32 字节。仅在该字段留空时才会读取环境变量 `DUBBO_ADMIN_SESSION_SECRET`，在 Kubernetes 部署场景下建议省略该字段并由 Secret 注入环境变量。
- `auth.sessionCookieSecure`（可选，默认 `false`）：是否为会话 Cookie 设置 `Secure` 标志（HTTPS 部署建议开启）。
- `auth.expirationTime`（**必填**，示例值 `3600`）：会话有效期（单位：秒，需在 `1 ~ 86399` 之间）。

### 第三方单点登录（`console.auth.providers`）

除账号密码外，还支持通过 `console.auth.providers` 接入 **GitHub OAuth** 和 **OIDC** 登录：

```yaml
console:
  auth:
    providers:
      github:
        type: github
        displayName: GitHub
        clientId: "<github-client-id>"
        clientSecret: "<github-client-secret>"
        redirectUrl: https://admin.example.com/api/v1/auth/providers/github/callback
        postLoginRedirectUrl: https://admin.example.com/admin
        scopes: ["read:user", "user:email"]
      corp-oidc:
        type: oidc
        displayName: Corporate SSO
        iconUrl: /icons/sso.svg
        issuer: https://idp.example.com
        clientId: "<oidc-client-id>"
        clientSecret: "<oidc-client-secret>"
        redirectUrl: https://admin.example.com/api/v1/auth/providers/corp-oidc/callback
        postLoginRedirectUrl: https://admin.example.com/admin
        scopes: ["openid", "profile", "email"]
```

- `redirectUrl` 的路径必须为 `/api/v1/auth/providers/<providerId>/callback`。
- `type: oidc` 时必须配置 `issuer`（需为 HTTPS 地址，本地调试允许 loopback HTTP），且 `scopes` 必须包含 `openid`。

---

## 可观测性配置（监控、链路追踪、日志）

Dubbo Admin 的可观测性能力以可插拔的方式集成，包含后端组件地址（`observability`）与三类嵌入式看板（`console.metricDashboards`、`console.traceDashboards`、`console.logDashboards`）。

### 基础组件地址（`observability`）

```yaml
observability:
  grafana: http://grafana.monitoring.svc:3000
  prometheus: http://prometheus-k8s.monitoring.svc:9090/
  jaeger: http://jaeger.monitoring.svc:16686
```

- `grafana`：Grafana 服务地址，控制台的监控、链路追踪和日志页面通过嵌入 Grafana 看板展示。
- `prometheus`：Prometheus 查询地址，用于指标查询与聚合展示。
- `jaeger`：Jaeger 查询地址（HTTP Query 端点，非 OTLP 上报端点），用于按 Trace ID 精确反查链路时间范围。

### 部署内置可观测组件

`dubbo-admin` 仓库的 `release/kubernetes/monitoring` 目录提供了开箱即用的 Kubernetes 部署清单。

执行以下命令会在 `monitoring` 命名空间部署 Prometheus、Grafana、OpenTelemetry Collector 和 Jaeger，并预置指标、链路追踪与日志看板：

```sh
cd release/kubernetes/monitoring
kubectl apply -f setup/namespace.yaml
kubectl apply --server-side -f setup
kubectl wait --for condition=Established --all CustomResourceDefinition --timeout=120s
kubectl apply -f .
cd ../../..
```

### 监控指标

控制台的「监控」Tab 按 **应用**、**实例**、**服务** 三个维度聚合展示 Dubbo RPC 调用指标，依赖 Prometheus 采集并通过 Grafana 渲染。

在 `dubbo-admin.yaml` 的 `console.metricDashboards` 中配置各维度对应的 Grafana 看板地址：

```yaml
console:
  metricDashboards:
    application: http://grafana.monitoring.svc:3000/d/a0b114ca-edf7-4dfe-ac2c-34a4fc545fed?kiosk=1&theme=light
    instance: http://grafana.monitoring.svc:3000/d/dcf5defe-d198-4704-9edf-6520838880e9?kiosk=1&theme=light
    service: http://grafana.monitoring.svc:3000/d/ec689613-b4a1-45b1-b8bd-9d557059f970?kiosk=1&theme=light
```

数据面 Dubbo 应用需暴露 Prometheus 指标端点（例如开启 QoS 端口 `22222` 并配置 `-Ddubbo.application.qos-anonymous-allow-commands=metrics`），供 `dubbo-serviceMonitor.yaml` 抓取。

### 链路追踪

控制台的「链路追踪」Tab 按 **应用**、**实例**、**服务** 三个维度展示调用链信息，依赖 OpenTelemetry Collector 接收链路数据并导出至 Jaeger，再由 Grafana 展示。

在 `dubbo-admin.yaml` 的 `console.traceDashboards` 中配置各维度对应的链路看板地址：

```yaml
console:
  traceDashboards:
    application: http://grafana.monitoring.svc:3000/d/e968a89b-f03d-42e3-8ad3-930ae815cb0f?kiosk=1&theme=light
    instance: http://grafana.monitoring.svc:3000/d/f5f48f75-13ec-489b-88ae-635ae38d8618?kiosk=1&theme=light
    service: http://grafana.monitoring.svc:3000/d/b2e178fb-ada3-4d5e-9f54-de99e7f07662?kiosk=1&theme=light
```

数据面 Dubbo 应用可通过以下启动参数开启 OTLP 链路追踪上报：

```text
-Ddubbo.tracing.enabled=true
-Ddubbo.tracing.sampling.probability=1.0
-Ddubbo.tracing.tracing-exporter.otlp-config.endpoint=http://otel-collector.monitoring.svc:4317
```

### 日志

控制台的「日志」Tab 展示 **应用** 和 **实例** 维度的日志，并支持按 Trace ID 检索关联日志。

`grafana-dashboardDefinitions.yaml` 已预置 **Loki（默认）** 和 **Elasticsearch** 两套日志看板，但 `release/kubernetes/monitoring` 不包含日志后端本身。

如需查看日志数据，请先部署日志存储与采集组件并在 Grafana 中配置对应数据源，再通过 `console.logDashboards` 指定看板地址。

**使用 Loki（默认）：**

```yaml
console:
  logDashboards:
    application: http://grafana.monitoring.svc:3000/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
    instance: http://grafana.monitoring.svc:3000/d/dubbo-instance-loki-logs/dubbo-instance-logs?theme=light
    trace: http://grafana.monitoring.svc:3000/d/dubbo-application-loki-logs/dubbo-application-logs?theme=light
```

**使用 Elasticsearch：**

在 Grafana 中配置好 Elasticsearch 数据源后，将 `console.logDashboards` 替换为以下内置看板地址：

```yaml
console:
  logDashboards:
    application: http://grafana.monitoring.svc:3000/d/dubbo-application-elasticsearch-logs/dubbo-application-elasticsearch-logs?theme=light
    instance: http://grafana.monitoring.svc:3000/d/dubbo-instance-elasticsearch-logs/dubbo-instance-elasticsearch-logs?theme=light
    trace: http://grafana.monitoring.svc:3000/d/dubbo-application-elasticsearch-logs/dubbo-application-elasticsearch-logs?theme=light
```

> 其中 `trace` 项用于日志页面的 Trace ID 检索入口，通常与 `application` 指向同一个应用日志看板。

---

## 数据存储（`store`）

`store` 控制 Dubbo Admin 内部资源和审计历史的存储方式，默认使用内存存储（`memory`）。

```yaml
store:
  type: memory
  # 可选：MySQL（Beta）或 PostgreSQL
  # type: mysql
  # address: root:123456@tcp(127.0.0.1:3306)/dubbo-admin?charset=utf8mb4&parseTime=True&loc=Asia%2FShanghai
  # type: postgres
  # address: host=127.0.0.1 user=postgres password=postgres dbname=dubbo_admin port=5432 sslmode=disable
```

- `type`（可选，默认 `memory`）：存储类型，支持 `memory`、`mysql`、`postgres`。
- `address`（使用 `mysql` 或 `postgres` 时配置）：数据库连接串。

---

## 规则版本历史（`ruleVersioning`）

Dubbo Admin 会为受支持的流量治理规则（条件路由、标签路由、动态配置等）自动记录版本历史，支持 Diff 对比与回滚。

```yaml
ruleVersioning:
  maxVersionsPerRule: 20
```

- `maxVersionsPerRule`（可选，默认 `20`）：单条规则保留的最大历史版本数（必须 `>= 0`；设为 `0` 表示不自动清理历史版本）。

---

## 事件总线（`eventBus`）

`eventBus` 用于调整内部异步事件分发通道的缓冲大小，避免大规模集群变更时阻塞事件处理。

```yaml
eventBus:
  bufferSize: 1024
```

- `bufferSize`（可选，默认 `1024`，对应环境变量 `DUBBO_EVENT_BUS_BUFFER_SIZE`）：每个事件订阅者的缓冲区大小。

---

## 运行日志（`log`）

`log` 用于控制 Dubbo Admin 后端进程自身的日志输出与文件轮转。

```yaml
log:
  level: info
  outputPath: logs/dubbo-admin.log
  maxSize: 100
  maxBackups: 5
  maxAge: 3
```

- `level`（可选，默认 `debug`）：日志级别，可选 `debug`、`info`、`warn`、`error`。
- `outputPath`（可选，默认 `logs/dubbo-admin.log`）：日志文件输出路径。
- `maxSize`（可选，默认 `100`）：单个日志文件最大体积（单位：MB）。
- `maxBackups`（可选，默认 `5`）：保留的历史日志文件最大数量。
- `maxAge`（可选，默认 `3`）：历史日志文件最长保留天数（单位：天）。

---

## 健康检查与诊断（`diagnostics`）

`diagnostics` 控制健康检查服务端口，Kubernetes 部署中的 `livenessProbe`（`/healthy`）与 `readinessProbe`（`/ready`）默认访问该端口。

```yaml
diagnostics:
  serverPort: 5680
```

- `serverPort`（可选，默认 `5680`）：诊断与健康检查 HTTP 端口（`1~65535`）。
