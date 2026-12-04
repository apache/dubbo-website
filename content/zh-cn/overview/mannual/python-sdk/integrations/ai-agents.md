---
description: "让 AI 智能体复用现有的 Dubbo 服务，以及服务背后的基础设施。"
linkTitle: AI 智能体
title: AI 智能体
type: docs
weight: 2
---

AI 应用发展很快，但它们在企业中真正发挥作用所需的能力，例如库存、订单和采购，都在已经运行多年的服务里，很难以同样的速度改造。要让智能体用上这些服务，通常需要在它们之前开发 OpenAPI 接口、MCP server 或 CLI。无论选择哪一种，都会多出一层，需要单独开发、部署、限流和鉴权，并且随服务一起修改。

如果这些服务使用 Dubbo，智能体可以直接复用已有的一切。它与 Web 应用、其他服务一样，以消费者的身份接入：

![通常，需要在现有服务之前为智能体开发 OpenAPI 接口、MCP server 或 CLI。使用 Dubbo 时，智能体与 Web 应用、其他服务一样是消费者，复用现有的基础设施：服务发现、负载均衡、超时与重试、限流、访问控制、日志与追踪。](/imgs/python/zh-cn/agent-tools.svg)

- **复用接口。** 服务的方法就是智能体的工具，不需要为 AI 开发新的接口。无论服务用 Java、Go 还是 Python 编写，服务一侧都几乎不需要改动。
- **复用基础设施。** 注册中心、负载均衡、限流、访问控制和追踪，原本就在支撑服务之间的调用，现在同样支撑智能体的调用，不需要为 AI 单独建设网关、限流和权限系统。

下面以 Pydantic AI 为例，同样的服务也可以用于[其他智能体框架](#other-agents)。

## 复用服务接口 {#tools}

智能体让大语言模型自行决定调用哪些函数，这些函数就是它的工具。模型要选对工具并正确调用，需要了解工具的一些信息，而 Dubbo 的服务定义已经全部包含：

| 工具需要 | 服务定义中对应的内容 |
|---|---|
| 名称 | 方法名 `low_stock` |
| 参数及其类型 | 方法签名 `warehouse: str` |
| 工具说明 | 方法的 docstring |
| 每个参数的说明 | docstring 中的 `Args:` |

因此，服务定义同时就是工具的定义，只要把 docstring 写得让模型能够理解：

```python
@dubbo.service("org.apache.dubbo.samples.supply.Inventory")
class Inventory(typing.Protocol):
    # 模型根据这段 docstring 判断何时使用、如何使用这个工具
    async def low_stock(self, warehouse: str) -> list[Stock]:
        """Return the SKUs of a warehouse whose stock is running low.

        Args:
            warehouse: Code of the warehouse, such as EAST.
        """
        ...
```

然后把方法传给智能体：

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, RegistryConfig
from pydantic_ai import Agent

from supply import Inventory

app = Dubbo(
    application=ApplicationConfig(name="supply-agent"),
    # 服务已经在使用的注册中心
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
inventory = app.refer(Inventory)

# 服务的方法直接作为工具，不需要包装
agent = Agent(MODEL, tools=[inventory.low_stock])


async def answer(request: str) -> str:
    result = await agent.run(request)
    return result.output
```

与在 [Web 应用](../web-frameworks/#call)中一样，智能体要在应用启动之后运行，也就是在 `async with app` 代码块中运行。

### 由 `.proto` 文件定义的服务 {#proto-tools}

由 `.proto` 文件生成的方法接收 Protobuf 消息，智能体框架无法向模型描述它。用一个简短的函数把它换成简单的参数即可，服务本身不需要改动：

```python
from greeter_dubbo import Greeter
from greeter_pb2 import HelloRequest

greeter = app.refer(Greeter)


async def say_hello(name: str) -> str:
    """Greet a person.

    Args:
        name: Name of the person.
    """
    reply = await greeter.say_hello(HelloRequest(name=name))
    return reply.message


agent = Agent(MODEL, tools=[say_hello])
```

## 复用基础设施 {#infrastructure}

让智能体能够发起调用，只完成了一半的工作。新增一类调用方，还需要地址、容量、权限和监控。对 AI 来说，这方面的要求比平常更高：

- **调用由模型在运行时决定。** 智能体会使用哪些服务、按什么顺序使用，并没有写在代码里，因此事后必须可以追查。
- **调用次数难以预估。** 一步之中可能只有一次调用，也可能有几十次，既不能压垮服务，也不能影响线上业务。
- **不是每次调用都正确。** 模型可能选错工具，也可能填错参数，但调用不能超出用户本身的权限。

这些能力在服务之间的调用中都已具备，智能体以消费者的身份接入，就可以直接使用：

| 智能体需要 | 复用 | 还需要做什么 |
|---|---|---|
| 找到服务，并感知服务的变化 | [服务发现](../../tutorial/service-discovery/) | 填写注册中心地址，如上所示 |
| 在提供者出现故障时仍能完成调用 | [重试与集群容错](../../tutorial/traffic-management/#cluster) | 不需要，默认开启 |
| 同时调用许多工具，而不压垮服务 | [限流与负载均衡](#load) | 修改配置 |
| 不影响线上业务 | [标签路由](#isolation) | 启动几个带标签的实例 |
| 不超出用户的权限 | [附加参数、过滤器与现有的权限系统](#access) | 传递用户身份 |
| 事后可以追查 | [追踪 ID 与访问日志](#tracing) | 传递追踪 ID |

### 限制并分散流量 {#load}

模型可以在一步中请求几十个工具，智能体框架会同时执行它们。如果没有限制，这些调用会一起到达服务。可以让智能体所在的应用对调用排队，并按照提供者的繁忙程度分配：

```python
from dubbo.config import ConsumerConfig

app = Dubbo(
    application=ApplicationConfig(name="supply-agent"),
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    consumer=ConsumerConfig(
        # 每个方法对单个提供者最多同时调用 5 次，其余排队
        actives=5,
        # 优先选择正在处理的调用最少的提供者
        loadbalance="leastactive",
        # 单位为秒，包含排队时间
        timeout=5,
    ),
)
```

这样设置之后，即使一步中包含大量调用，也会分批执行；只要在超时时间内完成，每次调用仍然会成功。排队的过程对模型不可见。

消费者一侧的限制用来约束智能体自身；提供者一侧的限制则用来保护服务，对所有消费者生效，也包括同一个智能体的多个实例：

```python
from dubbo.config import ProviderConfig

# 每个提供者的每个方法最多同时处理 100 次调用，所有消费者合计
app = Dubbo(provider=ProviderConfig(executes=100))
```

超出限制的调用会以 `UNAVAILABLE` 被拒绝，Dubbo 会再尝试其他提供者。如果服务使用 Java 编写，在 Java 一侧设置 `executes`；Go 中对应的配置项是 `execute.limit`。按时间限制调用次数的方式，参见[避免提供者过载](../../tutorial/traffic-management/#limits)。

### 与其他流量隔离 {#isolation}

限流可以约束智能体，但它的调用仍然与线上业务运行在相同的机器上。如果两者不能互相影响，可以通过[标签](../../tutorial/traffic-management/#tag)为智能体准备单独的提供者：

```shell
# 为智能体另外启动几个服务实例，并打上 agent 标签
DUBBO__PROVIDER__TAG=agent python services.py
```

在智能体应用中，把标签加入上面的配置：

```python
ConsumerConfig(
    # 本应用的所有调用都请求带有 agent 标签的提供者
    tag="agent",
    # 即使没有带标签的提供者，也不发往其他提供者
    parameters={"dubbo.force.tag": "true"},
    actives=5,
    loadbalance="leastactive",
    timeout=5,
)
```

此后，智能体的调用只会发往这些实例，其他调用只会发往其余实例。如果没有带标签的实例在运行，智能体的调用会失败，线上业务不受影响。如果希望这时改为发往其余实例，去掉 `dubbo.force.tag` 即可。带标签的实例数量，决定了智能体可以使用多少容量。

### 控制访问权限 {#access}

模型可能判断错误，也可能被它读到的文本中隐藏的指令误导。在提示词中写上“只能查看 EAST 仓库”，只是对模型的请求，并不是真正的限制。限制应该设在服务中，这样对所有调用方都有效：Web 应用、脚本和智能体只要代表同一个用户，得到的结果就相同。

一次调用会依次在三个位置接受检查：

![已登录的用户向智能体应用提出请求。模型选择方法和参数，应用以附加参数的形式加上用户和智能体的身份。在提供者中，连接、过滤器和服务依次检查这次调用。](/imgs/python/zh-cn/agent-access.svg)

1. **连接**只接受你信任的应用，参见 [TLS 与鉴权](../../tutorial/security/)。
2. **过滤器**检查用户和智能体能否使用这个方法。
3. **服务**检查用户能否查看或修改这份数据。

身份由智能体所在的应用以[附加参数](../../tutorial/context/)的形式提供：

```python
import uuid

import dubbo


async def answer(request: str, user: str) -> str:
    attachments = {
        # 当前登录的用户，以及代表该用户的智能体
        "user": user,
        "agent": "supply-agent",
        # 用于在每个服务中找到本次运行的日志
        "trace-id": uuid.uuid4().hex,
    }
    # 智能体在这个代码块中发起的所有调用都会携带它们
    with dubbo.outgoing(attachments):
        result = await agent.run(request)
    return result.output
```

身份没有作为方法的参数，因为方法的参数由模型填写，模型可能被诱导填入其他用户。附加参数来自你的代码，对模型不可见，模型也无法修改。Python 服务还会把它们继续传递给后面的服务，因此每个服务都可以执行自己的规则。

在提供者中，下面的[过滤器](../../tutorial/extensibility/#filters)只有在用户和智能体都有权限时，才允许调用某个方法。`alice` 可以查询库存，也可以创建采购单；而智能体即使代表 `alice`，也只能查询：

```python
from dubbo import Invocation, Invoke, Result, RpcError, Status
from dubbo.extension import extensions
from dubbo.filter import Filter
from dubbo.url import URL

# 实际应用中，请查询你现有的权限系统
USERS = {"alice": {"low_stock", "draft"}}
# 智能体最多能做什么，无论它代表谁
AGENTS = {"supply-agent": {"low_stock"}}


class AccessFilter(Filter):
    def __init__(self, url: URL) -> None: ...

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        user = invocation.attachments.get("user", "")
        caller, allowed = user, USERS.get(user, set())
        if agent := invocation.attachments.get("agent"):
            # 用户和智能体必须都有权限
            caller, allowed = f"{agent} for {user}", allowed & AGENTS.get(agent, set())

        if invocation.method not in allowed:
            # 服务不会执行
            message = f"{caller} may not call {invocation.method}"
            return Result(error=RpcError(Status.PERMISSION_DENIED, message))
        return await call_next(invocation)


extensions.register(Filter, "access", AccessFilter)
```

通过 `ProviderConfig(filters=("access",))` 启用它。它只关注方法名，因此适用于所有服务。对于由 `.proto` 文件或 Java 接口定义的服务，方法名是其中定义的名称，例如 `LowStock`。如果不同服务有同名方法，请同时检查 `invocation.interface`。数据级的规则取决于参数的含义，应该写在服务中：

```python
class InventoryImpl(Inventory):
    async def low_stock(self, warehouse: str) -> list[Stock]:
        user = dubbo.incoming().attachments["user"]
        # alice 可以使用这个方法，但只能查看自己负责的仓库
        if warehouse not in await self.warehouses_of(user):
            raise RpcError(Status.PERMISSION_DENIED, f"{user} may not see {warehouse}")
        return await self.find_low_stock(warehouse)
```

### 追踪智能体的行为 {#tracing}

面对同样的问题，智能体每次经过的服务可能都不相同。上面代码中的 `trace-id` 把一次运行中的所有调用关联起来。调用链上收到它的每个服务，都可以[把它写入日志](../../tutorial/logging-and-shutdown/#trace-id)。按它搜索，就能依次看到整次运行的过程。

提供者的[访问日志](../../tutorial/logging-and-shutdown/#accesslog)还会记录调用了哪些方法、结果如何、花费多长时间。例如，从中可以看出哪些工具较慢，哪些工具经常被拒绝。

## 补充智能体特有的处理 {#agent-side}

由模型决定调用时，有两件事与普通程序不同，需要在智能体应用中处理：如何让模型得知失败，以及由谁确认修改操作。

### 把失败告诉模型 {#failures}

在普通程序中，调用失败会抛出异常，由代码决定如何处理。在智能体中，异常会结束整次运行，之前各步的结果也会丢失。很多时候，只要把失败告诉模型，它就能自行处理：略过某项信息、缩小查询范围，或者告诉用户。

下面的包装函数把预期之内的失败返回给模型，其他错误照常抛出。时间限制针对整次运行，因为单次调用的超时时间并不能限制一共会有多少次调用：

```python
import functools
from collections.abc import Awaitable, Callable
from typing import Any

import anyio
from dubbo import RpcError, Status

# 模型会把这些内容当作工具的结果来阅读
ANSWERS = {
    Status.INVALID_ARGUMENT: "The arguments are wrong. Correct them.",
    Status.NOT_FOUND: "Nothing was found. Check the arguments.",
    Status.PERMISSION_DENIED: "The user may not do this. Do not try it again.",
    Status.UNAVAILABLE: "The service is busy. Continue without this information.",
    Status.DEADLINE_EXCEEDED: "This took too long. Ask for less data.",
}


def as_tool(method: Callable[..., Awaitable[Any]]) -> Callable[..., Awaitable[Any]]:
    # 保留模型需要的名称、参数和 docstring
    @functools.wraps(method)
    async def call(*args: Any, **kwargs: Any) -> Any:
        try:
            return await method(*args, **kwargs)
        except RpcError as error:
            # 其他错误会结束本次运行
            if error.status not in ANSWERS:
                raise
            return ANSWERS[error.status]

    return call


agent = Agent(MODEL, tools=[as_tool(inventory.low_stock)])


async def answer(request: str) -> str:
    # 整次运行最多一分钟，包含其中的所有调用
    with anyio.fail_after(60):
        result = await agent.run(request)
    return result.output
```

一分钟用完后，正在进行的调用也会一并取消。`ANSWERS` 中的文字会发送给模型，也可能展示给用户，因此不包含内部细节。

调用以 `UNAVAILABLE` 失败之前，Dubbo 已经尝试过其他提供者。因此，模型只会得知[重试](../../tutorial/errors-and-timeouts/#retries)也无法解决的失败。

### 由用户确认修改操作 {#changes}

只读取数据的调用出错，损失的只是一些时间；创建采购单的调用出错，则会产生实际后果。对于会修改数据的方法，需要设置两点：关闭重试，避免连接中断时重复创建；由用户确认调用。

```python
from dubbo.config import ReferenceConfig
from pydantic_ai import Agent, DeferredToolRequests, Tool

# 不重试，避免重复创建采购单
purchasing = app.refer(Purchasing, config=ReferenceConfig(retries=0))

agent = Agent(
    MODEL,
    # 模型可以提议创建采购单，由用户决定是否执行
    tools=[inventory.low_stock, Tool(purchasing.draft, requires_approval=True)],
    output_type=[str, DeferredToolRequests],
)
```

当模型想要调用 `draft` 时，本次运行会以 `DeferredToolRequests` 结束，其中列出了这次调用及其参数。把它展示给用户，再带着用户的决定[继续运行](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/)。继续运行时同样要放在 `dubbo.outgoing()` 代码块中，这样调用才会携带用户的身份。也可以只给智能体提供读取数据的方法，让它返回一份计划，经用户同意后，再由你自己的代码执行。[示例](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai)采用的就是这种方式。

人工确认是访问控制的补充，而不是替代：过滤器同样需要允许智能体使用 `draft`。

## 其他智能体框架与 MCP {#other-agents}

在非 IDL 模式下，引用的方法就是带有签名和 docstring 的普通异步函数，能把 Python 函数变成工具的框架都可以使用它：

{{< tabpane text=true persist=disabled >}}
{{% tab header="OpenAI Agents SDK" %}}
```python
from agents import Agent, function_tool

agent = Agent(name="supply", tools=[function_tool(inventory.low_stock)])
```
{{% /tab %}}
{{% tab header="LangChain" %}}
```python
from langchain_core.tools import StructuredTool

# parse_docstring 会从 docstring 中读取参数说明
tool = StructuredTool.from_function(coroutine=inventory.low_stock, parse_docstring=True)
```
{{% /tab %}}
{{% tab header="MCP server" %}}
```python
from mcp.server import MCPServer

server = MCPServer("supply")
server.add_tool(inventory.low_stock)
```
{{% /tab %}}
{{< /tabpane >}}

无论使用哪种框架，接口和基础设施的复用方式都相同，因为它们属于 Dubbo，而不属于智能体框架。人工确认的方式则由各个框架决定。

无论哪一种，智能体或 MCP server 都要在 `async with app` 代码块中运行。

MCP 和直接调用适合不同的智能体：

| 智能体 | 接入方式 |
|---|---|
| 是你自己的应用，与服务在同一个网络中 | 直接调用 |
| 是他人的产品（例如桌面助手），或者运行在你的网络之外 | 通过 MCP server 接入，由它负责用户登录，并作为 Dubbo 消费者调用服务 |

在第二种情况下，MCP server 取代了智能体应用的位置，并以同样的方式[复用基础设施](#infrastructure)。

## 完整示例 {#samples}

[integrations/pydantic_ai](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai)
