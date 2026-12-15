---
aliases:
    - /zh/docs3-v2/python-sdk/custom-serialization/
    - /zh-cn/docs3-v2/python-sdk/custom-serialization/
    - /zh-cn/overview/mannual/python-sdk/custom-serialization/
description: 按服务、方法和单次调用选择 Content-Type，注册自定义 IDL 编解码器
linkTitle: Triple Content-Type
title: 选择 Triple 消息格式和自定义编码
type: docs
weight: 12
---

按[快速开始](../../quick-start/)安装支持 Content-Type 的 Dubbo Python。下面的文件同时运行提供者和消费者，通过本机随机端口调用两次 `getOrder`。第一次使用 Hessian2 Wrapper，第二次临时切换为普通 HTTP JSON。执行 `python orders.py` 应依次输出 `order 42` 和 `order 43`。

```python
import asyncio
import dubbo
from dubbo.config import (
    ApplicationConfig, MethodConfig, ProtocolConfig, ReferenceConfig, ServiceConfig,
)

@dubbo.service("example.Orders")
class Orders:
    @dubbo.method("getOrder")
    async def get_order(self, number: str) -> str:
        return "order " + number

async def main():
    server = dubbo.Dubbo(
        application=ApplicationConfig(name="orders"),
        protocols={"tri": ProtocolConfig(host="127.0.0.1", port=0)},
    )
    server.export(Orders(), config=ServiceConfig(
        serialization="hessian2",
        content_types=("application/grpc+proto", "application/triple+wrapper", "application/json"),
    ))
    async with server:
        address = next(u for u in server.exported_urls if u.protocol == "tri")
        client = dubbo.Dubbo(application=ApplicationConfig(name="checkout"))
        orders = client.refer(Orders, url=str(address), config=ReferenceConfig(
            serialization="hessian2",
            content_type="application/triple+wrapper",
            methods={"getOrder": MethodConfig(timeout=0.25, retries=0)},
        ))
        async with client:
            print(await orders.get_order("42"))
            with dubbo.outgoing(content_type="application/json"):
                print(await orders.get_order("43"))

asyncio.run(main())
```

## 根据契约选格式

| Content-Type | 消息格式 | 适用契约 |
| --- | --- | --- |
| `application/grpc`、`application/grpc+proto` | gRPC 二进制帧 | IDL 直接编码 Protobuf 消息，Java 接口沿用 Wrapper。仅凭请求头无法区分 |
| `application/grpc+json` | gRPC 帧内的 JSON | IDL 的 ProtoJSON，或签名无歧义的 Java 一元方法 |
| `application/json` | HTTP 一元 POST | IDL 的 ProtoJSON 或 Java 参数的 JSON 映射 |
| `application/proto` | HTTP 一元 POST | IDL 的裸 Protobuf 消息 |
| `application/triple+wrapper` | 带参数类型和序列化标识的 Wrapper | Java 一元接口。两端需支持包内的序列化方式 |
| `application/triple+hessian2` | 使用 Hessian2 的 Wrapper，不带媒体参数 | Java 一元接口。需要独立声明此类型 |
| `application/vnd.triple.<name>` | 自定义 HTTP 一元 POST | IDL，两端安装匹配的编解码器 |

Java JSON 按参数数量映射，零个传 `[]`，一个传值本身，多个传有序数组，void 返回 `null`。重载方法使用 Wrapper 传递精确参数类型。Python 的显式 Wrapper 使用 Hessian2，接受历史标识 `hessian4`。Java 原生客户端发送裸 HTTP 时要求一元 Protobuf 方法。

## 限制格式与逐步升级

- 提供端将 `TripleConfig`（放在 `ProtocolConfig.triple`）、`ProviderConfig`、`ServiceConfig` 和 `MethodConfig` 的 `content_types` 与方法契约取交集。空交集会导致导出失败。显式允许普通 HTTP 格式可启用默认映射，显式关闭 REST 或默认映射会移除这些格式。
- 消费端按照单次 `dubbo.outgoing`、方法、引用、消费者的优先级选择 `content_type`。方法键使用远端名称 `getOrder`。URL 参数为 `tri.content-types` 和 `tri.content-type`，多个值用逗号分隔，查询字符串里的 `+` 写成 `%2B`。
- 默认使用 HTTP/2。仅提供 HTTP/1.1 的 JSON 端点可设置 `ReferenceConfig(http_version="1.1", content_type="application/json")`。分帧调用需使用多路复用传输。
- 先让提供者同时发布原格式和新格式，再切换调用方。发现模式在负载均衡前匹配服务、方法和传输能力。无声明的旧实例仍可用默认二进制格式，显式 Wrapper 还需匹配 Hessian2 声明。没有兼容实例时本地报 `FAILED_PRECONDITION`。直连可能缺少元数据，需要预先确认对端能力。失败不会自动换格式重发。

## 自定义 IDL 编解码器

两端都在启动前注册以下类。示例将单个 Protobuf 消息编码为 Base64，适合观察字节转换。使用[生成的 IDL 服务](../service-definition/#protobuf)中的一元方法，不能用于上面的 Java 接口。

```python
import base64
from dubbo.extension import extensions
from dubbo.protocol.triple import TripleCodec

class Base64Codec:
    content_type = "application/vnd.triple.base64"

    def encode(self, message):
        return base64.b64encode(message.SerializeToString())

    def decode(self, data, message_type):
        raw = base64.b64decode(data, validate=True)
        if base64.b64encode(raw) != data:
            raise ValueError("invalid Base64")
        return message_type.FromString(raw)

extensions.register(TripleCodec, "base64", Base64Codec)
```

提供者传入 `ServiceConfig(content_types=("application/grpc+proto", Base64Codec.content_type))`，消费者传入 `ReferenceConfig(content_type=Base64Codec.content_type)`。打包为插件时使用 `apache_dubbo.triple_codec` 入口点。后缀匹配 `[a-z][a-z0-9-]{0,47}`，不兼容的升级改用新后缀。参见[Java SPI](../../../java-sdk/tasks/protocols/triple/content-type/)。
