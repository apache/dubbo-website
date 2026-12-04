---
description: Fail calls with a status, handle failures, and set timeouts and retries.
linkTitle: Errors, Timeouts and Retries
title: Errors, Timeouts and Retries
type: docs
weight: 3
---

A local function either returns or raises. A remote call can fail in more ways: the provider rejects the request, it is too slow, or it can't be reached at all.

| If you want to | See |
|---|---|
| Tell callers what went wrong | [Report a failure from the provider](#fail) |
| Catch a failure and react to it | [Handle a failure in the consumer](#handle) |
| Stop waiting for a slow provider | [Limit how long a call takes](#timeouts) |
| Finish several calls within a total time | [Limit several calls together](#deadline) |
| End a stream after a certain time | [Limit a streaming call](#stream-timeout) |
| Try again after a failure, or make sure that nothing runs twice | [Try again after a failure](#retries) |

## Report a failure from the provider {#fail}

To tell the caller what went wrong, raise `RpcError` with a status and a message. The statuses are the [gRPC status codes](https://grpc.io/docs/guides/status-codes/), such as `NOT_FOUND` and `INVALID_ARGUMENT`. They play the part that 404 and 400 play in HTTP:

```python
from dubbo import RpcError, Status


class UsersImpl(UsersServicer):
    async def get_user(self, request: GetUserRequest) -> User:
        if request.id not in USERS:
            # The status is for the program of the caller, the message for a person
            raise RpcError(Status.NOT_FOUND, f"no user has ID {request.id}")
        return User(id=request.id, name=USERS[request.id])
```

If your code raises any other exception, the provider logs it with its traceback, and the caller gets the status `UNKNOWN`.

## Handle a failure in the consumer {#handle}

The caller gets an `RpcError` with the same status and message:

```python
try:
    user = await users.get_user(GetUserRequest(id=42))
except RpcError as error:
    if error.status == Status.NOT_FOUND:
        print("No such user")
    else:
        # Anything else, such as no provider or a timeout
        print(f"Failed: {error.status.name}: {error.message}")
```

Besides the statuses that your providers raise, expect these from Dubbo itself:

| Status | What happened |
|---|---|
| `UNAVAILABLE` | No provider took the call: none was found, the connection failed, or a [limit](../traffic-management/#limits) was reached |
| `DEADLINE_EXCEEDED` | The call took longer than its timeout |
| `PERMISSION_DENIED` | The call doesn't carry the [token](../security/#token) that the provider requires |
| `UNIMPLEMENTED` | The provider doesn't have this service or method |
| `UNKNOWN` | The provider raised an exception without a status |

These statuses arrive unchanged over Triple. The Dubbo protocol has fewer of its own: `NOT_FOUND`, for example, arrives as `UNKNOWN` with its message, and a missing service or method as `UNAVAILABLE`. If callers need to tell failures apart, serve the service over Triple.

## Limit how long a call takes {#timeouts}

Without a limit, one slow provider could keep its callers waiting forever. So **every unary call has a timeout, 1 second by default** as in the other Dubbo languages. When it has passed, the caller stops waiting and gets `DEADLINE_EXCEEDED`. The timeout applies to each attempt, so a call that is [tried again](#retries) can take longer in total. To limit the total, see [below](#deadline).

Set `timeout`, in seconds, where it is needed. The most specific setting applies: the method before the service, and the service before the whole application.

```python
from dubbo.config import ConsumerConfig, MethodConfig, ReferenceConfig

# Every call of this application may take 2 seconds
app = Dubbo(consumer=ConsumerConfig(timeout=2))
users = app.refer(
    Users,
    url="tri://127.0.0.1:50051",
    # except ExportUsers, which is slow and may take 5
    config=ReferenceConfig(methods={"ExportUsers": MethodConfig(timeout=5)}),
)
```

A method is named here as it is called on the network. For a `.proto` file, that is the name in the file, such as `ExportUsers`.

The provider often knows best how long its methods take. It can set `timeout` in the same way, and consumers that find it through a registry use that value unless they set their own.

### Limit several calls together {#deadline}

Sometimes what matters is the total: a page should load within 3 seconds, however many calls it makes. Put the calls in an `anyio.fail_after()` block. [AnyIO](https://anyio.readthedocs.io/) is the async library that Dubbo is built on, so it is already installed, and works in any asyncio program:

```python
import anyio

try:
    # Both calls together may take 3 seconds
    with anyio.fail_after(3):
        user = await users.get_user(GetUserRequest(id=1))
        orders = await order_service.list_orders(ListOrdersRequest(user_id=user.id))
except TimeoutError:
    print("The page took too long to load")
```

If the time is up before the block ends, the call in progress is cancelled and `TimeoutError` is raised. The `timeout` of each call still applies inside the block, so whichever is shorter takes effect.

The remaining time is sent along with the call. A Python provider then also stops working when the time is up, rather than computing a result that nobody waits for.

### Limit a streaming call {#stream-timeout}

`timeout` doesn't apply to [streaming calls](../streaming/). A chat or a subscription may stay open for hours, and cutting it off after 1 second would be wrong. If your stream should finish within a certain time, set the limit around the block that reads it, again with `anyio.fail_after()`:

```python
import anyio

try:
    # Read the stream for at most 30 seconds
    with anyio.fail_after(30):
        async with greeter.greet_many_times(HelloRequest(name="Alice")) as replies:
            async for reply in replies:
                print(reply.message)
except TimeoutError:
    # The call has been cancelled, and the provider has stopped sending
    print("The stream did not finish in time")
```

## Try again after a failure {#retries}

If a provider can't be reached, another one can often take the call. So when a unary call fails with `UNAVAILABLE`, Dubbo tries again, on another provider if there is one, up to 2 more times by default.

Other failures aren't tried again. After a timeout, for example, the provider may already have done the work.

Even `UNAVAILABLE` can mean that the connection broke after the provider received the request. If running a method twice does harm, turn retries off:

```python
# Placing an order twice would be wrong, so never repeat the call
orders = app.refer(Orders, config=ReferenceConfig(retries=0))
```

Trying again is only one way to deal with a failed call. For the others, see [Cluster fault tolerance](../traffic-management/#cluster).

## Full sample {#samples}

[08_errors_and_timeouts](https://github.com/apache/dubbo-python/tree/main/samples/basics/08_errors_and_timeouts)
