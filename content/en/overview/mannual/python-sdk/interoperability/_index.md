---
description: "Call Java, Go and gRPC services from Python, and Python services from them."
linkTitle: Interoperability
title: Interoperability
type: docs
weight: 4
no_list: true
---

In many companies, the core services are written in Java or Go, while data processing, algorithms and AI applications are written in Python. Often, an HTTP interface is built between the two, with addresses, access rules and documentation of its own.

With Dubbo, you don't need it. Python applications join the services that you already have, call Java, Go and gRPC applications directly, and are called by them. Normally, nothing changes on their side: to them, a Python provider or consumer looks like any other.

![Java, Python and Go applications share one registry. Python and Java call each other over Triple or Dubbo, Python and Go over Triple. gRPC applications need no registry.](/imgs/python/en/interoperability.svg)

Two things must match: the **registry**, so that the applications find each other, and the **service definition**, so that they understand each other. How you write the definition depends on the service that you have:

| The existing service | Protocol | In Python | See |
|---|---|---|---|
| Java, defined in a `.proto` file | Triple | IDL mode: code generated from the same file | [Java](java/#shared-proto) |
| Java, defined by a Java interface | Dubbo | Non-IDL mode: the same service with Python types | [Java](java/#java-interface) |
| Go, defined in a `.proto` file | Triple | IDL mode: code generated from the same file | [Go](go/) |
| gRPC in any language | Triple | IDL mode: code generated from the same file | [gRPC](grpc/) |
| Not known until the program runs | Dubbo, or Triple with `hessian2` | No definition | [Generic Calls](generic/) |

**For new services that several languages share, use Triple and a `.proto` file.** The Dubbo protocol appears in the table because most existing services with a Java interface use it.

## Pass attachments between languages {#attachments}

Each language reads the [attachments](../tutorial/context/) that another one sends. For example, a trace ID can go from Java through Python to Go:

| Language | Attach to a call | Read in a provider |
|---|---|---|
| Python | `with dubbo.outgoing({"trace-id": ...}):` | `dubbo.incoming().attachments` |
| Java | `RpcContext.getClientAttachment().setAttachment("trace-id", ...)` | `RpcContext.getServerAttachment().getAttachment("trace-id")` |
| Go | `triple_protocol.AppendToOutgoingContext(ctx, "trace-id", ...)` | `triple_protocol.FromIncomingContext(ctx)` |

Write the keys in lowercase, because Triple sends them as HTTP headers.

Java attaches to the next call only. Python attaches to every call in the block, and Go to every call with the context.

A Python provider also passes on what it received to the services that it calls. In Java and Go, do this in your code.
