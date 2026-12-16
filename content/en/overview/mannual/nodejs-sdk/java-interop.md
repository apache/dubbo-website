---
description: Discover and call Dubbo Java 3.3 services from Node.js over Triple IDL or Triple Wrapper with Hessian2
linkTitle: Dubbo Java Interoperability
title: Dubbo Java 3.3 Interoperability
type: docs
weight: 3
---

If the Java provider supports explicit Content-Type selection, choose framed JSON, Wrapper or fixed Hessian2 per method. See [formats and rolling upgrades](../content-type/). The defaults below preserve compatibility with older peers.

Dubbo Java 3.3 and Node.js share [application-level discovery](../service-discovery/). Choose the client API according to how the provider defines its service.

| Mode | Contract and encoding | Supported direction |
| --- | --- | --- |
| Triple IDL | Share a `.proto` file and generate clients and descriptors. Triple carries Protobuf messages over HTTP/2. | Java ↔ Node.js, including unary and streaming RPCs. |
| Triple Hessian2 | Java exports an interface. Node.js declares the Java method signatures and sends Triple Wrapper messages with Hessian2 arguments. | Node.js → Java for unary RPCs. |

A Node.js provider exports Protobuf IDL services with `publish()`. Its optional [HTTP/1.1 JSON listener](../quick-start/#http-json) exposes the same IDL service using ProtoJSON. Dubbo Java can also expose a separate HTTP/1.1 `application/json` path for Java-interface calls. The Node.js Java-interface client selects it with `contentType: "application/json"`.

## Share application-level discovery

Use the same Nacos namespace and registry group or the same ZooKeeper registry root. Match the fully qualified service name, service group, and service version. The registry group and the RPC service group are separate settings.

For local metadata on a Java provider, configure instance registration and the Triple metadata service. The following is a Java-side ZooKeeper example.

```properties
dubbo.application.name=example-java-provider
dubbo.application.metadata-type=local
dubbo.application.metadata-service-protocol=tri
dubbo.registry.address=zookeeper://127.0.0.1:2181
dubbo.registry.register-mode=instance
dubbo.protocol.name=tri
dubbo.protocol.port=50051
```

Set `dubbo.application.service-discovery.migration=FORCE_APPLICATION` on Java consumers to use only application-level discovery.

The Node.js publisher uses `application.metadataType: "local"` by default. For remote metadata, set `dubbo.application.metadata-type=remote` on the Java provider or `application.metadataType: "remote"` on the Node.js provider. Point Java's `dubbo.metadata-report.address` and Node.js's `metadataReport.registry` at the same metadata store, using a registry ID for the Node.js setting. The store holds the interface-to-application mappings and the remote metadata keyed by revision.

For Nacos 3.2, Node.js can select HTTP v3 with `apiVersion: "v3"`. Use the Java registry client's address format on the Java side. Both clients must be able to read the same instance and metadata records. With TLS, configure trust for local metadata reads via `connection.tls`. A Reference can override the TLS settings for its RPC connections. [TLS for discovered services](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#tls-for-discovered-services)

## Triple IDL with Protobuf

Generate Java bindings and the Node.js service descriptor from the same Proto file. On a Java provider, export the generated service with protocol `tri`, and set the service group and version in `ServiceConfig`. The Node.js consumer uses `reference()`. The code below uses the [Quick Start](../quick-start/) descriptor and ZooKeeper.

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

In the reverse direction, run the [Node.js provider with a registry](../service-discovery/). In Java, create a `ReferenceConfig` for the generated service interface, set `protocol` to `tri`, and use the Node.js provider's group and version (`dubbo` and `1.0.0` in the example). Add the reference and registry to `DubboBootstrap` and start it. Use the generated stub obtained from `reference.get()` to call the service. The regression suite below exercises discovery and calls in both directions with real Java processes. [Java consumer implementation in the interoperability suite](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node-test/java/src/main/java/org/apache/dubbo/js/interop/DiscoveryMain.java)

For direct calls, put `target: { url: "http://127.0.0.1:50051" }` on the Node.js reference. Use `http://` for cleartext HTTP/2 and `https://` for TLS. A Node.js client managing its own transport can also use `createTripleTransport()` with `createClient()`. [Triple transport reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#call-dubbo-java-33-with-protobuf)

### Discovery interface and request path

If the Proto `package` is `dubbo.js.wire` and `java_package` is `org.apache.dubbo.js.interop`, the generated service names can differ. Pass the registered Java interface name to `reference()` and `subscribe()`. Node.js obtains the wire path from the service metadata. The following calls run on the respective consumer and provider using the generated `WireInterop` descriptor.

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

The default provider path is the IDL name. Set `java: { usePackageAsPath: true }` to use `interfaceName` instead. A service's `path` overrides either default. The protocol's `contextPath` prefixes business routes. With prefix `edge` and path `orders`, use `tri://127.0.0.1:50051/edge/orders` for direct calls. The client appends the method. A reference can override the full service path with `path`.

Dubbo Java 3.3.0 and 3.3.7 index advertised paths and look up interfaces in application-level discovery. If they differ, Java consumers may see no providers. To keep a custom path and support these consumers, set `java: { discoveryAlias: true }` on the service. This also exposes and advertises the unprefixed interface route. Both routes share the same group, version, token and execution limits. Check ingress rules for both routes before enabling this option.

## Triple Wrapper with Hessian2

For a discovered Java interface such as `demo.Orders` with advertised path `edge/billing`, Wrapper uses `edge/billing` and HTTP JSON uses `edge/billing/demo.Orders`. For a single-segment alias such as `billing`, Wrapper uses the interface name on these Java releases. Direct `tri://` paths are literal. Set an explicit path for a custom REST mapping. The SDK never replays a request to guess a path.

On the Java provider, export the Java interface through Triple and set `dubbo.protocol.serialization=hessian2` on that protocol. On Node.js, describe each unary RPC with `defineJavaInterface()` and `java.method()`. Schemas in `args` and `returns` supply both runtime Java signatures and JS types. For an overloaded Java method, give each signature a distinct JavaScript method name. The wrapper carries the declared Java types and serializer to the provider.

Dubbo Java 3.3 can use `application/grpc+proto` on both the IDL and Wrapper paths. The client chooses the message format through the service descriptor or `defineJavaInterface()`.

Build the workspace example as described in the [Quick Start](../quick-start/). Start the Java 3.3.7 example provider with JDK 17 or later and Maven. Set the same ZooKeeper URL on the Java provider and Node.js consumer to exercise application-level discovery.

```sh
DUBBO_JAVA_REGISTRY_URL='zookeeper://127.0.0.1:2181' \
  mvn -f example/dubbo-node-example/java-provider/pom.xml compile exec:java
```

```sh
DUBBO_REGISTRY_URL='zookeeper://127.0.0.1:2181' \
  pnpm --filter dubbo-node-example client:java wrapper Ada
```

The Node.js client declares `greet(String)` and creates the managed reference as follows.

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

The example returns `Hello, Ada` and also invokes `findProfile(long)` with `9007199254740993n`. To run it with direct URLs, omit the registry variables on both processes. The client defaults to `http://127.0.0.1:50052`. Use `client:java http-json Ada` to exercise the Java provider's HTTP/1.1 JSON `greet` endpoint. [Java provider and Node.js client source](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

| Java data | Node.js representation with Hessian2 |
| --- | --- |
| `long` | Use `bigint` to retain all 64 bits. |
| Nested DTO | Use `java.object` with each concrete Java class name and its field schemas |
| Generic collections | Use `java.list`, `java.set` and `java.map` for element, key and value schemas. Pass arrays, sets and maps |
| Shared objects or cyclic graphs | Wrapper preserves identity within each argument or reply. |

[Hessian2 value schema reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#hessian2-value-schemas)

### Bound Hessian2 replies

On a managed Wrapper reference set `transport.hessian`. For `createJavaTransport` set `hessian`. Use `{ maxDepth: 32, maxCollectionSize: 1024, maxReferences: 2048 }` to bound nested values, each list, map or class definition and the object, class and type tables. Defaults are 64, 65536 and 65536. Keep `readMaxBytes` as the outer wire limit. To restrict typed values, set `allowedTypes` to the exact wire names of all DTOs, typed containers and exceptions the client accepts. An empty array rejects named types. Omitting it leaves names unrestricted.

A budget violation returns `ResourceExhausted`, a rejected type returns `PermissionDenied`, and a malformed reply returns `DataLoss`. The checks apply before schema conversion. They do not change HTTP JSON. A Java exception sent as a failure remains distinct from an exception returned as a value.

## Verify both directions

With the workspace built, install JDK 17 or later, Maven, `protoc`, OpenSSL, and `curl`, and run this from the repository root. The suite defaults to Dubbo Java 3.3.7 and starts ZooKeeper locally. It verifies bidirectional Protobuf calls, discovery with local and remote metadata, and Java-interface calls with Hessian2. The test instructions also cover running against authenticated Nacos 3.2.4.

```sh
pnpm --filter @apachedubbo/protoc-gen-apache-dubbo-es build
pnpm --filter @apachedubbo/dubbo-node-test test:interop
```

[Java interoperability test instructions](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node-test#dubbo-java-interoperability)


Give overloaded methods distinct local names, for example `byId: java.method({ name: "find", args: [java.long()], returns: Profile })`. Configure `methods.byId` locally and use `find` in Java properties. Use Wrapper for overloads and cycles. JSON map keys must be strings. Use `java.lazy` for recursive DTOs and `bigint` for lossless long values.
