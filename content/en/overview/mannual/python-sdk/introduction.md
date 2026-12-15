---
description: "What Dubbo for Python is, what it supports, and how to install it."
linkTitle: Introduction
title: Introduction
type: docs
weight: 1
---

Dubbo for Python is the Python implementation of Apache Dubbo, for building services that call each other. It does the work that calls between services need inside the application: finding providers, spreading calls and handling failures. It also works together with the Dubbo frameworks of other languages and with gRPC.

- **In-process service governance.** Service discovery, load balancing, fault tolerance, routing and limits run in the consumer, without a proxy or gateway.
- **Cross-language interoperability.** The default protocol, Triple, is compatible with gRPC. Applications share the registry with the Dubbo frameworks of other languages and call each other.
- **IDL and non-IDL modes.** Write a `.proto` file (IDL mode), or a Python class with type hints (non-IDL mode).
- **HTTP access.** Browsers and `curl` call services with JSON, and an OpenAPI document describes them.
- **Pythonic.** It runs on asyncio, and its API has type hints. There are no global singletons, and `async with` starts and stops an application.
- **Extensible.** Custom filters are supported, and protocols, registries, serializations and load balancers can be replaced or added.

![Python, Java and Go applications share a registry. Python and Java call each other over Triple or Dubbo, Python and Go over Triple. gRPC applications and Python call each other directly, and browsers call the Python application over HTTP.](/imgs/python/en/ecosystem.svg)

## Scenarios {#scenarios}

| You want to | Start with |
|---|---|
| Build services in Python that find and call each other | [Quick start](../quick-start/) |
| Call services written in Java, Go or gRPC, or be called by them | [Interoperability](../interoperability/) |
| Call services from FastAPI or another web framework | [Web frameworks](../integrations/web-frameworks/) |
| Offer existing services to AI agents as tools | [AI agents](../integrations/ai-agents/) |
| Open a service to browsers and `curl` | [HTTP access](../tutorial/http/) |

## Features {#capabilities}

| Area | Built in |
|---|---|
| [Service definition](../tutorial/service-definition/) | IDL mode (Protobuf), non-IDL mode (Python type hints) |
| Calls | Unary, [server streaming, client streaming, bidirectional streaming](../tutorial/streaming/), [generic](../interoperability/generic/) |
| [Protocols](../tutorial/service-definition/#protocol) | **Triple** (default, recommended): over HTTP/2 and [HTTP/3](../tutorial/http/#http3), compatible with gRPC<br>Dubbo: over TCP, for applications that already use it |
| [HTTP access](../tutorial/http/) | JSON, REST routes, OpenAPI, Swagger UI, ReDoc, CORS |
| [Serialization](../tutorial/service-definition/#serialization) | Protobuf, Hessian2, JSON, MessagePack |
| [Compression](../tutorial/security/#compression) | gzip, deflate, bzip2 |
| [Service discovery](../tutorial/service-discovery/) | ZooKeeper, Nacos; application-level, interface-level |
| [Load balancing](../tutorial/traffic-management/#loadbalance) | Random, round robin, least active, consistent hash |
| [Cluster fault tolerance](../tutorial/traffic-management/#cluster) | Failover, failfast, failsafe, failback, forking, broadcast, available, zone-aware |
| [Routing](../tutorial/traffic-management/#routing) | Tag, condition |
| [Limits](../tutorial/traffic-management/#limits) | Concurrent calls, calls per interval |
| [Configuration](../tutorial/configuration/) | Code, YAML, JSON, `.properties`, environment variables, configuration center, override rules |
| [Security](../tutorial/security/) | TLS, mutual TLS, token |
| [Operation](../tutorial/logging-and-shutdown/) | Logging, access log, lifespan, graceful shutdown |
| [Extensions](../tutorial/extensibility/) | Filters, protocols, registries, serialization, load balancing, and [all other extension points](../tutorial/extensibility/#extension-points) |

## Install {#install}

Dubbo for Python needs Python 3.11 or later, on Linux, macOS or Windows.

{{< tabpane text=true persist=disabled >}}
{{% tab header="pip" %}}
```shell
pip install apache-dubbo
```
{{% /tab %}}
{{% tab header="uv" %}}
```shell
uv add apache-dubbo
```
{{% /tab %}}
{{< /tabpane >}}

This is enough to serve and call services over Triple and Dubbo, with every serialization in the table above. Parts that need a further library are extras. For example, to use ZooKeeper:

```shell
pip install "apache-dubbo[zookeeper]"
```

| Extra | Install it to |
|---|---|
| `zookeeper` | Use ZooKeeper as registry, configuration center or metadata center |
| `nacos` | Use Nacos as registry, configuration center or metadata center |
| `nacos-sdk` | Use the [official Nacos SDK](../tutorial/service-discovery/#registry) with `client=nacos-sdk` on the address |
| `protoc` | Generate code from `.proto` files |
| `http3` | Run Triple over HTTP/3 |
| `properties` | Read `.properties` configuration files |
| `uvloop` | Run on the [uvloop](https://github.com/MagicStack/uvloop) event loop with `uvloop.run(main())`; not available on Windows |

## Where to go next {#next}

- [Quick start](../quick-start/): write a provider and a consumer, then connect them through a registry.
- [Tutorial](../tutorial/): learn one feature at a time.
- [Configuration reference](../configuration-reference/): look up a setting and its default.
- [Architecture](../architecture/): the ideas that the framework is built on.
- [Samples](https://github.com/apache/dubbo-python/tree/main/samples): complete programs that you can run.

Report bugs and request features in the [Apache Dubbo issue tracker](https://github.com/apache/dubbo/issues/new/choose), with the component **Python SDK (apache/dubbo-python)**.
