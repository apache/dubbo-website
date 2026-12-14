---
description: Set configuration precedence, time budgets, routing, authentication and observability
linkTitle: Configuration and governance
title: Configure Python applications and RPC policies
type: docs
weight: 5
---

## Limit one method to a single attempt

Use `example.Greeter` from the [quick start](../quick-start/) with the provider registered in [ZooKeeper](../service-discovery/). Save this as `client.yaml`. The defaults select round robin and one additional attempt. The `greet` method has 250 ms and no retries. **Typed Python timeouts use seconds**. Use the wire method name.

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

Save the following client next to `greeter.py` and run it from that directory. The request carries a gray release tag. Matching depends on the installed [routing rules](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/13_routing).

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

## Resolve configuration

1. Files and dictionaries merge in argument order. Use YAML, JSON or properties with the `.[properties]` extra. The configuration center adds the shared entry, then the application group entry. Environment variables, `Dubbo(...)` keywords and individual `export` or `refer` options follow in that order. For example, `DUBBO__APPLICATION__NAME=checkout` overrides the file.
2. Maps merge by key. `None` inherits. Valid `0` and `False` values are preserved. Define named defaults with `providers={"fast": ProviderConfig(timeout=1)}` and select them with `ServiceConfig(provider="fast")`. Use `parameters` for string extensions. Avoid conflicts with typed protocol fields.
3. Method keys are more specific than service keys. A provider's advertised method timeout can override a consumer's reference default. Set the same method with `ReferenceConfig(methods={"greet": MethodConfig(timeout=0.25, retries=0)})`. Wrap the call in `with anyio.fail_after(1):` for a one-second budget across attempts.
4. Try the [configuration center example](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/12_config_center) in an isolated test registry. Run `python publish.py config`, start both processes and run `python publish.py rule`. The 1.5-second call succeeds when its timeout changes from one to three seconds. Run `python publish.py clear` afterwards.

## Choose a policy

| Need | Settings and effects |
| --- | --- |
| Reads and writes | Try `cluster="failover"` for idempotent reads. For writes consider `cluster="failfast", retries=0` and verify the outcome after a timeout. Pick replicas with `random`, `roundrobin`, `leastactive` or `consistenthash` |
| Query several groups | `ReferenceConfig(group="a,b", cluster="mergeable", merger="true")` calls one replica per group and combines collections in directory order. Failed groups are skipped. If all fail, the result is `None`. Use only where partial results are acceptable |
| Connections and concurrency | Positive `connections` requests private connections. Otherwise compatible references share via `share_connections`. Protocol `accepts` limits connections. `threads` and `queues` limit executing and waiting tasks. `export_concurrency` and `refer_concurrency` control startup parallelism |
| Fallback and extensions | `mock="force:name"` invokes a substitute filter directly. `mock="fail:name"` invokes it after an unavailable result. Method callbacks `on_invoke`, `on_return` and `on_throw` surround the logical call. See [filters](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/14_filters) |
| Caching | `cache="lru"` holds 128 entries per policy without time expiry. Restrict it to reads that tolerate stale results. Set `cache="false"` on a method to disable inherited caching |
| Local and mesh calls | Use `scope="local"` on both sides for in-process unary calls. `mesh_enable=True` with one `provided_by` name uses Kubernetes Service DNS. `unload_cluster_related=True` delegates routing and retries to the proxy |

## Authenticate and observe

- Set `Dubbo(tls=TLSConfig(...))` with `server_certfile`, `server_keyfile` and `server_cafile` on the server and the corresponding `client_*` fields on the client. Override TLS per protocol or reference with `ssl_enabled`. See [mutual TLS](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/16_tls).
- Set `auth=True` and a matching `authenticator` on both peers. `basic` uses `username` and `password`. `accesskey` uses `access_key_id` and `secret_access_key`. Supply credentials through protected settings, keep them out of URLs and use TLS. Select an installed certificate issuance and renewal plugin with `TLSConfig.cert_provider`.
- Use `app.running` and `app.ready` in existing probes. Delayed export may follow readiness. `app.metrics` returns a snapshot. Serve `app.prometheus()` text through your own scrape endpoint. Percentiles report bucket upper bounds. Tracing propagates W3C context. Inspect `app.spans` and `app.dropped_spans`.

See the [configuration reference](https://github.com/apache/dubbo-python/blob/v3.0.0/CONFIGURATION.md) and [load balancing example](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/11_load_balancing).
