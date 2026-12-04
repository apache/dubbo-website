---
description: "用 Dubbo 调用 gRPC 服务，以及让 gRPC 调用 Dubbo 服务。"
linkTitle: gRPC
title: gRPC
type: docs
weight: 3
---

Triple 兼容 gRPC，因此 **gRPC 应用既不需要 Dubbo，也不需要注册中心，就可以参与调用。**

双方共用 `.proto` 文件。在 Python 中，由它[生成 Dubbo 使用的代码](../../tutorial/service-definition/#protobuf)。

这既适用于新系统，也适用于已有的系统。团队可以把 gRPC 服务端迁移到 Dubbo 而不改动客户端，也可以让 Dubbo 应用直接使用保持原样的 gRPC 服务端。

## 概念对应关系 {#mapping}

两者在网络上的格式相同，因此互通的不只是消息。gRPC 的以下概念在 Dubbo 中都有对应，并且在两个方向上都能配合工作：

| gRPC | Dubbo Python |
|---|---|
| 一元调用、服务端流、客户端流、双向流 | [同样的四种调用](../../tutorial/streaming/) |
| 状态码、消息和详情 | `RpcError`，[状态码](../../tutorial/errors-and-timeouts/#fail)和消息相同。详情在 `TripleError.details` 中，该类来自 `dubbo.protocol.triple` |
| 截止时间（deadline） | [`timeout`](../../tutorial/errors-and-timeouts/#timeouts)。剩余时间会随调用传输，用完后对方也会停止处理。流式调用参见[限制流式调用的时间](../../tutorial/errors-and-timeouts/#stream-timeout) |
| 请求的 metadata | 发送的[附加参数](../../tutorial/context/) |
| 尾部 metadata（trailing metadata） | 随结果返回的附加参数 |
| 拦截器 | [过滤器](../../tutorial/extensibility/#filters) |
| channel 和 stub | [`app.refer()`](../../quick-start/#consumer) |
| channel 凭证（credentials） | [`TLSConfig`](../../tutorial/security/#tls)。地址仍然以 `tri://` 开头 |

没有对应关系的，是 gRPC 交给运行环境处理的部分。gRPC 客户端不了解 Dubbo 的注册中心，因此需要一个地址，例如提供者前面的负载均衡器的地址。同一个提供者的 Dubbo 消费者仍然使用注册中心，并自行选择提供者。

## 让 gRPC 客户端调用 Dubbo 提供者 {#server}

通过 Triple 提供服务即可，这也是默认协议。不需要为 gRPC 做额外设置，客户端直接使用提供者的地址：

```python
# 普通的 gRPC 客户端，没有使用 Dubbo
async with grpc.aio.insecure_channel("127.0.0.1:50051") as channel:
    stub = GreeterStub(channel)
    reply = await stub.SayHello(HelloRequest(name="gRPC"))
```

## 调用 gRPC 服务端 {#client}

把它的地址交给 Dubbo 消费者：

```python
# 127.0.0.1:50052 是普通的 gRPC 服务端
greeter = app.refer(Greeter, url="tri://127.0.0.1:50052")

async with app:
    reply = await greeter.say_hello(HelloRequest(name="Dubbo"))
```

引用的配置，例如 `timeout`、`retries` 和 `filters`，与调用其他提供者时一样有效。如果有多个服务端，可以列出它们的地址，Dubbo 会把调用分散到这些服务端：

```python
from dubbo.config import ReferenceConfig

greeter = app.refer(
    Greeter,
    config=ReferenceConfig(urls=("tri://10.0.0.5:50052", "tri://10.0.0.6:50052")),
)
```

## 使用 gRPC 工具 {#tools}

gRPC 的工具同样可以使用。这些工具依赖两个默认关闭的服务，需要时请开启：

```python
from dubbo.config import ProtocolConfig, TripleConfig

ProtocolConfig(
    port=50051,
    triple=TripleConfig(
        # 响应健康检查，例如 Kubernetes 的探针
        health_enabled=True,
        # 允许工具查询有哪些服务和方法
        reflection_enabled=True,
    ),
)
```

例如，用 [grpcurl](https://github.com/fullstorydev/grpcurl) 列出提供者的服务，并检查它的健康状态：

```shell
grpcurl -plaintext 127.0.0.1:50051 list
grpcurl -plaintext 127.0.0.1:50051 grpc.health.v1.Health/Check
```

## 完整示例 {#samples}

[interop/grpc](https://github.com/apache/dubbo-python/tree/main/samples/interop/grpc)
