---
description: Node.js SDK 使用手册
linkTitle: Node.js SDK
title: Node.js SDK 手册
type: docs
weight: 4
---

从[快速开始](quick-start/)运行服务，接入[服务发现](service-discovery/)后配置[调用策略](rpc-policy/)。调用 Java 服务时，先核对[接口契约](java-interop/)，再按实例能力[选择 Triple 消息格式](content-type/)。

直连可用 `createClient` 和 `createTripleTransport`。需要服务发现、发布或治理时用 `createDubbo({ name })` 管理生命周期。
