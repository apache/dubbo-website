---
description: 使用 getXdsConfig 检查资源、元数据、证书、负载与恢复过程
linkTitle: xDS 运维与排查
title: 验证 xDS 流量策略和故障恢复
type: docs
weight: 2
---

按[原生 xDS 接入](../native-xds/)完成部署后，先发一条真实的 Triple 请求，再检查对应应用。假设消费者能收到 `orders` 的 EDS 地址，但调用报 `UNAVAILABLE`，可以按以下顺序缩小范围。

## 检查发现链路

在运行应用的主机或容器中连接[本地 QoS](../../../reference-manual/qos/overview/)。`getXdsConfig` 只读，需要 `PRIVATE` 权限。第一条命令查看摘要，再将后续示例的 `1.1` 和 `0` 替换为应用内部 ID 和注册中心序号。资源页最后两个参数是起始位置和页大小，页大小 1–64，单次响应最多 512 KiB。

```text
getXdsConfig
getXdsConfig --app 1.1 0 resources 0 16
getXdsConfig --app 1.1 0 targets
getXdsConfig --app 1.1 0 load
getXdsConfig --app 1.1 0 certificates
getXdsConfig --app 1.1 0 serving
```

| 位置 | 如何判断下一步 |
| --- | --- |
| 摘要 | ADS 处于 `BACKOFF` 时检查 agent、共享 socket 和 Istiod 连接。`adsFlowControl.pendingResponses` 持续非零且 `pendingMillis` 增长时排查慢回调。多个订阅可能共享一个连接 |
| `resources` | 依次检查监听器 LDS、路由 RDS、集群 CDS、端点 EDS。`REQUESTED` 或 `ABSENT` 时核对全域名、Service 端口和依赖名。`NACKED_WITH_LAST_GOOD` 表示保留了先前版本，`NACKED_WITHOUT_RESOURCE` 表示没有可用版本。每个资源分别核对接受版本和最近拒绝原因 |
| `targets` | `ACKED` 仅表示资源校验通过。比较 `candidateGeneration` 和 `routeGeneration`，看 `waitingFor` 缺哪项依赖。新图等待期间旧路由可能仍在服务。发现数大于可用数时核对元数据应用、分组、监听协议和端口 |
| `certificates`、`serving` | 检查证书有效期、最近刷新错误、入站策略和实际监听状态。入站 LDS 与证书首次就绪由 `xds.bootstrap.wait` 限制，默认 30000 毫秒。元数据独立端口也要有入站规则 |
| `load` | 对照真实调用次数、活跃尝试、熔断和丢弃计数。候选存在时仍需等待传输可用。打开注册中心指标后可观察 `dubbo.xds.*` |

注册中心参数 `xds.metadata.concurrency` 默认 4，`xds.metadata.max-endpoints` 默认 2048。默认每 30000 毫秒刷新，`xds.metadata.ttl` 为 60000 毫秒。首查失败的实例被隔离并重试，刷新失败时只可暂用同实例未过期的元数据。端点被撤销后立即移除。

## 验证流量策略

- 使用 VirtualService 时按实际 RPC 路径和请求头验证匹配。先按路由权重选集群，再在其内部选择优先级、地域和端点。例如 90/10 的两个子集，第二组为空时，选中它的请求会失败，其份额不会分给第一组。`xds.router-combination` 默认 `strict`，其他路由器改变候选集会报冲突。设为 `restrict` 时仅允许收窄。
- `ROUND_ROBIN` 与 `LEAST_REQUEST` 忽略端点权重，地域权重独立生效。`RING_HASH` 的 `xds.ring-size-cap` 默认 4096。`MAGLEV` 会被拒绝。优先级首次连接有 10 秒宽限，明确失败可提前切换。等待、故障注入延时和一元重试共用原截止时间，流式调用不会重放。
- CDS 的默认优先级 `max_requests` 限制并发尝试，未指定时为 1024。超限或 EDS 指定的本地丢弃不会触发上游重试。仅当实际收到受支持的 `outlier_detection` 时，SDK 才能按成功率或失败百分比暂时摘除端点。检查下发的 CDS，不要由抽象策略推断控制面已生成字段。
- 对 mTLS 变更建立新连接检查证书和 SAN。新调用按当前入站策略鉴权，已获准的流可继续执行。DENY 优先，业务和元数据均需通过 ALLOW 检查。

## 区分断连、撤销和报告中断

默认 bootstrap 从 `GRPC_XDS_BOOTSTRAP` 或 `GRPC_XDS_BOOTSTRAP_CONFIG` 首次成功读取后在进程内缓存，更改默认配置需重启。证书文件内容可独立轮换。支持单一 authority 下的多个有序服务器和 v3 全量 ADS。首次响应前连接失败且仍缺所需资源时可切换到下一服务器。更高优先级服务器恢复并返回所订阅的响应后可切回。控制面断开本身会保留已接受资源，合法撤销则会移除资源。

只有 CDS 下发 `lrs_server: { self: {} }` 才自动打开负载报告（LRS）。`PAUSED` 表示间隔为零，`RATE_LIMITED` 表示正间隔低于 10 毫秒。查看 `loadReportBacklog` 和 `evictedWindows` 判断积压与丢失。LRS 单独重连，不会重启 ADS。恢复后同时核对接受的资源版本、有效实例数和一条新的业务响应。参见[运维参考](https://github.com/apache/dubbo/blob/3.3/dubbo-xds/OPERATIONS.md)。
