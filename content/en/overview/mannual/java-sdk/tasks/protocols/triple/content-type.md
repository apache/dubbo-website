---
description: Choose gRPC framing or plain HTTP, configure individual methods and upgrade mixed clusters
linkTitle: Message formats and interoperability
title: Select a Content-Type for Triple services
type: docs
weight: 5
---

Use a build of the [Dubbo Java 3.3 development branch](https://github.com/apache/dubbo/pull/16702) that includes `setContentTypes` and `setContentType`. Releases 3.3.0 and 3.3.7 do not include these settings or the `TripleCodec` extension. Keep the default binary path for older peers.

## Switch one method to ProtoJSON

Start with a [Protobuf IDL service](../idl/) whose generated Java method is `sayHello`. Call `TripleFormats.provider(service)` before export and `TripleFormats.consumer(reference)` before creating the consumer proxy. The provider accepts four formats. Only `sayHello` uses framed JSON on the consumer. Other methods keep binary encoding. If methods are already configured, merge the entry into that list.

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

Call `sayHello` and another method over HTTP/2. Inspect Content-Type on the client or gateway. Expect `application/grpc+json` for the first and `application/grpc+proto` for the second. Omit `MethodConfig` for a single reference default.

## Match the contract

| Content-Type | Body | Contract |
| --- | --- | --- |
| `application/grpc` or `application/grpc+proto` | Binary gRPC frames | Protobuf messages for IDL, legacy Wrapper for Java interfaces. The header alone cannot distinguish them |
| `application/grpc+json` | JSON inside gRPC frames | ProtoJSON for IDL or unambiguous unary Java methods |
| `application/json` | Unary HTTP POST | ProtoJSON for IDL or JSON arguments for Java methods |
| `application/proto` | Unary HTTP POST | Bare Protobuf messages for IDL |
| `application/triple+wrapper` | Wrapper carrying argument types and a serializer identifier | Unary Java interfaces with a shared serializer |
| `application/triple+hessian2` | Hessian2 Wrapper without media parameters | Unary Java interfaces. Advertise this type separately |
| `application/vnd.triple.<name>` | Custom unary HTTP POST | IDL with matching codecs installed on both peers |

Use Wrapper for [Java interfaces](../interface/) with overloads or explicit parameter types. Configure the provider and consumer separately as shown below. Fixed Hessian2 still carries a Wrapper. Bare `application/hessian2` is incompatible. The optional `serialization=hessian2` parameter on `application/triple+wrapper` must match the envelope, including support for the historical `hessian4` alias.

```java
service.setContentTypes("application/grpc+proto", "application/triple+wrapper",
        "application/triple+hessian2");
reference.setContentType("application/triple+hessian2");
```

For a **unary Protobuf service** with a plain HTTP mapping, a native Java consumer can select HTTP/1.1. Use a separate reference without a framed method override and preserve any other existing parameters. Configure HTTP version independently of the format. For Java interface calls from the native Java client, use framed JSON or Wrapper.

```java
reference.setContentType("application/json");
reference.setParameters(Collections.singletonMap("tri.http-version", "1.1"));
```

## Configuration and rollout order

- Providers intersect `setContentTypes(...)` on `TripleConfig`, `ProviderConfig`, `ServiceConfig` and `MethodConfig`. The method signature, streaming mode and REST availability further restrict formats. Overloads share a common set. An empty set fails export. The raw service parameter `tri.content-types` is comma-separated.
- Consumer priority runs from call to method, reference, `ConsumerConfig` and `TripleConfig`. The raw key for `setContentType` is `tri.content-type`, or `sayHello.tri.content-type` for a method. Code with access to the `Invocation` before directory selection can use `invocation.put("tri.content-type", "application/grpc+json")` for that call. An HTTP header alone does not select a codec. A conflicting header fails the call.
- Deploy providers with old formats enabled. Inspect application discovery metadata. `tri.content-types` is the service union. The `.h1` and `.h2` variants give transport subsets. Narrower methods add keys such as `SayHello.tri.content-types`. Advertise a separate HTTP/1.1 port with `tri.http1.port`. Explicit Wrapper and fixed Hessian2 also require `tri.serializations=hessian2`.
- Switch references gradually. Each attempt filters incompatible replicas after routing and before balancing. Older instances without declarations can still serve default HTTP/2 binary calls. A cross-group merge needs a compatible replica in every group. Check direct peers yourself. A response mismatch does not trigger a resend in another format. To roll back, restore consumer defaults before narrowing provider lists.

## Extend unary HTTP encoding

Implement `mediaType`, `encode` and `decode` on [TripleCodec](https://github.com/apache/dubbo/blob/3.3/dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleCodec.java). This [Base64 example](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node-test/java/src/codec/Base64Codec.java) reports `application/vnd.triple.base64`. Register the following mapping in `META-INF/dubbo/org.apache.dubbo.rpc.protocol.tri.TripleCodec` on both classpaths.

```properties
base64=org.apache.dubbo.js.interop.Base64Codec
```

Use `service.setContentTypes("application/grpc+proto", "application/vnd.triple.base64")` on the provider and `reference.setContentType("application/vnd.triple.base64")` on the consumer. The suffix must match `[a-z][a-z0-9-]{0,47}`, the local registration key and the codec's declared media type. This extension handles unary IDL POSTs only. Choose a new name for incompatible revisions.

See [Node.js](../../../../../nodejs-sdk/content-type/), [Python](../../../../../python-sdk/custom-serialization/) and [browser preflight](../../../../../web-sdk/deployment/).

## Check message limits and version matching

The 3.3 development branch reads `dubbo.protocol.triple.max-message-size` in bytes from global configuration. For example, set `dubbo.protocol.triple.max-message-size=4194304` in `dubbo.properties` for a 4 MiB limit. Check decompressed sizes too. For header or service version mismatches compare the global values of `dubbo.rpc.tri.support-no-lower-header`, `dubbo.rpc.tri.ignore-1.0.0-version` and `dubbo.rpc.tri.resolve-fallback-to-default`.
