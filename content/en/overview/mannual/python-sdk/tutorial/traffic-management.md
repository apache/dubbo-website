---
description: Choose how calls spread across providers, what happens when one fails, and which providers a call may go to.
linkTitle: Traffic Management
title: Traffic Management
type: docs
weight: 7
---

In production, a service has several providers. For each call, Dubbo chooses one of them, and handles its failure as you have set. **These decisions are made in the consumer, so there is no proxy between consumer and provider.**

![Routing narrows all providers down to those that may take the call, load balancing chooses one, and cluster fault tolerance handles a failed call.](/imgs/python/en/traffic.svg)

You don't have to configure any of this: by default, calls are spread at random over all providers, and a call that can't reach one is tried on another. The names and rules are the same as in the other Dubbo languages. If you come from gRPC or FastAPI, think of it as the work of a load balancer or a gateway, done inside your application.

Each step can be changed on its own:

| If you want to | See |
|---|---|
| Spread calls evenly, or prefer the least busy provider | [Load balancing](#loadbalance) |
| Try again, report or ignore a failed call | [Cluster fault tolerance](#cluster) |
| Let only test traffic reach a new version | [Tag routing](#tag) |
| Choose providers by method, argument or attachment | [Condition routing](#condition) |
| Limit how many calls a provider takes at once | [Protect a provider from too many calls](#limits) |
| Handle peaks, slow instances and releases as a whole | [Combine them for typical situations](#combine) |

## Load balancing: spread the calls {#loadbalance}

Choose a strategy with `loadbalance`:

| Name | Which provider | Choose it when |
|---|---|---|
| `random` (default) | A random one | Providers are alike, which is the usual case |
| `roundrobin` | Each in turn | You want calls to be spread evenly |
| `leastactive` | The one with the fewest calls in progress | Some providers or calls are slower than others |
| `consistenthash` | Always the same one for the same first argument | Providers keep a cache of what they have handled |

You can set it for a service, or for one method:

```python
from dubbo.config import MethodConfig, ReferenceConfig

greeter = app.refer(
    Greeter,
    config=ReferenceConfig(
        # Take the providers in turn
        loadbalance="roundrobin",
        # but for this slow method, prefer the least busy one
        methods={"ExportGreetings": MethodConfig(loadbalance="leastactive")},
    ),
)
```

All of them except `consistenthash` also take the **weight** of a provider into account; `leastactive` uses it among equally busy providers. A provider with weight 200 gets twice as many calls as one with 100, the default. Set it with `weight` on the provider, for example when some machines are stronger.

A new provider doesn't get its full share at once. Its weight rises over the first 10 minutes, so that it has time to fill caches and open connections. Change this time with `warmup`, in seconds.

## Cluster fault tolerance: handle failed calls {#cluster}

Suppose that the chosen provider has just crashed. The right reaction depends on what the call does. Reading a product again is harmless, but charging a customer again isn't. The `cluster` setting lets you choose for each service:

```python
# Charging a customer twice would be wrong: try once, and report a failure at once
payments = app.refer(Payments, config=ReferenceConfig(cluster="failfast"))

# Losing an audit record is acceptable, failing the order for it is not: ignore failures, also at startup
audit = app.refer(Audit, config=ReferenceConfig(cluster="failsafe", check=False))
```

These are the strategies:

| Name | What it does | Typical use |
|---|---|---|
| `failover` (default) | After a failure, tries another provider, up to 2 more times | Reading data, and everything that may safely run twice |
| `failfast` | Reports the failure at once | Writing data, such as payments and orders |
| `failsafe` | Logs the failure, and returns `None` as if nothing had happened | Side work, such as audit logs |
| `failback` | Returns `None`, and repeats the call in the background | Notifications that may arrive late, and may be lost in the end |
| `forking` | Calls several providers at once, and uses the first answer | Reads that must be fast, at the cost of more load |
| `broadcast` | Calls every provider in turn, and reports a failure if any of them fails | Telling all providers to refresh a cache |
| `available` | Uses the first provider that is connected, without load balancing | Special cases |

If a reference uses several registries, for example one in each data center, Dubbo first chooses among them by itself, and then applies the strategy within the chosen one. The [settings of the registries](../../configuration-reference/#registries) `preferred`, `zone` and `weight` control this choice.

`failover` only tries again after `UNAVAILABLE`, which means that the provider couldn't be reached or refused the call. Set the number of further attempts with `retries`. See [Try again after a failure](../errors-and-timeouts/#retries).

## Routing: narrow down the providers {#routing}

Sometimes not every provider should take every call. The classic case is a gray release: the new version runs next to the old one, but only test traffic reaches it at first. Routing narrows down the providers before load balancing chooses among them.

There are two kinds. Tags are simpler, and conditions are more flexible.

### Tag routing {#tag}

Start the new version with a tag:

```shell
# Start the new release with the tag "gray"
DUBBO__PROVIDER__TAG=gray python server.py
```

Ask for the tag in the calls that should reach it:

```python
import dubbo

# This call goes to the new release; calls outside the block don't
with dubbo.outgoing({"dubbo.tag": "gray"}):
    reply = await greeter.say_hello(HelloRequest(name="Alice"))
```

If all calls of an application should ask for it, set `tag` in its `ConsumerConfig` instead.

The result depends on the tag of the call:

| The call | Goes to |
|---|---|
| Asks for `gray` | Providers with the tag `gray`. If there are none, providers without a tag |
| Asks for no tag | Only providers without a tag |

So ordinary traffic never reaches the new version, and test traffic still works when the new version isn't running. The tag is an [attachment](../context/) of the call.

To tag an instance that is already running, publish a rule in the [configuration center](../configuration/#config-center), under the key `greeter-server.tag-router`, which is the name of the provider application followed by `.tag-router`:

```yaml
configVersion: v3.0
# The application whose instances get the tag
key: greeter-server
enabled: true
# If no instance has the tag, use the untagged ones
force: false
tags:
  - name: gray
    addresses: ["10.0.0.5:50051"]
```

### Condition routing {#condition}

A condition compares the call with the providers. It has the form `which calls => which providers`:

```yaml
configVersion: v3.0
scope: service
key: org.apache.dubbo.samples.Greeter
enabled: true
# If no provider matches, fail the call
force: true
conditions:
  # Calls with the attachment region=east => providers with addresses in 10.1
  - attachments[region] = east => host = 10.1.*
```

Publish this rule under the key `org.apache.dubbo.samples.Greeter::.condition-router`. The general form is `{interface}:{version}:{group}.condition-router`, and here version and group are empty.

- On the left, you can use `method`, `attachments[key]`, and in non-IDL mode `arguments[0]` and further arguments.
- On the right, you can use `host`, `port`, and other parameters of the provider's URL.

Consumers apply a new or changed rule at once, without a restart. One rule works for consumers in Python, Java and Go.

## Protect a provider from too many calls {#limits}

If calls arrive faster than a provider can handle them, all of them become slow. It is better to refuse some of them early:

```python
from dubbo.config import ProviderConfig

app = Dubbo(
    provider=ProviderConfig(
        # At most 100 calls of each method at the same time
        executes=100,
        # and at most 1000 calls of each service in a second
        tps=1000,
        tps_interval=1,
    )
)
```

A refused call fails with `UNAVAILABLE`, so with the default `failover`, the consumer tries another provider.

| Setting | Set it on | What it limits |
|---|---|---|
| `executes` | The provider | Calls of each method in progress at the same time |
| `tps` and `tps_interval` | The provider | Calls of all methods of a service together, in each interval. The interval is in seconds, 60 by default |
| `actives` | The consumer | Calls of each method in progress to one provider. Further calls wait for their turn, until their timeout |

By default, none of them is set. The protocols have limits of their own: Triple allows 100 calls at once on each connection, and a provider runs at most 200 calls at once over the Dubbo protocol.

The two sides complement each other. A limit in the consumer lets calls wait, so a short peak is smoothed and all calls succeed. A limit in the provider refuses calls, and holds no matter how many consumers there are. The waiting in the consumer counts towards the timeout, so a low `actives` may need a longer one.

## Combine them for typical situations {#combine}

Each of these settings is simple, and their effect comes from working together:

| Situation | What works together |
|---|---|
| A peak of traffic | `executes` and `tps` keep each provider working at a load that it can handle. `failover` takes refused calls to other providers. New instances warm up before they take their full share |
| One instance becomes slow | `leastactive` sends it fewer calls. The [timeout](../errors-and-timeouts/#timeouts) frees the callers that are waiting for it |
| A new release | A tag lets test traffic try it first. [Graceful shutdown](../logging-and-shutdown/#shutdown) takes the old instances out without failed calls |
| A caller with unpredictable traffic, such as a batch job or an [AI agent](../../integrations/ai-agents/#infrastructure) | `actives` makes it queue its calls. Providers with a tag of their own keep it away from other traffic |
| Calls of different importance | `failfast` for payments, `failover` for reading, `failsafe` for side work, each with a timeout that fits |

The last one, for example, is a matter of configuration only:

```yaml
consumer:
  # Reading, which is most of the traffic: try again elsewhere, and avoid slow providers
  cluster: failover
  loadbalance: leastactive
  timeout: 1
  references:
    # Payments may take longer, and must not run twice
    org.apache.dubbo.samples.Payments:
      cluster: failfast
      timeout: 5
    # The order must not wait for the audit log, or fail because of it
    org.apache.dubbo.samples.Audit:
      cluster: failsafe
      timeout: 0.2
```

## Full samples {#samples}

[11_load_balancing](https://github.com/apache/dubbo-python/tree/main/samples/basics/11_load_balancing), [13_routing](https://github.com/apache/dubbo-python/tree/main/samples/basics/13_routing)
