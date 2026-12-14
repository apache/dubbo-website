---
aliases:
    - /zh/docs3-v2/python-sdk/service-discovery/
    - /zh-cn/docs3-v2/python-sdk/service-discovery/
description: 切换注册中心、选择注册模式并排查空地址和启动失败
linkTitle: 服务发现
title: 用 ZooKeeper 或 Nacos 发现 Python 服务
type: docs
weight: 4
---

## 从直连切换到发现

在[快速开始](../quick-start/)的仓库根目录，用 Docker Compose 启动示例依赖。这个[注册中心示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/04_registry)默认使用 ZooKeeper。

```sh
python -m pip install '.[zookeeper,nacos]'
docker compose -f samples/compose.yaml up -d --wait
cd samples/basics/04_registry
python server.py
```

在同一目录用另一个终端运行 `DUBBO__PROTOCOLS__DUBBO__PORT=20881 python server.py`，第三个终端运行 `python client.py`。响应带有进程 ID。停止一个提供者，等注册变更生效后重跑客户端，应只看到剩下的进程。随机负载均衡下，短时间内不一定能看到所有实例。

切换到 Nacos 时，在每个终端先执行 `export DUBBO__REGISTRIES__DEFAULT__ADDRESS=nacos://127.0.0.1:8848` 再重启各进程。示例还需访问 gRPC 端口 9848。结束后停止示例进程，从仓库根目录运行 `docker compose -f samples/compose.yaml down`。

## 在应用中配置

给两端设置不同的应用名和相同的注册中心。下面分别替换[快速开始](../quick-start/)中两个 `main()` 函数里进入 `async with app` 之前的初始化代码，保留原来的服务实现和调用语句。将新增的 import 放到文件开头。仍在本机运行时可使用回环地址，跨主机时请改为消费者可达的地址。

提供者注册 `Hello` 实现。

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

消费者去掉直连 URL。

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

- `RegistryConfig.mode` 优先于 `ApplicationConfig.register_mode`。`INSTANCE` 按应用发现，`INTERFACE` 按接口发现，默认 `ALL` 同时支持并优先使用实例。`register` 和 `subscribe` 分别控制写入和订阅，`accepts=("tri",)` 只发布 Triple。
- `namespace` 使用 Nacos 命名空间 ID。注册中心 `group` 隔离数据，服务 `group` 和 `version` 选择接口实现。凭证通过本地受保护配置传入 `username` 和 `password`。`ApplicationConfig.version` 是应用版本。
- 缺少接口到应用的映射时，可以设置 `ReferenceConfig(provided_by=("greeter-provider",))` 指定提供者应用。使用本地元数据时核对 `metadata_service_protocol` 和 `metadata_service_port`，仅在所有消费者支持 V2 时启用 `only_use_metadata_v2`。远端元数据先写入再注册实例。多个中心可按注册中心名称配置 `metadata_reports`，或共用 `metadata_report`。

## 启动失败或无可用实例

1. 先查服务名、分组、版本、协议和元数据端口。多个版本分别用 `app.refer(Greeter, name="v1", config=ReferenceConfig(version="1.0"))` 等具名引用。配置类从 `dubbo.config` 导入。
2. 默认检查引用时等待 3 秒，可调 `ConsumerConfig.check_reference_timeout`。引用 `check=False` 允许无实例启动，注册中心或元数据中心的 `check=False` 允许连接失败后后台恢复。`init=False` 延迟创建引用，`lazy=True` 延迟建连。非法配置仍会失败。
3. 需要短期容忍空推送时启用 `enable_empty_protection=True`，默认最多保留 30 秒，也会延后最后一个实例的摘除。可选注册中心可通过 `file` 指向私有可写的 SQLite 快照文件，默认有效期 30 秒。接口注册设为 `dynamic=False` 时，进程崩溃后需处理残留地址。

参见[配置与治理](../configuration/)及[双版本示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/10_group_version)。
