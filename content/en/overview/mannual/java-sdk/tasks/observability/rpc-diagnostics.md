---
description: Inspect local QoS records by call or push ID, enable temporary logs and archive timeouts
linkTitle: RPC and discovery diagnostics
title: Diagnose RPC timeouts and Nacos updates
type: docs
weight: 6
---

The recorder on the [3.3 development branch](https://github.com/apache/dubbo/blob/3.3/docs/diagnostic-timelines.md) keeps recent failures, retry outcomes and registry changes in each application process. Use a build containing the QoS extensions. Work locally on the target host. Queries, detailed capture and exports require `PRIVATE` permission.

## Capture a request

Configure [local QoS](../../../reference-manual/qos/overview/) in `dubbo.properties`. The recorder is enabled by default.

```properties
dubbo.application.qos-enable=true
dubbo.application.qos-port=22222
dubbo.application.qos-accept-foreign-ip=false
dubbo.diagnostics.enabled=true
```

Run `telnet 127.0.0.1 22222` on the same host or in the same container. Check `help` for available commands. Use the exact service key including group and version, for example `retail/com.example.OrderService:1.0`. Commands select the framework's default application unless specified.

```text
help
getDiagnostics --all
getDiagnostics com.example.OrderService
enableDiagnostics com.example.OrderService 60 placeOrder
```

Reproduce the issue within 60 seconds. Detailed capture adds successful stages for 1–3600 seconds with up to 64 targets. Omit the method to capture the service. Inspect `events`, `states` and `counters` under `applications[].diagnostics`. Substitute the actual call, push, internal application and export job IDs below.

```text
getDiagnostics com.example.OrderService call-example
getDiagnostics --app 1.1 com.example.OrderService - 0 0 16
getDiagnostics - push-example
exportDiagnostics com.example.OrderService call-example
exportDiagnostics status export-example
```

- **Timeout**. Locate the logical consumer call by `callId` and distinguish attempts by ID. Query the provider's own process with the consumer call ID and match `parentCallId` and `parentAttemptId`. Enable capture on both sides before reproducing to see successful stages. Compare durations within each process because clocks may differ.
- **Late timeout notification**. For a 1000 ms timeout you might see `timer elapsed` of 1030 ms and `timeout callback wait` of 400 ms. The former runs from start to timer firing. The latter measures time waiting for the callback to execute. Inspect consumer scheduling and thread pools before attributing all 1430 ms to the provider.
- **Old addresses after a Nacos update**. Query by `pushId` with `-` in the service position to include early callbacks. Follow notification dispatch, metadata resolution, Invoker conversion and address publication. Look for rejected or coalesced pushes. Compare current state with actual endpoint selection.
- **Missing records**. The arguments after service and object are event cursor, state cursor and page size. Start both cursors at zero and continue with `nextSequence` and `nextStateSequence` respectively. Page size defaults to 16 and ranges from 1 to 64. Reduce it for responses above 512 KiB. The default 1024 events and 256 states share an estimated 4 MiB budget. Events expire after 600 seconds by default. Check `evicted`, `expired` and `truncated`.

## Save a local report

`exportDiagnostics` returns an asynchronous `jobId`. On `COMPLETE` read `path` on the JVM host and check `bytes` and `truncated`. On `FAILED` inspect `errorType` and directory permissions. `dubbo.diagnostics.directory` defaults to the runtime user's `~/.dubbo/diagnostics` and `dubbo.diagnostics.report.max-bytes` to 2097152.

For intermittent failures, prepare a private writable directory and enable automatic archives on the **consumer** at startup.

```properties
dubbo.diagnostics.archive.timeouts=true
dubbo.diagnostics.archive.service=com.example.OrderService
dubbo.diagnostics.archive.directory=/var/log/orders/dubbo-timeouts
```

The service filter takes an exact key. Omitting it adds detailed capture overhead to every service. Only a final logical call timeout queues a JSON file. The default is a process subdirectory of `~/.dubbo/diagnostics/timeouts`. The process queue holds 16 pending jobs. Each archive is capped at 2 MiB. Writes prune the directory to 20 files and seven days. Inspect `timeoutArchivesCompleted`, `timeoutArchivesDropped` and `timeoutArchivesFailed`. Evicted events can leave gaps. Review topology and identifiers before sharing reports.

## Change a named logger temporarily

With supported Logback or Log4j2 backends, target a single Dubbo package or class. `loglevel` overrides default to 60 seconds and accept 1–600 seconds. The last command restores the level early. If a conflict is reported, check for concurrent external configuration changes.

```text
loggerInfo
loglevel get --logger org.apache.dubbo.remoting
loglevel set --logger org.apache.dubbo.remoting --level DEBUG --duration 60
loglevel status
loglevel restore --logger org.apache.dubbo.remoting
```
