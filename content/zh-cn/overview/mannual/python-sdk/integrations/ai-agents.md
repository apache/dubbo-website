---
description: "把现有的 Dubbo 服务作为 AI 智能体的工具，并对智能体的调用限流、隔离和控制权限。"
linkTitle: AI 智能体
title: AI 智能体
type: docs
weight: 2
---

查询库存、下订单、发起采购，通常都由现有的服务完成。要让智能体使用它们，常见的做法是在服务前面再开发一层 OpenAPI 接口、MCP server 或 CLI。这一层需要单独开发和部署，并随服务一起修改。

如果服务使用 Dubbo，智能体所在的应用可以作为消费者直接调用它们：

![通常，需要在现有服务之前为智能体开发 OpenAPI 接口、MCP server 或 CLI。使用 Dubbo 时，智能体与 Web 应用、其他服务一样是消费者，服务发现、负载均衡、超时与重试、限流、访问控制、日志与追踪同样作用于它的调用。](/imgs/python/zh-cn/agent-tools.svg)

- **服务的方法就是智能体的工具**，方法的 docstring 就是工具说明。服务可以用 Java、Go 或 Python 编写。
- **服务发现、负载均衡、限流和访问控制对智能体的调用同样有效**，与其他调用方没有区别。

下面以 Pydantic AI 为例，同样的服务也可以用于[其他智能体框架](#other-agents)。

## 服务方法即工具 {#tools}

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

## 智能体调用的治理 {#infrastructure}

智能体调用哪些服务由模型在运行时决定，一步之中可能有几十次调用。用于其他消费者的功能同样可以应对：

| 智能体需要 | 对应的功能 | 怎么做 |
|---|---|---|
| 同时调用许多工具，而不压垮服务 | [限流](../../tutorial/traffic-management/#limits) | 在智能体应用中设置 `actives`，让调用排队；在提供者中设置 `executes`，对所有消费者生效 |
| 不影响其他流量 | [标签路由](../../tutorial/traffic-management/#tag) | 启动几个带标签的提供者，并为智能体应用设置相同的标签。加上 `parameters={"dubbo.force.tag": "true"}` 后，它的调用不会发往其他提供者 |
| 提供者出现故障时仍能完成调用 | [重试](../../tutorial/errors-and-timeouts/#retries) | 不需要，默认开启。会修改数据的方法设置 `retries=0`，避免连接中断时重复修改 |
| 不超出用户的权限 | [附加参数与过滤器](#access) | 传递用户身份，见下文 |
| 事后可以追查 | [追踪 ID](../../tutorial/logging-and-shutdown/#trace-id)、[访问日志](../../tutorial/logging-and-shutdown/#accesslog) | 传递追踪 ID |

### 用户身份 {#access}

在提示词中写上“只能查看 EAST 仓库”，只是对模型的请求，并不是真正的限制。限制应该设在服务中，由服务检查智能体代表的是哪个用户。智能体所在的应用以[附加参数](../../tutorial/context/)的形式发送用户身份：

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

**用户身份不作为工具的参数**，因为参数由模型填写，模型可能被诱导填入其他用户。附加参数来自你的代码，对模型不可见，模型也无法修改。在提供者中，调用会依次在三个位置接受检查：

![已登录的用户向智能体应用提出请求。模型选择方法和参数，应用以附加参数的形式加上用户和智能体的身份。在提供者中，连接、过滤器和服务依次检查这次调用。](/imgs/python/zh-cn/agent-access.svg)

1. **连接**只接受你信任的应用，参见 [TLS 与鉴权](../../tutorial/security/)。
2. **[过滤器](../../tutorial/extensibility/#refuse)**检查用户和智能体能否使用这个方法。
3. **服务**检查用户能否查看或修改这份数据。

## 失败处理与人工确认 {#agent-side}

调用失败会抛出 `RpcError`，而在 Pydantic AI 中，工具抛出的异常会结束整次运行。如果希望模型自行处理，可以包装这个方法，用 `functools.wraps` 保留它的名称和 docstring，并对 `NOT_FOUND`、`PERMISSION_DENIED` 等预期之内的状态返回一段简短的文字。

对于会修改数据的方法，可以由智能体框架在调用前请用户确认，例如 Pydantic AI 的 [deferred tools](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/)。过滤器仍然需要允许智能体使用这些方法。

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

无论使用哪一种，智能体或 MCP server 都要在 `async with app` 代码块中运行。

MCP 和直接调用适合不同的智能体：

| 智能体 | 接入方式 |
|---|---|
| 是你自己的应用，与服务在同一个网络中 | 直接调用 |
| 是他人的产品（例如桌面助手），或者运行在你的网络之外 | 通过 MCP server 接入，由它负责用户登录，并作为 Dubbo 消费者调用服务 |

在第二种情况下，MCP server 取代了智能体应用的位置，[同样的功能](#infrastructure)也适用于它。

## 完整示例 {#samples}

[integrations/pydantic_ai](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai)
