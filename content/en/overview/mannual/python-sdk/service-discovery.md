---
aliases:
    - /en/docs3-v2/python-sdk/service-discovery/
description: Switch registries, select registration modes and diagnose empty directories or startup failures
linkTitle: Service discovery
title: Discover Python services with ZooKeeper or Nacos
type: docs
weight: 4
---

## Replace a direct URL

From the [quick start](../quick-start/) checkout, start the example dependencies with Docker Compose. The [registry sample](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/04_registry) uses ZooKeeper by default.

```sh
python -m pip install '.[zookeeper,nacos]'
docker compose -f samples/compose.yaml up -d --wait
cd samples/basics/04_registry
python server.py
```

In the same sample directory, run `DUBBO__PROTOCOLS__DUBBO__PORT=20881 python server.py` in a second terminal and `python client.py` in a third. Each response includes a process ID. Stop one server, let the update propagate and rerun the client. Only the remaining process should respond. Random selection can miss an instance in a short run.

For Nacos, run `export DUBBO__REGISTRIES__DEFAULT__ADDRESS=nacos://127.0.0.1:8848` in each terminal and restart the processes. The example also needs gRPC port 9848. When done, stop the processes and run `docker compose -f samples/compose.yaml down` from the repository root.

## Configure an application

Use different application names and the same registry. In each [quick start](../quick-start/) file, replace initialization inside `main()` before `async with app` and move imports to the top of the file. Keep the original implementation and call. Use loopback for a local test and an address reachable by consumers across hosts.

Register the `Hello` implementation on the provider.

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, RegistryConfig, RegistryMode

app = Dubbo(
    application=ApplicationConfig(name="greeter-provider"),
    protocols={"dubbo": ProtocolConfig(host="127.0.0.1", port=20880)},
    registries={"main": RegistryConfig(
        address="nacos://127.0.0.1:8848",
        mode=RegistryMode.INSTANCE,
        use_as_config_center=False,
        timeout=3,
    )},
)
app.export(Hello())
```

Remove the direct URL on the consumer.

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, RegistryConfig, RegistryMode
from greeter import Greeter

app = Dubbo(
    application=ApplicationConfig(name="greeter-client"),
    registries={"main": RegistryConfig(
        address="nacos://127.0.0.1:8848",
        mode=RegistryMode.INSTANCE,
        use_as_config_center=False,
        timeout=3,
    )},
)
greeter = app.refer(Greeter)
```

- `RegistryConfig.mode` overrides `ApplicationConfig.register_mode`. Choose `INSTANCE` for application discovery or `INTERFACE` for interface discovery. The default `ALL` supports both and prefers instances. `register` and `subscribe` control writes and subscriptions. `accepts=("tri",)` publishes only Triple.
- Use a Nacos namespace ID for `namespace`. The registry `group` isolates data. Service `group` and `version` select an interface implementation. Pass `username` and `password` from protected local settings. `ApplicationConfig.version` identifies the application release.
- Set `ReferenceConfig(provided_by=("greeter-provider",))` to name provider applications when interface mappings are missing. For local metadata, verify `metadata_service_protocol` and `metadata_service_port`. Enable `only_use_metadata_v2` only when all consumers support V2. Remote metadata is written before instance registration. Key `metadata_reports` by registry name or share one `metadata_report`.

## Diagnose startup failures or an empty directory

1. Check interface, group, version, protocol and metadata port. Use named references such as `app.refer(Greeter, name="v1", config=ReferenceConfig(version="1.0"))` for multiple versions. Import configuration classes from `dubbo.config`.
2. Checked references wait three seconds by default. Adjust `ConsumerConfig.check_reference_timeout`. On references, `check=False` permits startup without a provider. On registries and metadata reports, it enables background recovery from connection failures. `init=False` defers reference creation and `lazy=True` defers dialing. Invalid settings still fail.
3. `enable_empty_protection=True` preserves the previous set during brief empty notifications for up to 30 seconds by default. It also delays removal of the final provider. Optional registries can use `file` for a private writable SQLite snapshot with a default TTL of 30 seconds. Plan to remove stale interface entries after a crash when using `dynamic=False`.

See [configuration and governance](../configuration/) and the [two-version example](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/10_group_version).
