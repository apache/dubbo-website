---
aliases:
    - /zh/overview/mannual/
    - /zh/docs3-v2/
    - /zh-cn/docs3-v2/
always_unfold: true
description: Dubbo SDK 用户手册的相关说明
feature:
    description: |
        提供 Java、Golang、Rust、Node.js、Python 等多语言 SDK 实现，支持基于 IDL 的跨语言服务定义和基于 Protobuf、Json 的数据编码
    title: 多语言 SDK
linkTitle: 用户手册
no_list: true
title: Dubbo SDK 用户手册
type: docs
weight: 2
---

> 本文档基于 Dubbo3 编写，由于 Dubbo3 完全兼容 2.7 版本用法，因此文档中的通用功能（除 3.x 版本特有功能外）同样适用于 2.7 版本用户。
>
> 点此可查看 <a href="/zh-cn/docsv2.7" target="_blank">老版本文档</a>
>

## 跨语言调用与运维

下列指南注明了对应的开发分支。使用发布包时，先确认提供者和消费者都支持所选功能。

| 场景 | 使用指南 |
| --- | --- |
| 多语言共享 Protobuf 契约 | [Java 配置 Triple](java-sdk/tasks/protocols/triple/content-type/) · [Node.js 按调用切换格式](nodejs-sdk/content-type/) · [Python 生成契约和流式调用](python-sdk/streaming/) |
| 新建 Python 服务或接入已有 Java 接口 | [异步应用入门](python-sdk/quick-start/) · [注册与发现](python-sdk/service-discovery/) · [Python 与 Java 双向调用](python-sdk/interop/) · [Node.js 调用 Java](nodejs-sdk/java-interop/) |
| 浏览器访问后端 | [Web SDK 入门](web-sdk/quick-start/) · [选择编码、配置代理和跨域](web-sdk/deployment/) |
| Java 应用接入 Istio | [原生 xDS 和元数据端口](java-sdk/tasks/mesh/native-xds/) · [流量策略与故障恢复](java-sdk/tasks/mesh/xds-operations/) |
| 排查服务问题 | [Java RPC 诊断](java-sdk/tasks/observability/rpc-diagnostics/) · [证书轮换](java-sdk/tasks/security/tls/) · [Admin 服务调试](control-plane/service-debug/) · [日志、链路与指标](control-plane/observability/) |

## SDK 手册

{{< blocks/section color="white" height="auto">}}
<div class="td-content list-page">
    <div class="lead"></div><header class="article-meta">
    </header><div class="row">
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow" href="#">
            <div class="card-body">
                <h4 class="card-title">
                    <a  href='{{< relref "./java-sdk" >}}'>Java SDK</a>
                </h4>
                <p>Dubbo Java SDK 手册</p>
            </div>
        </div>
    </div>
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow">
            <div class="card-body">
                <h4 class="card-title">
                    <a href='{{< relref "./golang-sdk" >}}'>Go SDK</a>
                </h4>
                <p>Dubbo Golang SDK 手册</p>
            </div>
        </div>
    </div>
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow">
            <div class="card-body">
                <h4 class="card-title">
                    <a href='{{< relref "./nodejs-sdk" >}}'>Node.js</a>
                </h4>
                <p>Dubbo Node.js SDK 手册</p>
            </div>
        </div>
    </div>
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow">
            <div class="card-body">
                <h4 class="card-title">
                    <a href='{{< relref "./web-sdk" >}}'>Web SDK</a>
                </h4>
                <p>Dubbo Web SDK 手册</p>
            </div>
        </div>
    </div>
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow">
            <div class="card-body">
                <h4 class="card-title">
                    <a href='{{< relref "./rust-sdk" >}}'>Rust SDK</a>
                </h4>
                <p>Dubbo Rust SDK 手册</p>
            </div>
        </div>
    </div>
    <div class="col-sm col-md-6 mb-4">
        <div class="h-100 card shadow">
            <div class="card-body">
                <h4 class="card-title">
                    <a href='{{< relref "./python-sdk" >}}'>Python SDK</a>
                </h4>
                <p>Dubbo Python SDK 手册</p>
            </div>
        </div>
    </div>
</div>
<hr>
</div>

{{< /blocks/section >}}
