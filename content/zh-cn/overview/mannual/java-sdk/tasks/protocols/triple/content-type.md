---
description: 按契约选择分帧和普通 HTTP 消息，配置方法级编码并在混合版本集群中升级
linkTitle: 消息格式与互通
title: 为 Triple 服务选择 Content-Type
type: docs
weight: 5
---

本页对应 [Dubbo Java 3.3.8](https://github.com/apache/dubbo/tree/3.3.8)。使用包含 `setContentTypes` 和 `setContentType` 的构建。3.3.0 和 3.3.7 发布包没有这些新配置和 `TripleCodec` 扩展。与旧服务互通时，保留默认二进制路径。

## 只把一个方法切换为 ProtoJSON

假设已有 [Protobuf IDL 服务](../idl/)，生成的 Java 方法名为 `sayHello`。在服务导出前调用 `TripleFormats.provider(service)`，在消费端创建代理前调用 `TripleFormats.consumer(reference)`。服务端接受四种格式，消费端只有 `sayHello` 改用分帧 JSON。其他方法继续用二进制。若已有方法配置，将下面的项合入原列表。

```java
import java.util.Collections;
import org.apache.dubbo.config.MethodConfig;
import org.apache.dubbo.config.ReferenceConfig;
import org.apache.dubbo.config.ServiceConfig;

class TripleFormats {
    static void provider(ServiceConfig<?> service) {
        service.setContentTypes("application/grpc+proto", "application/grpc+json",
                "application/json", "application/proto");
    }

    static void consumer(ReferenceConfig<?> reference) {
        reference.setProtocol("tri");
        reference.setContentType("application/grpc+proto");
        MethodConfig method = new MethodConfig();
        method.setName("sayHello");
        method.setContentType("application/grpc+json");
        reference.setMethods(Collections.singletonList(method));
    }
}
```

使用 HTTP/2 调用一次 `sayHello` 和另一个方法。在客户端或网关核对请求的 Content-Type，前者是 `application/grpc+json`，后者是 `application/grpc+proto`。如果只需一种默认格式，省略 `MethodConfig` 即可。

## 按接口选择

| Content-Type | 消息格式 | 适用契约 |
| --- | --- | --- |
| `application/grpc`、`application/grpc+proto` | gRPC 二进制帧 | IDL 直接编码 Protobuf 消息，Java 接口沿用 Wrapper。仅凭请求头无法区分 |
| `application/grpc+json` | gRPC 帧内的 JSON | IDL 的 ProtoJSON，或签名无歧义的 Java 一元方法 |
| `application/json` | HTTP 一元 POST | IDL 的 ProtoJSON 或 Java 参数的 JSON 映射 |
| `application/proto` | HTTP 一元 POST | IDL 的裸 Protobuf 消息 |
| `application/triple+wrapper` | 带参数类型和序列化标识的 Wrapper | Java 一元接口。两端需支持包内的序列化方式 |
| `application/triple+hessian2` | 使用 Hessian2 的 Wrapper，不带媒体参数 | Java 一元接口。需要独立声明此类型 |
| `application/vnd.triple.<name>` | 自定义 HTTP 一元 POST | IDL，两端安装匹配的编解码器 |

[Java 接口](../interface/)需要重载或保留参数类型时使用 Wrapper。下面分别配置提供者和消费者。固定 Hessian2 仍然有 Wrapper 包，不能将裸 `application/hessian2` 当成等价请求。选择 `application/triple+wrapper` 时，可选的 `serialization=hessian2` 必须与包内标识一致，兼容原有 `hessian4` 标识。

```java
service.setContentTypes("application/grpc+proto", "application/triple+wrapper",
        "application/triple+hessian2");
reference.setContentType("application/triple+hessian2");
```

对提供普通 HTTP 映射的**一元 Protobuf 服务**，Java 消费端也可以选择 HTTP/1.1。下例放在独立引用上，省略前面的分帧方法覆盖，保留已有其他参数。HTTP 版本和消息格式分别配置。Java 原生客户端调用 Java 接口时请选择分帧 JSON 或 Wrapper。

```java
reference.setContentType("application/json");
reference.setParameters(Collections.singletonMap("tri.http-version", "1.1"));
```

## 配置层级与发布顺序

- 提供者对 `TripleConfig`、`ProviderConfig`、`ServiceConfig` 和 `MethodConfig` 的 `setContentTypes(...)` 取交集，并根据方法签名、流式类型和 REST 可用性剔除不适用的格式。重载共享可用格式。空集合导致导出失败。原始服务参数 `tri.content-types` 使用逗号分隔。
- 消费者按单次调用、方法、引用、`ConsumerConfig`、`TripleConfig` 的顺序查找 `setContentType` 对应的选择。原始键为 `tri.content-type`，方法键如 `sayHello.tri.content-type`。若在目录选址前已持有 `Invocation`，可用 `invocation.put("tri.content-type", "application/grpc+json")` 指定这次调用。直接写 HTTP 头不会选择编码器，冲突的头会报错。
- 先发布兼容旧格式的提供者，再检查应用级发现元数据。`tri.content-types` 表示服务并集，`.h1` 和 `.h2` 表示传输子集，更严格的方法有 `SayHello.tri.content-types` 等键。独立的 HTTP/1.1 端口用 `tri.http1.port` 通告。显式 Wrapper 和固定 Hessian2 还需要 `tri.serializations=hessian2`。
- 逐步切换引用。每次尝试在路由之后、负载均衡之前过滤不兼容的实例。没有声明的旧实例仍可用于默认 HTTP/2 二进制路径。跨组聚合要求每组都有兼容副本。直连无法依赖注册中心检查，请先确认对端。响应格式错误不会触发换格式重发。回滚时先恢复消费者的默认格式，再收窄提供者列表。

## 自定义一元编解码器

实现 [TripleCodec](https://github.com/apache/dubbo/blob/3.3.8/dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleCodec.java) 的 `mediaType`、`encode` 和 `decode`。例如[这个 Base64 实现](https://github.com/apache/dubbo-js/blob/dubbo3-3.0.0/packages/dubbo-node-test/java/src/codec/Base64Codec.java)返回 `application/vnd.triple.base64`。在双方 classpath 的 `META-INF/dubbo/org.apache.dubbo.rpc.protocol.tri.TripleCodec` 注册以下映射。

```properties
base64=org.apache.dubbo.js.interop.Base64Codec
```

服务端调用 `service.setContentTypes("application/grpc+proto", "application/vnd.triple.base64")`，消费端使用 `reference.setContentType("application/vnd.triple.base64")`。后缀应匹配 `[a-z][a-z0-9-]{0,47}`，必须与本地注册名和编解码器报告的完整类型相符。扩展只处理一元 IDL POST，不兼容版本要换名称。

跨语言示例见 [Node.js](../../../../../nodejs-sdk/content-type/)、[Python](../../../../../python-sdk/custom-serialization/) 和[浏览器预检](../../../../../web-sdk/deployment/)。

## 排查消息大小和版本匹配

3.3.8 从全局配置读取 `dubbo.protocol.triple.max-message-size`（字节）。例如在 `dubbo.properties` 写入 `dubbo.protocol.triple.max-message-size=4194304` 将上限设为 4 MiB。压缩消息还要检查解压后的大小。若代理与服务端的头或版本匹配行为不一致，核对 `dubbo.rpc.tri.support-no-lower-header`、`dubbo.rpc.tri.ignore-1.0.0-version` 和 `dubbo.rpc.tri.resolve-fallback-to-default` 的全局值。
