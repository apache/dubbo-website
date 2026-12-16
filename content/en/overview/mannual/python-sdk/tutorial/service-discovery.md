---
aliases:
    - /en/docs3-v2/python-sdk/service-discovery/
    - /en/overview/mannual/python-sdk/service-discovery/
description: Register and discover services with ZooKeeper or Nacos, and separate them by version and group.
linkTitle: Service Discovery
title: Service Discovery
type: docs
weight: 5
---

Providers come and go: you add instances under load, replace them with each release, and sometimes one crashes. Consumers can't have a fixed list of addresses. Service discovery solves this with a registry, a server that knows which providers are running.

![Providers register with the registry, which tells consumers the addresses and every change. Consumers call providers directly.](/imgs/python/en/discovery.svg)

- When a provider starts, it registers its address. When it stops, the address is removed.
- When a consumer starts, it gets the addresses of the service it needs. After that, the registry tells it about every change.
- **Calls go directly from consumer to provider.** If the registry is briefly down, consumers go on with the addresses they know.

Dubbo for Python has built-in support for ZooKeeper and Nacos. Other registries can be added as [extensions](../extensibility/#extension-points).

| If you want to | See |
|---|---|
| Let consumers find providers by themselves | [Registries](#registry) |
| Work with applications of both Dubbo 2 and Dubbo 3, or store less data in the registry | [Application-level and interface-level discovery](#mode) |
| Release a change that is not compatible | [Versions and groups](#version-group) |
| Run providers in containers or behind a port mapping | [Registered address](#advertise) |

## Registries {#registry}

First, install support for your registry:

{{< tabpane text=true persist=disabled >}}
{{% tab header="ZooKeeper" %}}
```shell
pip install "apache-dubbo[zookeeper]"
```
{{% /tab %}}
{{% tab header="Nacos" %}}
```shell
pip install "apache-dubbo[nacos]"
```

In versions with `asyncnacos`, `apache-dubbo[nacos]` uses that driver by default. To keep using the official Nacos SDK, install `apache-dubbo[nacos-sdk]` and specify `client=nacos-sdk` on each Nacos address for the registry, configuration center and metadata center, for example `nacos://127.0.0.1:8848?client=nacos-sdk`.

{{% /tab %}}
{{< /tabpane >}}

In the provider, tell the application its name and the address of the registry:

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, RegistryConfig

app = Dubbo(
    # The name that all instances of this application register under
    application=ApplicationConfig(name="greeter-server"),
    # Serve Triple on port 50051
    protocols={"tri": ProtocolConfig(port=50051)},
    # Where to register. "default" is a label of your choice.
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
# The service to register and serve
app.export(GreeterImpl())
```

When this application starts, it serves `Greeter` and then registers it.

In the consumer, give the same registry, and leave out the `url` that you would pass for a direct call:

```python
app = Dubbo(
    application=ApplicationConfig(name="greeter-client"),
    # The same registry as the provider
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
# No url: the providers of Greeter are looked up in the registry
greeter = app.refer(Greeter)
```

By default, the consumer makes sure at startup that there is a provider. It waits up to 3 seconds and then fails, so a missing service is noticed at once rather than with the first call. If two applications call each other, or the order of startup isn't fixed, turn this check off:

```python
from dubbo.config import ReferenceConfig

# Start even if no provider of Greeter is running yet
greeter = app.refer(Greeter, config=ReferenceConfig(check=False))
```

### Nacos and clusters {#address}

The first part of the address selects the registry. The other settings stay the same:

```python
# Nacos, in the namespace with the ID "dev"
RegistryConfig(address="nacos://127.0.0.1:8848", namespace="dev")

# A ZooKeeper cluster of three servers
RegistryConfig(address="zookeeper://zk1:2181,zk2:2181,zk3:2181")
```

## Application-level and interface-level discovery {#mode}

If you have used Dubbo in another language, you may know that there are two ways to register:

- **Interface-level**, from Dubbo 2. Each instance registers every one of its services. An application with 50 services and 100 instances makes 5,000 entries.
- **Application-level**, from Dubbo 3. Each instance registers once, so the same application makes 100 entries. Consumers ask an instance which services it has.

By default, Dubbo for Python uses both, so it works with applications of either kind. The setting is `mode`:

| `mode` | Provider registers | Consumer looks for providers |
|---|---|---|
| `all` (default) | In both ways | At the application level first, then at the interface level |
| `instance` | At the application level | At the application level |
| `interface` | At the interface level | At the interface level |

Once all your applications use application-level discovery, switch to `instance` to keep the registry small:

```python
from dubbo.config import RegistryConfig, RegistryMode

# Register and discover at the application level only
RegistryConfig(address="zookeeper://127.0.0.1:2181", mode=RegistryMode.INSTANCE)
```

The list of services that an instance has is called its metadata. By default, consumers get it from the instance itself. To store it in the registry or in a separate metadata center instead, set `metadata_type` of the [application](../../configuration-reference/#application) to `remote`. Keep the default if Dubbo Go 3.3.2 applications use ZooKeeper, because they can only read metadata from the instance.

## Versions and groups {#version-group}

When a service changes in a way that breaks its consumers, you can't replace all applications at the same moment. Instead, run the old and the new version side by side, and move the consumers one by one.

Give the new provider a version:

```python
from dubbo.config import ProviderConfig

app = Dubbo(
    application=ApplicationConfig(name="greeter-v2"),
    # Another port, if it runs on the same machine as the old version
    protocols={"tri": ProtocolConfig(port=50052)},
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    # The version of all services of this application
    provider=ProviderConfig(version="2.0.0"),
)
```

A consumer only finds providers of the version it asks for. A provider without a version is only found by references without one:

```python
from dubbo.config import ReferenceConfig

# One application may use both versions; a name tells the references apart
# Without a version, this finds the old providers, which have none
old = app.refer(Greeter, name="greeter_old")
v2 = app.refer(Greeter, name="greeter_v2", config=ReferenceConfig(version="2.0.0"))
```

A **group** separates providers in the same way, by `group` instead of `version`. Use it when the implementations aren't older and newer but simply different, for example one for each region.

Interface, group and version together identify a service, as in every Dubbo language.

## Registered address {#advertise}

A provider registers the address of the machine that it runs on. In a container, or behind a port mapping, other machines can't reach that address. Tell the provider which one to register instead:

```shell
# Consumers will connect to 10.0.0.5:30051, whatever the process listens on
DUBBO_IP_TO_REGISTRY=10.0.0.5 DUBBO_PORT_TO_REGISTRY=30051 python server.py
```

In the configuration, these are `advertised_host` and `advertised_port` of the [application](../../configuration-reference/#application). If the application serves several protocols, set `advertised_port` for each [protocol](../../configuration-reference/#protocols).

## Full samples {#samples}

[04_registry](https://github.com/apache/dubbo-python/tree/main/samples/basics/04_registry), [10_group_version](https://github.com/apache/dubbo-python/tree/main/samples/basics/10_group_version)
