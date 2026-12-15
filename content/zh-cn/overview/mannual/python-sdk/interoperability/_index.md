---
description: "用 Python 调用 Java、Go 和 gRPC 服务，以及让它们调用 Python 服务。"
linkTitle: 多语言互通
title: 多语言互通
type: docs
weight: 4
no_list: true
---

在许多企业中，核心服务用 Java 或 Go 编写，数据处理、算法和 AI 应用用 Python 编写。Python 应用可以直接与 Java、Go 和 gRPC 应用互相调用，不需要在中间另建一层 HTTP 接口。对方通常不需要改动：在它们看来，Python 提供者和消费者与其他应用没有区别。

![Java、Python 和 Go 应用共用一个注册中心。Python 与 Java 通过 Triple 或 Dubbo 协议互相调用，与 Go 通过 Triple 互相调用。gRPC 应用不需要注册中心。](/imgs/python/zh-cn/interoperability.svg)

需要保持一致的有两点：**注册中心**一致，应用才能互相发现；**服务定义**一致，应用才能互相理解。如何编写服务定义，取决于你要对接的服务：

| 现有服务 | 协议 | 在 Python 中 | 参见 |
|---|---|---|---|
| Java，由 `.proto` 文件定义 | Triple | IDL 模式：由同一个文件生成代码 | [Java](java/#shared-proto) |
| Java，由 Java 接口定义 | Dubbo | 非 IDL 模式：用 Python 类型编写相同的服务 | [Java](java/#java-interface) |
| Java，由 Java 接口定义 | Triple | 非 IDL 模式，使用 Hessian2 Wrapper | [Java 接口与 Triple](java/#triple-interface) |
| Go，由 `.proto` 文件定义 | Triple | IDL 模式：由同一个文件生成代码 | [Go](go/) |
| 任意语言的 gRPC | Triple | IDL 模式：由同一个文件生成代码 | [gRPC](grpc/) |
| 运行时才知道 | Dubbo，或使用 `hessian2` 的 Triple | 不需要服务定义 | [泛化调用](generic/) |

**对于多种语言共用的新服务，推荐使用 Triple 和 `.proto` 文件。** 表中出现 Dubbo 协议，是因为现有的由 Java 接口定义的服务大多使用它。

## 跨语言传递附加参数 {#attachments}

各语言都能读取其他语言发送的[附加参数](../tutorial/context/)。例如，追踪 ID 可以从 Java 经过 Python 传递到 Go：

| 语言 | 附加到调用 | 在提供者中读取 |
|---|---|---|
| Python | `with dubbo.outgoing({"trace-id": ...}):` | `dubbo.incoming().attachments` |
| Java | `RpcContext.getClientAttachment().setAttachment("trace-id", ...)` | `RpcContext.getServerAttachment().getAttachment("trace-id")` |
| Go | `triple_protocol.AppendToOutgoingContext(ctx, "trace-id", ...)` | `triple_protocol.FromIncomingContext(ctx)` |

键请使用小写，因为 Triple 会把它们作为 HTTP 头发送。

Java 只附加到下一次调用；Python 会附加到代码块中的每次调用，Go 会附加到使用该 context 的每次调用。

Python 提供者还会把收到的附加参数自动传递给它调用的服务。
