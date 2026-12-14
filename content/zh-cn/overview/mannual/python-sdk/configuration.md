---
description: 理解配置优先级、调用预算、路由、认证和可观测性
linkTitle: 配置与治理
title: 配置 Python 应用和调用策略
type: docs
weight: 5
---

## 让一个方法只尝试一次

沿用[快速开始](../quick-start/)的 `example.Greeter`，按[服务发现](../service-discovery/)为提供者配置 ZooKeeper。将下列内容保存为 `client.yaml`。默认轮询并允许一次额外重试，`greet` 单独指定 250 毫秒且不重试。**Python 类型化配置中的超时用秒表示**，方法名称使用线上的名称。

```yaml
application:
  name: greeter-client
registries:
  main:
    address: zookeeper://127.0.0.1:2181
consumer:
  loadbalance: roundrobin
  retries: 1
  references:
    example.Greeter:
      methods:
        greet:
          retries: 0
          timeout: 0.25
```

在 `greeter.py` 旁保存下面的客户端，在同一目录执行。请求携带灰度标签，标签匹配取决于已发布的[路由规则](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/13_routing)。

```python
import asyncio
from pathlib import Path

import dubbo
from dubbo.config import MetricsConfig, TracingConfig
from greeter import Greeter

async def run():
    app = dubbo.Dubbo(
        Path("client.yaml"),
        metrics=MetricsConfig(enabled=True, buckets_ms=(10, 100, 250), percentiles=(0.5, 0.95)),
        tracing=TracingConfig(enabled=True, baggage_fields=("tenant",)),
    )
    greeter = app.refer(Greeter)
    async with app:
        with dubbo.outgoing({"dubbo.tag": "gray"}):
            print(await greeter.greet("Ada"))
        print(app.prometheus())

asyncio.run(run())
```

## 判断哪个配置生效

1. 多个文件或字典按传入顺序合并。支持 YAML、JSON 和安装 `.[properties]` 后的 properties。配置中心先加载共享条目，再加载应用分组条目。之后依次应用环境变量、`Dubbo(...)` 关键字参数、`export` 或 `refer` 的局部配置。例如 `DUBBO__APPLICATION__NAME=checkout` 覆盖文件中的应用名。
2. 字典按键合并，`None` 表示继承，合法的 `0` 和 `False` 保留。用 `providers={"fast": ProviderConfig(timeout=1)}` 定义命名默认值，`ServiceConfig(provider="fast")` 选用。`parameters` 存字符串扩展参数，避免与类型化协议字段冲突。
3. 方法键比服务键更具体。提供者发布的方法超时可能优先于消费者的引用级超时。要覆盖它，在 `ReferenceConfig(methods={"greet": MethodConfig(timeout=0.25, retries=0)})` 中指定同一方法。若需限制所有尝试的总耗时，在调用外层用 `with anyio.fail_after(1):`。
4. 体验动态调整时，在独立测试注册中心按[配置中心示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/12_config_center)运行 `python publish.py config`，启动服务端和客户端，然后运行 `python publish.py rule`。1.5 秒的调用在超时从 1 秒改到 3 秒后成功。完成后执行 `python publish.py clear`。

## 按业务选择策略

| 需求 | 配置和影响 |
| --- | --- |
| 读与写 | 幂等读取可用 `cluster="failover"`。写操作可用 `cluster="failfast", retries=0`。超时后先确认实际执行结果。可用 `random`、`roundrobin`、`leastactive`、`consistenthash` 选择实例 |
| 跨分组查询 | `ReferenceConfig(group="a,b", cluster="mergeable", merger="true")` 每组选择一个实例，按目录顺序合并集合。失败分组被跳过，全部失败返回 `None`。业务需能接受不完整结果 |
| 连接和并发 | `connections` 大于零使用私有连接，否则兼容引用按 `share_connections` 共享。协议的 `accepts` 限制连接，`threads` 和 `queues` 分别限制执行和排队任务。`export_concurrency` 和 `refer_concurrency` 控制启动并发 |
| 降级和扩展 | `mock="force:name"` 直接使用本地替代过滤器，`mock="fail:name"` 在不可用后调用。方法回调 `on_invoke`、`on_return`、`on_throw` 覆盖一整次逻辑调用。参见[过滤器](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/14_filters) |
| 缓存 | `cache="lru"` 每策略 128 项，无时间过期。仅用于容许旧值的只读操作。方法上设 `cache="false"` 可关闭继承的缓存 |
| 本地和网格 | 两端用 `scope="local"` 进行进程内一元调用。`mesh_enable=True` 配合单个 `provided_by` 使用 Kubernetes Service DNS，`unload_cluster_related=True` 将路由重试交给代理 |

## 认证与观测

- 为 `Dubbo(tls=TLSConfig(...))` 配置证书。服务端使用 `server_certfile`、`server_keyfile`、`server_cafile`，客户端使用相应 `client_*` 字段。协议或引用可用 `ssl_enabled` 单独配置。参见[双向 TLS 示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/16_tls)。
- 两端设置 `auth=True` 和一致的 `authenticator`。`basic` 使用 `username` 和 `password`，`accesskey` 使用 `access_key_id` 和 `secret_access_key`。通过受保护配置注入凭据，使用 TLS，避免写入 URL。证书签发与续期可通过 `TLSConfig.cert_provider` 选择自行安装的插件。
- 在现有探针中读取 `app.running` 和 `app.ready`。延迟导出可能晚于就绪。`app.metrics` 是快照，`app.prometheus()` 生成文本，应用自行提供抓取端点。分位数返回所在桶的上界。追踪使用 W3C 上下文，可检查 `app.spans` 和 `app.dropped_spans`。

更多参数见[配置参考](https://github.com/apache/dubbo-python/blob/v3.0.0/CONFIGURATION.md)和[负载均衡实验](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/11_load_balancing)。
