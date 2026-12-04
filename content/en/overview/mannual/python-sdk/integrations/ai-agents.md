---
description: "Let AI agents reuse existing Dubbo services as tools, together with the infrastructure behind them."
linkTitle: AI Agents
title: AI Agents
type: docs
weight: 2
---

AI applications develop quickly. What they need to be useful in a company, such as stock, orders and purchasing, is in services that have run for years and can't be rebuilt at the same speed. To let an agent use them, teams usually build an OpenAPI interface, an MCP server or a CLI in front of them. Whichever they choose, it is one more layer with its own development, deployment, limits and access control, and it changes whenever the service changes.

If the services use Dubbo, an agent can reuse what is already there. It joins as a consumer, like a web application or another service:

![Usually, an OpenAPI interface, an MCP server or a CLI is built for agents in front of the existing services. With Dubbo, the agent is a consumer like web applications and other services. It reuses the existing infrastructure: discovery, load balancing, timeouts and retries, limits, access control, logs and tracing.](/imgs/python/en/agent-tools.svg)

- **Reuse the interfaces.** The methods of a service become the tools of the agent. No new interface has to be developed for AI, and whether the service is written in Java, Go or Python, there is almost nothing to change on its side.
- **Reuse the infrastructure.** The registry, load balancing, limits, access control and tracing that already support the calls between your services support those of the agent too. AI needs no gateway, limits or permission system of its own.

The examples use Pydantic AI. The same services work with [other agent frameworks](#other-agents).

## Reuse the interfaces {#tools}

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

## Reuse the infrastructure {#infrastructure}

Making the calls possible is only half of the work. A new kind of caller also needs addresses, capacity, permissions and monitoring. For AI, this need is larger than usual:

- **The model decides on the calls at runtime.** Which services an agent uses, and in which order, isn't written in any code. It has to be traceable afterwards.
- **The number of calls is hard to predict.** A single step can contain one call or dozens. They must neither overload the services nor slow down your customers.
- **Not every call is right.** The model can choose the wrong tool or the wrong arguments. A call must never go beyond what the user is allowed to do.

All of this exists already for the calls between services, and the agent gets it by joining as a consumer:

| An agent needs | Reuse | What is left to do |
|---|---|---|
| To find the services, and follow their changes | [Service discovery](../../tutorial/service-discovery/) | Enter the registry, as above |
| To get through when a provider fails | [Retries and cluster fault tolerance](../../tutorial/traffic-management/#cluster) | Nothing, they are on by default |
| To call many tools at once without overloading the services | [Limits and load balancing](#load) | Set them in the configuration |
| To leave your customers undisturbed | [Tag routing](#isolation) | Start some instances with a tag |
| To stay within the permissions of the user | [Attachments, filters and your permission system](#access) | Send the user along |
| To be traceable afterwards | [Trace IDs and access logs](#tracing) | Send a trace ID along |

### Limit and spread the load {#load}

A model can ask for dozens of tools in a single step, and agent frameworks run them at the same time. Without a limit, all these calls reach the services at once. Let the agent's application queue them, and spread them by how busy the providers are:

```python
from dubbo.config import ConsumerConfig

app = Dubbo(
    application=ApplicationConfig(name="supply-agent"),
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    consumer=ConsumerConfig(
        # At most 5 calls of each method to one provider at a time; the others wait
        actives=5,
        # Prefer the provider with the fewest calls in progress
        loadbalance="leastactive",
        # In seconds, including the time spent waiting
        timeout=5,
    ),
)
```

With this setting, the calls of a large step run a few at a time, and each still succeeds as long as it finishes within the timeout. The model doesn't notice the queue.

The limit in the consumer makes the agent behave. A limit in the provider protects the service from all its consumers, including several instances of the agent:

```python
from dubbo.config import ProviderConfig

# Each provider serves at most 100 calls of each method at a time, from all consumers together
app = Dubbo(provider=ProviderConfig(executes=100))
```

A call beyond this limit is refused with `UNAVAILABLE`, and Dubbo tries another provider. If the services are written in Java, set `executes` there. In Go, the setting is called `execute.limit`. For limits by time, see [Protect a provider from too many calls](../../tutorial/traffic-management/#limits).

### Separate the agent from other traffic {#isolation}

Limits hold back the agent, but its calls still run on the same machines as those of your customers. When the two must not influence each other, give the agent providers of its own, with a [tag](../../tutorial/traffic-management/#tag):

```shell
# Start some more instances of the service, with the tag "agent"
DUBBO__PROVIDER__TAG=agent python services.py
```

In the application of the agent, add the tag to the settings above:

```python
ConsumerConfig(
    # All calls of this application ask for providers with the tag "agent"
    tag="agent",
    # and never go to the others, even if none has the tag
    parameters={"dubbo.force.tag": "true"},
    actives=5,
    loadbalance="leastactive",
    timeout=5,
)
```

Calls of the agent now go only to these instances, and all other calls only to the rest. If no tagged instance is running, the calls of the agent fail, and your customers notice nothing. If you would rather have them go to the other instances in this case, leave out `dubbo.force.tag`. The number of tagged instances decides how much capacity the agent gets.

### Control access {#access}

A model can be wrong, or be misled by instructions hidden in a text that it reads. A sentence in the prompt such as "only look at the EAST warehouse" is a request to the model, not a limit. The limit belongs in the service, where it holds for every caller: a web application, a script and an agent that work for the same user get the same answer.

A call is checked in three places, one after another:

![A signed-in user asks the agent application. The model chooses the method and its arguments, and the application adds the user and the agent as attachments. In the provider, the connection, a filter and the service each check the call.](/imgs/python/en/agent-access.svg)

1. **The connection** accepts only applications that you trust, as described in [TLS and authentication](../../tutorial/security/).
2. **A filter** checks whether the user and the agent may use the method.
3. **The service** checks whether the user may see or change this data.

The agent's application states the identity as [attachments](../../tutorial/context/):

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

The identity isn't a parameter of the method, because the model fills in the parameters, and could be talked into entering another user. Attachments come from your code, and the model neither sees nor changes them. Python services also pass them on to the services behind, so each of them can apply its own rules.

In the provider, this [filter](../../tutorial/extensibility/#filters) allows a method only if both the user and the agent may use it. `alice` may read stock and create purchase orders. The agent may only read, even when it works for `alice`:

```python
from dubbo import Invocation, Invoke, Result, RpcError, Status
from dubbo.extension import extensions
from dubbo.filter import Filter
from dubbo.url import URL

# In practice, ask the permission system that you already have
USERS = {"alice": {"low_stock", "draft"}}
# The most that an agent may do, whoever it works for
AGENTS = {"supply-agent": {"low_stock"}}


class AccessFilter(Filter):
    def __init__(self, url: URL) -> None: ...

    async def invoke(self, call_next: Invoke, invocation: Invocation) -> Result:
        user = invocation.attachments.get("user", "")
        caller, allowed = user, USERS.get(user, set())
        if agent := invocation.attachments.get("agent"):
            # Both the user and the agent must have the permission
            caller, allowed = f"{agent} for {user}", allowed & AGENTS.get(agent, set())

        if invocation.method not in allowed:
            # The service never runs
            message = f"{caller} may not call {invocation.method}"
            return Result(error=RpcError(Status.PERMISSION_DENIED, message))
        return await call_next(invocation)


extensions.register(Filter, "access", AccessFilter)
```

Turn it on with `ProviderConfig(filters=("access",))`. It works for all services, because it only looks at the name of the method. For a service with a `.proto` file or a Java interface, this is the name defined there, such as `LowStock`. If two services have methods of the same name, check `invocation.interface` too. Rules about data depend on what the arguments mean, so they belong in the service:

```python
class InventoryImpl(Inventory):
    async def low_stock(self, warehouse: str) -> list[Stock]:
        user = dubbo.incoming().attachments["user"]
        # alice may use this method, but only for the warehouses assigned to alice
        if warehouse not in await self.warehouses_of(user):
            raise RpcError(Status.PERMISSION_DENIED, f"{user} may not see {warehouse}")
        return await self.find_low_stock(warehouse)
```

### Trace what the agent did {#tracing}

The same question can lead an agent through different services each time. The `trace-id` in the code above ties the calls of one run together. Every service that it is passed on to receives it, and can [write it into its logs](../../tutorial/logging-and-shutdown/#trace-id). Searching for it then shows the whole run, in order.

The [access log](../../tutorial/logging-and-shutdown/#accesslog) of the providers adds which methods were called, with which result, and how long they took. It shows, for example, which tools are slow or are refused often.

## Add what is specific to agents {#agent-side}

Two things are different when a model decides about the calls, and belong in the application of the agent: how the model learns of a failure, and who confirms a change.

### Tell the model about failures {#failures}

In an ordinary program, a failed call raises an exception, and the code decides what to do. In an agent, the exception ends the whole run, and the results of all earlier steps are lost. Often, the model can handle a failure itself if it learns about it: leave out a piece of information, ask for less, or tell the user.

This wrapper returns the expected failures to the model, and raises the others. The time limit covers the run as a whole, because the timeout of each call says nothing about how many calls there will be:

```python
import functools
from collections.abc import Awaitable, Callable
from typing import Any

import anyio
from dubbo import RpcError, Status

# What the model reads as the result of the tool
ANSWERS = {
    Status.INVALID_ARGUMENT: "The arguments are wrong. Correct them.",
    Status.NOT_FOUND: "Nothing was found. Check the arguments.",
    Status.PERMISSION_DENIED: "The user may not do this. Do not try it again.",
    Status.UNAVAILABLE: "The service is busy. Continue without this information.",
    Status.DEADLINE_EXCEEDED: "This took too long. Ask for less data.",
}


def as_tool(method: Callable[..., Awaitable[Any]]) -> Callable[..., Awaitable[Any]]:
    # Keep the name, parameters and docstring, which the model needs
    @functools.wraps(method)
    async def call(*args: Any, **kwargs: Any) -> Any:
        try:
            return await method(*args, **kwargs)
        except RpcError as error:
            # Any other failure ends the run
            if error.status not in ANSWERS:
                raise
            return ANSWERS[error.status]

    return call


agent = Agent(MODEL, tools=[as_tool(inventory.low_stock)])


async def answer(request: str) -> str:
    # At most one minute for the whole run, with all its calls
    with anyio.fail_after(60):
        result = await agent.run(request)
    return result.output
```

When the minute is over, the calls in progress are cancelled as well. The texts in `ANSWERS` reach the model, and perhaps the user, so they leave out internal details.

Dubbo has tried other providers before `UNAVAILABLE` gets here. The model therefore only hears of failures that [retries](../../tutorial/errors-and-timeouts/#retries) couldn't solve.

### Let the user confirm changes {#changes}

A wrong call that only reads costs some time. A wrong call that creates an order has consequences. For methods that change something, set two things: turn off retries, so that a broken connection can't lead to two orders, and let the user confirm the call.

```python
from dubbo.config import ReferenceConfig
from pydantic_ai import Agent, DeferredToolRequests, Tool

# Creating an order twice would be wrong, so don't try again
purchasing = app.refer(Purchasing, config=ReferenceConfig(retries=0))

agent = Agent(
    MODEL,
    # The model may propose an order, and the user decides about it
    tools=[inventory.low_stock, Tool(purchasing.draft, requires_approval=True)],
    output_type=[str, DeferredToolRequests],
)
```

When the model wants to call `draft`, the run ends with a `DeferredToolRequests`, which lists the call and its arguments. Show it to the user, and [continue the run](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/) with the decision, again inside `dubbo.outgoing()`, so that the call carries the identity of the user. Alternatively, give the agent only methods that read, let it return a plan, and carry out the plan in your own code after the user agrees. The [sample](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai) does this.

Approval adds to access control, and doesn't replace it: the filter must allow the agent to use `draft` as well.

## Other agent frameworks, and MCP {#other-agents}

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

The interfaces and the infrastructure are reused in the same way with each of them, because both belong to Dubbo and not to the agent framework. How a user approves a call differs between the frameworks.

With each of them, run the agent or the MCP server inside `async with app`.

MCP and direct calls suit different agents:

| The agent | Connect it |
|---|---|
| Is your own application, in the same network as the services | Directly |
| Is a product of others, such as a desktop assistant, or runs outside your network | Through an MCP server, which signs the user in and calls the services as a Dubbo consumer |

In the second case, the MCP server takes the place of the agent's application, and reuses the [infrastructure](#infrastructure) in the same way.

## Full sample {#samples}

[integrations/pydantic_ai](https://github.com/apache/dubbo-python/tree/main/samples/integrations/pydantic_ai)
