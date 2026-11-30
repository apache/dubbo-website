---
description: Call Dubbo Java 3.3 Protobuf and Java-interface services from Node.js
linkTitle: Dubbo Java Interoperability
title: Dubbo Java 3.3 Interoperability
type: docs
weight: 3
---

## Call a Protobuf service

Use the same Proto file in the Java and Node.js projects. Generate the TypeScript service descriptor and point `reference()` at the Java provider's Triple address, or use [application-level discovery](../service-discovery/). Match the group and version on both sides.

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

Implement the example's Proto service on the Java provider, or replace `ExampleService` with the descriptor generated from the provider's Proto file. Use `http://` for cleartext HTTP/2 and `https://` for TLS. For applications that manage their own transport, use `createTripleTransport()` with `createPromiseClient()`. [Node.js Triple transport reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#call-dubbo-java-33-with-protobuf)

## Call a Java interface

A Java provider can expose a service through a Java interface. Declare the wire method name, Java parameter types, and return type with `defineJavaInterface()` and `javaUnary()`. Use `referenceJava()` to create the unary client.

| `encoding` | Transport and encoding |
| --- | --- |
| `"wrapper"` | HTTP/2 Triple Wrapper with Hessian2. The wrapper carries Java parameter types to select overloaded methods by signature. |
| `"http-json"` | HTTP/1.1 `application/json`. The example uses it to call `greet(String)`. |

Dubbo Java 3.3 can use `application/grpc+proto` for both Protobuf IDL and Triple Wrapper. The SDK selects the message layout from the service descriptor and encoding.

Build the examples as described in the [Quick Start](../quick-start/). From the repository root, use JDK 17 or later and Maven to start the Java 3.3.7 provider, then run the client in another terminal.

```sh
mvn -f example/dubbo-node-example/java-provider/pom.xml compile exec:java
```

```sh
pnpm --filter dubbo-node-example client:java wrapper Ada
pnpm --filter dubbo-node-example client:java http-json Ada
```

The client declares the `greet(String)` contract and creates a Wrapper reference as follows.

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

Both modes return `Hello, Ada`. Wrapper mode also invokes `findProfile(long)`. Its Hessian2 schema decodes the DTO's `long` and `List<String>` as a JavaScript `bigint` and array, preserving the value `9007199254740993`. [Java provider and Node.js client source](https://github.com/apache/dubbo-js/tree/dubbo3/example/dubbo-node-example)

Hessian2 schemas also describe nested DTOs and collections such as `Map` and `Set`. Wrapper preserves shared and cyclic references within each argument or reply. [Hessian2 schema reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#hessian2-value-schemas)

## Discover providers through a registry

Set `DUBBO_JAVA_REGISTRY_URL` for the Java process and `DUBBO_REGISTRY_URL` for the Node.js process. Use the same registry, service identity, namespace, and registry group on both sides. Java uses `instance` registration and the `tri` protocol. With local metadata, set `dubbo.application.metadata-service-protocol` to `tri`. With remote metadata, share the metadata center across both runtimes.

For Nacos 3.2, the Node.js address can include `nacosApiVersion=v3`. The Java address uses the Java SDK format. The repository includes regression cases for bidirectional Protobuf calls, registry discovery, and Hessian2 data models. [Java interoperability suite](https://github.com/apache/dubbo-js/tree/dubbo3/packages/dubbo-node-test/java)

With TLS, configure the client trust store in `connection.tls`. A reference can override the trust store or server name through its own `tls` options. [Discovery and TLS reference](https://github.com/apache/dubbo-js/blob/dubbo3/packages/dubbo-node/README.md#tls-for-discovered-services)
