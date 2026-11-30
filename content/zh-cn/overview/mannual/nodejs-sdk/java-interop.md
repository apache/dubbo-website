---
description: 用 Node.js 调用 Dubbo Java 3.3 的 Protobuf 和原生接口服务
linkTitle: 与 Dubbo Java 互通
title: 与 Dubbo Java 3.3 互通
type: docs
weight: 3
---

## 调用 Protobuf 服务

Node.js 与 Java 共用同一份 Proto 定义。生成 TypeScript 服务描述符后，可以在 `reference()` 中指定 Java 提供者的 Triple 地址，也可以用[应用级服务发现](../service-discovery/)获取地址。两侧使用相同的分组和版本。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({ application: { name: "java-idl-consumer" } });
const client = app.reference(ExampleService, {
  url: "http://127.0.0.1:50051",
  group: "dubbo",
  version: "1.0.0",
  check: true,
});

try {
  await app.start();
  console.log(await client.say({ sentence: "Ada" }, { timeoutMs: 1000 }));
} finally {
  await app.close();
}
```

Java 提供者需实现示例 Proto 中的服务，或将 `ExampleService` 换成从该提供者的 Proto 生成的描述符。明文 HTTP/2 使用 `http://`，TLS 使用 `https://`。如果应用自己管理传输，可以使用 `createTripleTransport()` 搭配 `createPromiseClient()`。 [Node.js Triple 传输参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#call-dubbo-java-33-with-protobuf)

## 调用 Java interface

Dubbo Java 也可以直接用 Java interface 暴露服务。Node.js 用 `defineJavaInterface()` 和 `javaUnary()` 声明方法名、Java 参数类型和返回类型，再用 `referenceJava()` 调用一元方法。

| `encoding` | 传输与编码 |
| --- | --- |
| `"wrapper"` | HTTP/2 Triple Wrapper 与 Hessian2。Wrapper 携带 Java 参数类型，因此可按签名区分重载。 |
| `"http-json"` | HTTP/1.1 `application/json`。示例用它调用单参数的 `greet(String)`。 |

对于 Protobuf IDL 和 Triple Wrapper，Dubbo Java 3.3 都可使用 `application/grpc+proto`。SDK 根据服务描述符和编码模式选择消息布局。

先完成[快速开始](../quick-start/)中的构建。在仓库根目录使用 JDK 17 或以上版本和 Maven 启动 Java 3.3.7 示例，再在另一个终端运行客户端。

```sh
mvn -f example/dubbo-node-example/java-provider/pom.xml compile exec:java
```

```sh
pnpm --filter dubbo-node-example client:java wrapper Ada
pnpm --filter dubbo-node-example client:java http-json Ada
```

客户端的 `greet(String)` 契约和 Wrapper 引用如下。

```ts
import { createDubbo, defineJavaInterface, javaUnary } from "@apachedubbo/dubbo-node";

const GreetingService = defineJavaInterface("org.apache.dubbo.example.GreetingService", {
  greet: javaUnary<[name: string], string>({
    method: "greet",
    parameterTypes: ["java.lang.String"],
    returnType: "java.lang.String",
  }),
});

const app = createDubbo({ application: { name: "java-example-consumer" } });
const client = app.referenceJava(GreetingService, {
  url: "http://127.0.0.1:50052",
  group: "dubbo",
  version: "1.0.0",
  encoding: "wrapper",
  check: true,
});

try {
  await app.start();
  console.log(await client.greet("Ada", { timeoutMs: 1500 }));
} finally {
  await app.close();
}
```

两种模式都返回 `Hello, Ada`。Wrapper 模式还会调用 `findProfile(long)`，通过 Hessian2 schema 将 DTO 中的 `long` 和 `List<String>` 解码为 JS 的 `bigint` 和数组，保留数值 `9007199254740993`。 [Java 提供者和 Node.js 客户端源码](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

Hessian2 schema 还可描述嵌套 DTO 和 `Map`、`Set` 等集合。Wrapper 会保留每个参数或返回值内部的共享与循环引用。 [Hessian2 schema 参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#hessian2-value-schemas)

## 通过注册中心互相发现

在 Java 进程中设置 `DUBBO_JAVA_REGISTRY_URL`，在 Node.js 进程中设置 `DUBBO_REGISTRY_URL`。两侧使用同一个注册中心及相同的服务身份、命名空间和注册分组。Java 使用 `instance` 注册模式和 `tri` 协议。本地元数据模式下将 `dubbo.application.metadata-service-protocol` 设为 `tri`，远端元数据模式下共用元数据中心。

Nacos 3.2 的 Node.js 地址可带 `nacosApiVersion=v3`。Java 地址使用 Java SDK 格式。双向 Protobuf 调用、注册发现和 Hessian2 数据模型的回归入口随仓库提供。 [Java 互操作回归](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node-test/java)

使用 TLS 时，在 `connection.tls` 配置客户端信任库。需要覆盖信任库或服务端名称时，可在单个引用的 `tls` 选项中配置。 [服务发现与 TLS 参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#tls-for-discovered-services)
