---
description: 选择调用如何分配到多个提供者、失败时如何处理，以及调用可以到达哪些提供者。
linkTitle: 流量管控
title: 流量管控
type: docs
weight: 7
---

在生产环境中，一个服务通常有多个提供者。每次调用时，Dubbo 都会从中选择一个，并在它失败时按照设置处理。**这些决定都在消费者中完成，因此消费者和提供者之间不需要代理。**

![路由从所有提供者中筛选出可以处理调用的提供者，负载均衡选择其中一个，集群容错负责处理调用失败。](/imgs/python/zh-cn/traffic.svg)

这些都不是必须配置的：默认情况下，调用会随机分散到所有提供者；如果连接不上其中一个，就换另一个再试。这里的名称和规则与其他语言的 Dubbo 相同。如果你来自 gRPC 或 FastAPI，可以把它理解为负载均衡器或网关所做的工作，这些工作在应用内部完成。

每个步骤都可以单独调整：

| 你想要 | 参见 |
|---|---|
| 均匀分配调用，或优先选择最空闲的提供者 | [负载均衡](#loadbalance) |
| 重试、上报或忽略失败的调用 | [集群容错](#cluster) |
| 只让测试流量到达新版本 | [标签路由](#tag) |
| 按方法、参数或附加参数选择提供者 | [条件路由](#condition) |
| 限制提供者同时处理的调用数 | [避免提供者过载](#limits) |
| 整体应对流量高峰、缓慢实例和版本发布 | [组合应对典型场景](#combine) |

## 负载均衡：分配调用 {#loadbalance}

用 `loadbalance` 选择策略：

| 名称 | 选择哪个提供者 | 适用场景 |
|---|---|---|
| `random`（默认） | 随机选择 | 各提供者能力相近，这是最常见的情况 |
| `roundrobin` | 依次轮流 | 希望调用均匀分布 |
| `leastactive` | 正在处理的调用最少的提供者 | 部分提供者或调用较慢 |
| `consistenthash` | 第一个参数相同时，总是选择同一个 | 提供者会缓存处理过的数据 |

可以为整个服务设置，也可以为某个方法单独设置：

```python
from dubbo.config import MethodConfig, ReferenceConfig

greeter = app.refer(
    Greeter,
    config=ReferenceConfig(
        # 依次调用各个提供者
        loadbalance="roundrobin",
        # 但这个方法较慢，优先选择最空闲的提供者
        methods={"ExportGreetings": MethodConfig(loadbalance="leastactive")},
    ),
)
```

除 `consistenthash` 以外，其他策略还会考虑提供者的**权重**，其中 `leastactive` 在同样空闲的提供者之间按权重选择。权重默认为 100，权重为 200 的提供者得到的调用是它的两倍。如果部分机器性能更好，可以在提供者上设置 `weight`。

新启动的提供者不会立刻承担全部流量。它的权重会在最初 10 分钟内逐渐升高，以便有时间填充缓存、建立连接。可以用 `warmup` 调整这段时间，单位为秒。

## 集群容错：处理调用失败 {#cluster}

假设选中的提供者刚好崩溃了，合适的处理方式取决于这次调用做什么。重新读取一次商品信息没有影响，但重复扣款就会出问题。`cluster` 配置项可以为每个服务单独选择处理方式：

```python
# 重复扣款会出错：只尝试一次，失败立即报错
payments = app.refer(Payments, config=ReferenceConfig(cluster="failfast"))

# 审计记录丢失可以接受，但不能因此让下单失败：忽略失败，启动时也不要求它可用
audit = app.refer(Audit, config=ReferenceConfig(cluster="failsafe", check=False))
```

可用的策略如下：

| 名称 | 做法 | 典型场景 |
|---|---|---|
| `failover`（默认） | 失败时换一个提供者再试，最多再试 2 次 | 读取数据，以及其他可以安全地重复执行的操作 |
| `failfast` | 立即报错 | 写入数据，例如支付和下单 |
| `failsafe` | 记录日志并返回 `None`，就像什么都没发生 | 审计日志等次要操作 |
| `failback` | 返回 `None`，并在后台重新调用 | 可以延迟、也允许最终丢失的通知 |
| `forking` | 同时调用多个提供者，采用最先返回的结果 | 对速度要求高的读取操作，代价是负载更高 |
| `broadcast` | 依次调用每一个提供者，只要有一个失败就报错 | 通知所有提供者刷新缓存 |
| `available` | 使用第一个已连接的提供者，不做负载均衡 | 特殊场景 |

如果一个引用使用多个注册中心，例如每个数据中心各有一个，Dubbo 会自动先从中选择一个，再在其中应用上面的策略。这一步由[注册中心的配置](../../configuration-reference/#registries) `preferred`、`zone` 和 `weight` 控制。

`failover` 只在状态码为 `UNAVAILABLE` 时重试，即提供者连接不上或拒绝了调用。重试次数用 `retries` 设置，参见[失败后重试](../errors-and-timeouts/#retries)。

## 路由：筛选提供者 {#routing}

有时并不是每个提供者都应该处理所有调用。最典型的场景是灰度发布：新版本与旧版本同时运行，但一开始只有测试流量会到达新版本。路由会先缩小提供者的范围，再由负载均衡从中选择。

路由有两种：标签路由更简单，条件路由更灵活。

### 标签路由 {#tag}

启动新版本时打上标签：

```shell
# 启动新版本，并打上 gray 标签
DUBBO__PROVIDER__TAG=gray python server.py
```

在需要到达新版本的调用中请求这个标签：

```python
import dubbo

# 这次调用会发往新版本，代码块之外的调用不会
with dubbo.outgoing({"dubbo.tag": "gray"}):
    reply = await greeter.say_hello(HelloRequest(name="Alice"))
```

如果一个应用的所有调用都要请求它，可以改为在 `ConsumerConfig` 中设置 `tag`。

调用发往哪里，取决于它请求的标签：

| 调用 | 发往 |
|---|---|
| 请求 `gray` 标签 | 带有 `gray` 标签的提供者；如果没有，则发往没有标签的提供者 |
| 没有请求标签 | 只发往没有标签的提供者 |

因此，普通流量不会到达新版本；新版本没有运行时，测试流量也能正常处理。标签是调用的一个[附加参数](../context/)。

如果要给已经在运行的实例打标签，可以在[配置中心](../configuration/#config-center)发布规则。键为提供者应用名加上 `.tag-router`，这里是 `greeter-server.tag-router`：

```yaml
configVersion: v3.0
# 要打标签的提供者应用
key: greeter-server
enabled: true
# 没有带该标签的实例时，使用没有标签的实例
force: false
tags:
  - name: gray
    addresses: ["10.0.0.5:50051"]
```

### 条件路由 {#condition}

条件路由根据调用的内容来匹配提供者，形式为“哪些调用 => 哪些提供者”：

```yaml
configVersion: v3.0
scope: service
key: org.apache.dubbo.samples.Greeter
enabled: true
# 没有匹配的提供者时，调用失败
force: true
conditions:
  # 附加参数 region 为 east 的调用 => 地址以 10.1 开头的提供者
  - attachments[region] = east => host = 10.1.*
```

把这条规则发布到键 `org.apache.dubbo.samples.Greeter::.condition-router` 下。键的一般形式是 `{接口}:{版本}:{分组}.condition-router`，这里的版本和分组为空。

- 左侧可以使用 `method` 和 `attachments[key]`；在非 IDL 模式下，还可以使用 `arguments[0]` 等参数。
- 右侧可以使用 `host`、`port`，以及提供者 URL 中的其他参数。

规则新增或修改后，消费者会立即生效，不需要重启。同一条规则对 Python、Java 和 Go 的消费者都有效。

## 避免提供者过载 {#limits}

如果调用到达的速度超过了提供者的处理能力，所有调用都会变慢。更好的做法是尽早拒绝一部分：

```python
from dubbo.config import ProviderConfig

app = Dubbo(
    provider=ProviderConfig(
        # 每个方法最多同时处理 100 次调用
        executes=100,
        # 并且每个服务每秒最多处理 1000 次调用
        tps=1000,
        tps_interval=1,
    )
)
```

被拒绝的调用会以 `UNAVAILABLE` 失败，因此在默认的 `failover` 策略下，消费者会再尝试其他提供者。

| 配置项 | 设置在 | 限制什么 |
|---|---|---|
| `executes` | 提供者 | 每个方法同时处理的调用数 |
| `tps` 和 `tps_interval` | 提供者 | 每个时间窗口内，一个服务所有方法合计的调用数。窗口以秒为单位，默认为 60 |
| `actives` | 消费者 | 每个方法同时向单个提供者发起的调用数。超出的调用会排队，直到超时 |

默认情况下，以上限制都没有设置。协议自身另有上限：Triple 的每个连接最多同时进行 100 次调用；使用 Dubbo 协议时，提供者最多同时处理 200 次调用。

两侧的限制互为补充。消费者一侧的限制让调用排队，短暂的高峰会被削平，所有调用仍然可以成功；提供者一侧的限制会拒绝调用，无论有多少消费者都有效。在消费者中排队的时间会计入超时时间，因此 `actives` 较小时，可能需要设置更长的超时时间。

## 组合应对典型场景 {#combine}

上面的每一项配置都很简单，它们的作用在于互相配合：

| 场景 | 如何配合 |
|---|---|
| 流量高峰 | `executes` 和 `tps` 让每个提供者保持在能够承受的负载；`failover` 把被拒绝的调用转给其他提供者；新增的实例经过预热后再承担全部流量 |
| 某个实例变慢 | `leastactive` 减少发往它的调用；[超时时间](../errors-and-timeouts/#timeouts)让正在等待它的调用方及时返回 |
| 发布新版本 | 先通过标签让测试流量试用；旧实例通过[优雅停机](../logging-and-shutdown/#shutdown)下线，不影响调用 |
| 接入流量难以预估的调用方，例如批处理任务或 [AI 智能体](../../integrations/ai-agents/#infrastructure) | `actives` 让它的调用排队；带有单独标签的提供者把它与其他流量隔离 |
| 调用的重要程度不同 | 支付使用 `failfast`，读取使用 `failover`，次要操作使用 `failsafe`，并分别设置合适的超时时间 |

以最后一种场景为例，只需要修改配置：

```yaml
consumer:
  # 读取占大部分流量：失败后换一个再试，并避开缓慢的提供者
  cluster: failover
  loadbalance: leastactive
  timeout: 1
  references:
    # 支付可以更久，但不能重复执行
    org.apache.dubbo.samples.Payments:
      cluster: failfast
      timeout: 5
    # 下单不能等待审计日志，也不能因它失败
    org.apache.dubbo.samples.Audit:
      cluster: failsafe
      timeout: 0.2
```

## 完整示例 {#samples}

[11_load_balancing](https://github.com/apache/dubbo-python/tree/main/samples/basics/11_load_balancing)、[13_routing](https://github.com/apache/dubbo-python/tree/main/samples/basics/13_routing)
