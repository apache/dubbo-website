---
description: "Use existing Dubbo services as tools of AI agents, with limits, isolation and access control for their calls."
linkTitle: AI Agents
title: AI Agents
type: docs
weight: 2
---

Checking stock, placing orders and purchasing are usually done by existing services. To let an agent use them, teams often build an OpenAPI interface, an MCP server or a CLI in front of them, which is one more layer to develop and deploy, and changes whenever the service does.

If the services use Dubbo, the agent's application can call them directly as a consumer:

![Usually, an OpenAPI interface, an MCP server or a CLI is built for agents in front of the existing services. With Dubbo, the agent is a consumer like web applications and other services. Discovery, load balancing, timeouts and retries, limits, access control, logs and tracing apply to its calls.](/imgs/python/en/agent-tools.svg)

- **The methods of a service are the agent's tools**, and their docstrings are the tool descriptions. The service can be written in Java, Go or Python.
- **Service discovery, load balancing, limits and access control apply to the agent's calls** as to any other.

The examples use Pydantic AI. The same services work with [other agent frameworks](#other-agents).

## Service methods as tools {#tools}

An agent lets a language model decide which functions to call. These functions are its tools. To choose a tool and call it correctly, the model needs to know a few things about it, and a Dubbo service definition already has all of them:

| A tool needs | In the service definition |
|---|---|
| A name | The name of the method, `low_stock` |
| Parameters and their types | The signature, `warehouse: str` |
| A description of what it does | The docstring of the method |
| A description of each parameter | `Args:` in the docstring |

So the service definition is the definition of the tool as well. Write the docstring so that the model understands it:

```python
@dubbo.service("org.apache.dubbo.samples.supply.Inventory")
class Inventory(typing.Protocol):
    # The model reads this docstring to decide when and how to use the tool
    async def low_stock(self, warehouse: str) -> list[Stock]:
        """Return the SKUs of a warehouse whose stock is running low.

        Args:
            warehouse: Code of the warehouse, such as EAST.
        """
        ...
```

Then pass the method to the agent:

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, RegistryConfig
from pydantic_ai import Agent

from supply import Inventory

app = Dubbo(
    application=ApplicationConfig(name="supply-agent"),
    # The registry that the services already use
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
)
inventory = app.refer(Inventory)

# The method of the service is the tool, without a wrapper
agent = Agent(MODEL, tools=[inventory.low_stock])


async def answer(request: str) -> str:
    result = await agent.run(request)
    return result.output
```

As in a [web application](../web-frameworks/#call), the agent runs while the application is started, that is, inside `async with app`.

### Services with a `.proto` file {#proto-tools}

A method from a `.proto` file takes a Protobuf message, which agent frameworks can't describe to the model. Give it simple parameters with a short function. The service itself stays as it is:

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

## Governing the agent's calls {#infrastructure}

The model decides at runtime which services an agent calls, and a single step can contain dozens of calls. The features that you use for other consumers cover this:

| An agent needs | Feature | What to do |
|---|---|---|
| To call many tools at once without overloading the services | [Limits](../../tutorial/traffic-management/#limits) | Set `actives` in the agent's application to queue its calls, and `executes` in the providers to protect them from all consumers |
| To leave other traffic undisturbed | [Tag routing](../../tutorial/traffic-management/#tag) | Start some providers with a tag, and give the agent's application the same tag. With `parameters={"dubbo.force.tag": "true"}`, its calls never go to other providers |
| To get through when a provider fails | [Retries](../../tutorial/errors-and-timeouts/#retries) | Nothing, they are on by default. Set `retries=0` for methods that change data, so that a broken connection can't do a change twice |
| To stay within the permissions of the user | [Attachments and filters](#access) | Send the user along, see below |
| To be traceable afterwards | [Trace IDs](../../tutorial/logging-and-shutdown/#trace-id), [access log](../../tutorial/logging-and-shutdown/#accesslog) | Send a trace ID along |

### User identity {#access}

A sentence in the prompt such as "only look at the EAST warehouse" is a request to the model, not a limit. The limit belongs in the services, which check the user that the agent works for. The agent's application sends the user as [attachments](../../tutorial/context/):

```python
import uuid

import dubbo


async def answer(request: str, user: str) -> str:
    attachments = {
        # The signed-in user, and the agent that acts for this user
        "user": user,
        "agent": "supply-agent",
        # Finds the logs of this run in every service
        "trace-id": uuid.uuid4().hex,
    }
    # All calls that the agent makes in this block carry them
    with dubbo.outgoing(attachments):
        result = await agent.run(request)
    return result.output
```

**The user isn't a parameter of the tool**, because the model fills in the parameters and could be talked into entering another user. Attachments come from your code, and the model neither sees nor changes them. In the provider, the call is then checked in three places:

![A signed-in user asks the agent application. The model chooses the method and its arguments, and the application adds the user and the agent as attachments. In the provider, the connection, a filter and the service each check the call.](/imgs/python/en/agent-access.svg)

1. **The connection** accepts only applications that you trust, see [TLS and authentication](../../tutorial/security/).
2. **A [filter](../../tutorial/extensibility/#refuse)** checks whether the user and the agent may use the method.
3. **The service** checks whether the user may see or change this data.

## Failures and approval {#agent-side}

A failed call raises `RpcError`, and in Pydantic AI an exception from a tool ends the whole run. To let the model react instead, wrap the method, keep its name and docstring with `functools.wraps`, and return a short text for expected statuses such as `NOT_FOUND` or `PERMISSION_DENIED`.

For methods that change data, the agent framework can ask the user before the call, as Pydantic AI does with [deferred tools](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/). The filter must still allow the agent to use such a method.

## Other agent frameworks and MCP {#other-agents}

In non-IDL mode, the method of a reference is an ordinary async function with a signature and a docstring. Frameworks that make tools from Python functions can use it:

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

# parse_docstring also takes the descriptions of the parameters from the docstring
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

With each of them, run the agent or the MCP server inside `async with app`.

MCP and direct calls suit different agents:

| The agent | Connect it |
|---|---|
| Is your own application, in the same network as the services | Directly |
| Is a product of others, such as a desktop assistant, or runs outside your network | Through an MCP server, which signs the user in and calls the services as a Dubbo consumer |

In the second case, the MCP server takes the place of the agent's application, and [the same features](#infrastructure) apply to it.

## Full sample {#samples}

[integrations/pydantic_ai](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai)
