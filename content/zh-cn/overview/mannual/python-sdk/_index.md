---
aliases:
    - /zh/docs3-v2/python-sdk/
    - /zh-cn/docs3-v2/python-sdk/
linkTitle: Python SDK
title: Python SDK 手册
type: docs
weight: 6
---

Python SDK 使用 `asyncio`。已有 Java 接口时，可以从 Python 类型契约开始。与其他语言共同设计新服务时，可由同一份 `.proto` 生成两端代码。

1. [运行第一次调用](quick-start/)，了解 `export`、`refer` 和应用生命周期。
2. [选择 Triple 编码](custom-serialization/)，或[生成 Protobuf 契约并实现流式 RPC](streaming/)。
3. [使用注册中心发现服务](service-discovery/)，再[配置超时、路由、容错和监控](configuration/)。
4. [接入 Java、HTTP 和 gRPC 客户端](interop/)。
