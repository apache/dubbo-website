---
description: 通过应用级服务发现，使用 Triple IDL 或 Triple Wrapper Hessian2 调用 Dubbo Java 3.3 服务
linkTitle: Dubbo Java 互操作
title: Dubbo Java 3.3 互操作
type: docs
weight: 3
---

对支持显式 Content-Type 的 Java 提供者，可按方法选择分帧 JSON、Wrapper 或固定 Hessian2。见[消息格式与滚动升级](../content-type/)。以下默认用法适用于兼容旧版的调用。

Dubbo Java 3.3 与 Node.js 共用 Dubbo 的[应用级服务发现](../service-discovery/)。根据提供者的服务定义选择调用方式。

| 模式 | 契约与编码 | 支持的调用方向 |
| --- | --- | --- |
| Triple IDL | 共用 `.proto`，生成客户端和服务描述符。Triple 通过 HTTP/2 传输 Protobuf 消息。 | Java ↔ Node.js，支持一元和流式 RPC。 |
| Triple Hessian2 | Java 发布接口，Node.js 声明 Java 方法签名，通过 Triple Wrapper 发送 Hessian2 参数。 | Node.js → Java，支持一元 RPC。 |

Node.js 提供者通过 `publish()` 发布 Protobuf IDL 服务，可开启 [HTTP/1.1 JSON 监听](../quick-start/#http-json)，让同一个 IDL 服务接受 ProtoJSON 请求。Dubbo Java 也可通过 HTTP/1.1 `application/json` 提供独立的 Java 接口调用方式，Node.js 消费者用 `contentType: "application/json"` 选择该方式。

## 对齐应用级服务发现配置

两端使用相同的 Nacos 命名空间和注册分组，或者使用同一个 ZooKeeper 注册根路径。服务的全限定名称、服务分组和版本也必须一致。注册中心分组和 RPC 服务分组分别配置。

使用本地元数据时，Java 提供者开启实例注册，并通过 Triple 发布元数据服务。下面是 Java 侧使用 ZooKeeper 的示例配置。

```properties
dubbo.application.name=example-java-provider
dubbo.application.metadata-type=local
dubbo.application.metadata-service-protocol=tri
dubbo.registry.address=zookeeper://127.0.0.1:2181
dubbo.registry.register-mode=instance
dubbo.protocol.name=tri
dubbo.protocol.port=50051
```

Java 消费者可设置 `dubbo.application.service-discovery.migration=FORCE_APPLICATION`，启用纯应用级服务发现。

Node.js 提供者默认使用 `application.metadataType: "local"`。使用远程元数据时，Java 提供者设置 `dubbo.application.metadata-type=remote`，Node.js 提供者设置 `application.metadataType: "remote"`。Java 的 `dubbo.metadata-report.address` 和 Node.js 的 `metadataReport.registry` 指向同一个元数据中心，Node.js 配置填入注册中心 ID。该中心保存接口到应用的映射，以及按修订号索引的远程元数据。

接入 Nacos 3.2 时，Node.js 可用 `apiVersion: "v3"` 选择 HTTP v3，Java 侧继续使用 Java 注册中心客户端的地址格式。两个客户端须能读取同一组实例和元数据。使用 TLS 时，在 `connection.tls` 配置读取本地元数据所需的信任信息。Reference 可单独覆盖业务 RPC 的 TLS 设置。[发现服务的 TLS 配置](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#tls-for-discovered-services)

## Triple IDL 与 Protobuf

从同一个 Proto 文件生成 Java 绑定和 Node.js 描述符。Java 提供者通过 `tri` 协议发布生成的服务，并在 `ServiceConfig` 中设置服务分组和版本。Node.js 消费者通过 `reference()` 创建客户端。下面使用[快速开始](../quick-start/)中的描述符和 ZooKeeper。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";
import { ExampleService } from "./gen/example_dubbo.js";

const app = createDubbo({
  name: "java-idl-consumer",
  registry: zookeeper("127.0.0.1:2181"),
});
const client = app.reference(ExampleService, {
  group: "dubbo",
  version: "1.0.0",
  startup: { mode: "check", timeoutMs: 5000 },
});
try {
  await app.start();
  console.log(await client.say({ sentence: "Ada" }, { timeoutMs: 1000 }));
} finally {
  await app.close();
}
```

Java 调用 Node.js 时，先[通过注册中心启动 Node.js 提供者](../service-discovery/)。在 Java 中为生成的服务接口创建 `ReferenceConfig`，将 `protocol` 设为 `tri`，并设置与提供者一致的分组和版本。示例使用 `dubbo` 和 `1.0.0`。把 Reference 和注册中心加入 `DubboBootstrap` 并启动，再通过 `reference.get()` 获取服务代理发起调用。下文的回归用例使用真实 Java 进程验证两个方向的发现与调用。[互操作用例中的 Java 消费者实现](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node-test/java/src/main/java/org/apache/dubbo/js/interop/DiscoveryMain.java)

直连时在 Node.js Reference 中设置 `target: { url: "http://127.0.0.1:50051" }`。明文 HTTP/2 使用 `http://`，TLS 使用 `https://`。自行管理传输的 Node.js 客户端可通过 `createTripleTransport()` 配合 `createClient()` 创建。[Triple 传输 API](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#call-dubbo-java-33-with-protobuf)

### 区分发现接口名与请求路径

如果 Proto 的 `package` 为 `dubbo.js.wire`，而 `java_package` 为 `org.apache.dubbo.js.interop`，两端生成的服务名可能不同。在 `reference()` 和 `subscribe()` 中使用注册中心里的 Java 接口全名，Node.js 会从元数据读取请求路径。下面两条语句分别用于消费端和提供端，`WireInterop` 是生成的描述符。

```ts
const scope = {
  interfaceName: "org.apache.dubbo.js.interop.WireInterop",
  group: "demo",
  version: "2.1.0",
};
const client = consumer.reference(WireInterop, scope);
provider.publish(WireInterop, implementation, {
  ...scope,
  java: { usePackageAsPath: true },
});
```

发布时默认使用 IDL 服务名。设置 `java: { usePackageAsPath: true }` 后，默认路径使用 `interfaceName`。可以用服务的 `path` 覆盖默认值，用协议的 `contextPath` 添加前缀。例如前缀为 `edge`，路径为 `orders` 时，直连地址为 `tri://127.0.0.1:50051/edge/orders`，方法名由客户端追加。引用的 `path` 可以显式覆盖完整服务路径。

Dubbo Java 3.3.0 和 3.3.7 的应用级发现按通告路径建索引，按接口名查找。两者不同时，Java 消费者可能找不到提供者。若既需要自定义路径又要支持 Java 发现，可显式设置服务的 `java: { discoveryAlias: true }`。这会额外开放并通告不带前缀的接口全名路径。两个入口共享分组、版本、令牌和执行限额。启用前请确认网关规则也覆盖新增入口。

## Triple Wrapper 与 Hessian2

通过发现调用 Java 原生接口时，SDK 会分别处理两种编码的默认路径。例如接口为 `demo.Orders`，Java 通告路径为 `edge/billing`，Wrapper 使用 `edge/billing`，HTTP JSON 使用 `edge/billing/demo.Orders`。只通告单段别名 `billing` 时，上述 Java 版本的 Wrapper 使用接口全名。直连 `tri://` 使用指定的实际路径。自定义 REST 映射请显式设置路径，SDK 不会通过重发业务请求猜测路径。

Java 提供者通过 Triple 发布 Java 接口，并为该协议设置 `dubbo.protocol.serialization=hessian2`。Node.js 通过 `defineJavaInterface()` 和 `java.method()` 声明一元 RPC。 `args` 与 `returns` 中的 Schema 同时决定 JS 类型和 Java 运行时签名。Wrapper 会携带 Java 声明类型及序列化器信息。

Dubbo Java 3.3 的 IDL 和 Wrapper 调用都可使用 `application/grpc+proto`。客户端通过服务描述符或 `defineJavaInterface()` 选择消息格式。

按[快速开始](../quick-start/)构建工作区示例。使用 JDK 17 或更新版本和 Maven 启动 Dubbo Java 3.3.7 的示例提供者。为 Java 提供者和 Node.js 消费者指定同一个 ZooKeeper 地址，即可通过应用级服务发现发起调用。

```sh
DUBBO_JAVA_REGISTRY_URL='zookeeper://127.0.0.1:2181' \
  mvn -f example/dubbo-node-example/java-provider/pom.xml compile exec:java
```

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' \
  pnpm --filter dubbo-node-example client:java wrapper Ada
```

Node.js 客户端通过下面的方式声明 `greet(String)` 并创建托管 Reference。

```ts
import { createDubbo } from "@apachedubbo/dubbo-node";
import { defineJavaInterface, java } from "@apachedubbo/dubbo-node/java";
import { zookeeper } from "@apachedubbo/dubbo-node/zookeeper";

const Profile = java.object("org.apache.dubbo.example.Profile", {
  id: java.long(), tags: java.list(java.string()),
});
const GreetingService = defineJavaInterface("org.apache.dubbo.example.GreetingService", {
  greet: java.method({ args: [java.string()], returns: java.string() }),
  findProfile: java.method({ args: [java.long()], returns: Profile }),
});
const app = createDubbo({ name: "java-consumer", registry: zookeeper("127.0.0.1:2181") });
const client = app.reference(GreetingService, {
  group: "dubbo", version: "1.0.0",
  transport: { hessian: { maxDepth: 32, maxReferences: 2048 } },
  startup: { mode: "check", timeoutMs: 5000 },
});
try {
  await app.start();
  console.log(await client.greet("Ada", { timeoutMs: 1000 }));
  const profile = await client.findProfile(9007199254740993n);
  console.log(profile.id, profile.tags);
} finally {
  await app.close();
}
```

示例返回 `Hello, Ada`，并以 `9007199254740993n` 调用 `findProfile(long)`。直连时可省略两个进程的注册中心环境变量，客户端默认访问 `http://127.0.0.1:50052`。也可以用 `client:java http-json Ada` 调用 Java 提供者的 HTTP/1.1 JSON `greet` 接口。[Java 提供者与 Node.js 客户端源码](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

| Java 数据 | Hessian2 模式下的 Node.js 表示 |
| --- | --- |
| `long` | 用 `bigint` 保留完整的 64 位整数精度。 |
| 嵌套 DTO | 每层用 `java.object` 和实际 Java 类名声明字段 |
| 泛型集合 | 用 `java.list`、`java.set` 和 `java.map` 绑定元素、键、值的 Schema。JS 端用数组、Set 和 Map |
| 共享对象或循环引用 | Wrapper 保留单个参数或返回值内部的对象引用关系。 |

[Hessian2 值类型 schema 参考](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#hessian2-value-schemas)

### 限制 Hessian2 响应

受管 Wrapper 引用配置 `transport.hessian`，直连 `createJavaTransport` 配置 `hessian`。例如 `{ maxDepth: 32, maxCollectionSize: 1024, maxReferences: 2048 }`，分别限制嵌套值深度、每个列表或映射的元素数及每个类的字段数、对象引用表及类表和类型表的容量。默认值依次为 64、65536、65536。外层仍用 `readMaxBytes` 限制报文大小。需要限制类型时，用 `allowedTypes` 列出允许的 DTO、带类型容器和异常的线上完整类型名。空数组拒绝命名类型，省略则不限制名称。

超过预算返回 `ResourceExhausted`，拒绝类型返回 `PermissionDenied`，报文损坏返回 `DataLoss`。检查在 schema 转换之前执行，不影响 HTTP JSON。Java 抛出的异常和作为值正常返回的异常分别处理。

## 复跑互操作用例

构建工作区后，安装 JDK 17 或更新版本、Maven、`protoc`、OpenSSL 和 `curl`，从仓库根目录运行。用例默认使用 Dubbo Java 3.3.7 并在本地启动 ZooKeeper，覆盖双向 Protobuf 调用、本地和远程元数据发现，以及 Hessian2 Java 接口调用。测试说明也包含如何使用启用鉴权的 Nacos 3.2.4 运行用例。

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter @apachedubbo/dubbo-node-test test:interop
```

[Java 互操作测试说明](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node-test#dubbo-java-interoperability)


重载方法使用不同的本地键，例如 `byId: java.method({ name: "find", args: [java.long()], returns: Profile })`。配置写在 `methods.byId`，Java 侧属性保留 `find`。重载使用 Wrapper。JSON 无法表达循环引用，Map 的 JSON 键必须是字符串。递归 DTO 使用 `java.lazy`，精确的 long 使用 `bigint`。
