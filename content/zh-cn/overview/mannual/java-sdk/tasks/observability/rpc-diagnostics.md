---
description: 按调用 ID 和推送 ID 查询本地 QoS 记录、定时开启日志并保存超时现场
linkTitle: RPC 与发现诊断
title: 排查 RPC 超时与 Nacos 地址变更
type: docs
weight: 6
---

[3.3 开发分支](https://github.com/apache/dubbo/blob/3.3/docs/diagnostic-timelines.md)的诊断记录器在应用进程内保留最近的失败、重试结果和注册中心变更。以下命令要求构建包含相应的 QoS 扩展。先在目标进程本机操作，诊断查询、详细采集和导出需要 `PRIVATE` 权限。

## 捕获一次请求

在 `dubbo.properties` 中配置[本地 QoS](../../../reference-manual/qos/overview/)。默认启用记录器，示例显式列出开关。

```properties
dubbo.application.qos-enable=true
dubbo.application.qos-port=22222
dubbo.application.qos-accept-foreign-ip=false
dubbo.diagnostics.enabled=true
```

在同一主机或容器执行 `telnet 127.0.0.1 22222`。用 `help` 确认命令可用。将服务换成实际的完整服务键，例如 `retail/com.example.OrderService:1.0`。默认查询当前框架的默认应用。

```text
help
getDiagnostics --all
getDiagnostics com.example.OrderService
enableDiagnostics com.example.OrderService 60 placeOrder
```

在 60 秒内复现问题。详细采集增加成功阶段记录，持续时间 1–3600 秒，最多 64 个目标。省略方法名时采集整个服务。读取 `applications[].diagnostics` 下的 `events`、`states` 和 `counters`，再用实际调用 ID、推送 ID、应用内部 ID 或导出任务 ID 替换下列示例。

```text
getDiagnostics com.example.OrderService call-example
getDiagnostics --app 1.1 com.example.OrderService - 0 0 16
getDiagnostics - push-example
exportDiagnostics com.example.OrderService call-example
exportDiagnostics status export-example
```

- **服务超时**。先在消费者按 `callId` 找到一次逻辑调用，再按尝试 ID 区分重试。提供者记录在另一个进程中，用同一消费者调用 ID 查询，按 `parentCallId` 和 `parentAttemptId` 对应。若要看成功阶段，复现前在两端开启采集。跨主机时钟可能不同，优先比较各端本地持续时间。
- **超时异常比设定值晚出现**。例如配置 1000 毫秒，`timer elapsed` 为 1030 毫秒，`timeout callback wait` 为 400 毫秒。前者是从开始到定时器触发，后者是回调等待执行的时间。此时应检查消费端的调度和线程池，不能据此断定服务端执行了 1430 毫秒。
- **Nacos 已更新但仍访问旧地址**。按 `pushId` 查询，服务位置填 `-` 可包含识别服务前的回调。顺序检查通知分发、元数据解析、Invoker 转换和地址发布，留意被拒绝或合并的推送。再对照当前状态和实际 RPC 选址。
- **记录不全**。服务和对象之后依次传事件游标、状态游标、每页条数。初始游标均为 0，后续分别用 `nextSequence`、`nextStateSequence`。默认 16 条，范围 1–64，超过 512 KiB 时缩小页面。默认保留 1024 条事件、256 条状态，共享 4 MiB 估算预算。事件默认保留 600 秒，检查 `evicted`、`expired` 和 `truncated`。

## 保存本机报告

`exportDiagnostics` 异步返回 `jobId`。查到 `COMPLETE` 后在执行 JVM 的主机上读取 `path`，核对 `bytes` 和 `truncated`。`FAILED` 时检查 `errorType` 和目录权限。`dubbo.diagnostics.directory` 默认是运行用户的 `~/.dubbo/diagnostics`，`dubbo.diagnostics.report.max-bytes` 默认 2097152。

若故障偶发，可在**消费者**启动时单独开启超时归档，先准备仅应用可写的目录。

```properties
dubbo.diagnostics.archive.timeouts=true
dubbo.diagnostics.archive.service=com.example.OrderService
dubbo.diagnostics.archive.directory=/var/log/orders/dubbo-timeouts
```

服务过滤使用精确键。省略过滤时，所有服务都会增加详细采集开销。只有逻辑调用最终以超时结束时才排队写 JSON。默认目录是 `~/.dubbo/diagnostics/timeouts` 下的进程子目录。进程级队列最多等待 16 个任务，单份最多 2 MiB，写入时清理到最多 20 份、最长 7 天。检查 `timeoutArchivesCompleted`、`timeoutArchivesDropped` 和 `timeoutArchivesFailed`。快照可能缺少已淘汰事件。分享前检查报告中的拓扑和标识符。

## 短时调整指定日志

使用支持的 Logback 或 Log4j2 后端时，可以只调整 Dubbo 的一个包或类。`loglevel` 的覆盖时间默认 60 秒，范围 1–600 秒。最后一条命令可提前恢复。若报告冲突，先检查外部日志配置是否也发生了更改。

```text
loggerInfo
loglevel get --logger org.apache.dubbo.remoting
loglevel set --logger org.apache.dubbo.remoting --level DEBUG --duration 60
loglevel status
loglevel restore --logger org.apache.dubbo.remoting
```
