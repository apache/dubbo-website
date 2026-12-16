---
description: Send data such as trace IDs along with calls, and pass it on from service to service.
linkTitle: Context and Attachments
title: Context and Attachments
type: docs
weight: 4
---

Some data belongs to a request as a whole, not to one method: the trace ID that ties log lines together, the user who is signed in, the tenant. Adding a parameter for each of them to every method would clutter all your services.

Instead, send them as **attachments**: key-value pairs that travel next to the arguments. They are what headers are in HTTP and metadata is in gRPC, and the same thing as the attachments of `RpcContext` in Dubbo Java.

The example on this page has three applications: a client calls the order service, which calls the inventory service. The attachments reach both:

![The client calls the order service, which calls the inventory service. The attachments trace-id and user reach both.](/imgs/python/en/attachments.svg)

## Sending attachments {#send}

In the client, put the call in a `dubbo.outgoing()` block:

```python
import dubbo

# Every call made inside this block carries these attachments
with dubbo.outgoing({"trace-id": "4bf92f35", "user": "alice"}) as call:
    print(await orders.place_order("book", 2))

# What the provider sent back with the result
print(call.response_attachments["served-by"])
```

Keys consist of letters, digits, `_`, `.` and `-`, and values are printable ASCII text. Triple leaves out anything else, and logs a warning. Keys that HTTP or the protocol reserve, such as `content-type` or those starting with `grpc-`, make the call fail with `INTERNAL`. To send bytes or other text, use a key that ends in `-bin`, with bytes as the value.

## Reading attachments {#read}

In the order service, `dubbo.incoming()` gives you the call that is being served:

```python
import dubbo


class OrdersImpl(Orders):
    def __init__(self, inventory: Inventory) -> None:
        self.inventory = inventory

    async def place_order(self, item: str, quantity: int) -> str:
        # The call that is being served right now
        call = dubbo.incoming()
        print(f"[{call.attachments['trace-id']}] order from {call.attachments['user']}")

        # This call sends trace-id and user on, without any further code
        await self.inventory.reserve(item, quantity)

        # Send something back next to the result
        call.response_attachments["served-by"] = "order-server"
        return f"Ordered {quantity} x {item}"
```

It has these attributes:

| Attribute | Holds |
|---|---|
| `attachments` | What the caller sent |
| `response_attachments` | What you want to send back with the result |
| `peer` | The network address of the caller |

`dubbo.incoming()` only works while a call is being served. Elsewhere, it raises `LookupError`.

## Propagation along a call chain {#propagate}

In the example above, the inventory service also receives `trace-id` and `user`, although the order service never mentions them in its call. Attachments that a provider receives are passed on to every call that it makes while serving the request. One trace ID, set once at the entrance, therefore reaches every service behind it.

Some attachments concern a single call and aren't passed on: `token`, `timeout`, `dubbo.tag`, the identity of the called service, and HTTP fields such as `authorization`.

If you don't want to pass the others on either, for example when you call a service outside your team, start afresh with `inherit=False`:

```python
# Send only trace-id, and not the user that this handler received
with dubbo.outgoing({"trace-id": "4bf92f35"}, inherit=False):
    await self.inventory.reserve(item, quantity)
```

Attachments also cross between languages. For the matching code in Java and Go, see [Interoperability](../../interoperability/#attachments).

## What to send {#what}

Attachments describe the request, and parameters describe what the method should do. If the method can't work without a value, or its result depends on it, make it a parameter. Then it is part of the service definition, with a type that is checked.

| Value | Send it as |
|---|---|
| The ID of the order to cancel | A parameter |
| The trace ID, the tenant, the language of the user | An attachment |
| The user who is signed in | An attachment, set by the application that checked the login |

A provider receives what the caller chose to send. If you use an attachment to decide about permissions, make sure that only applications that you trust can call. See [Check the user behind a call](../security/#users).

## Full sample {#samples}

[09_context](https://github.com/apache/dubbo-python/tree/main/samples/basics/09_context)
