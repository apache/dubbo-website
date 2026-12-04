---
description: 随调用传递追踪 ID 等数据，并沿服务调用链传播。
linkTitle: 上下文与附加参数
title: 上下文与附加参数
type: docs
weight: 4
---

有些数据属于整个请求，而不属于某一个方法：用来串联日志的追踪 ID、当前登录的用户、租户等。如果为它们在每个方法上都加一个参数，所有服务都会变得杂乱。

更好的做法是把它们作为**附加参数**（attachment）发送，也就是与方法参数一起传输的键值对。它相当于 HTTP 的请求头和 gRPC 的 metadata，与 Dubbo Java 中 `RpcContext` 的附加参数是同一个概念。

本页的例子包含三个应用：客户端调用订单服务，订单服务再调用库存服务。两个服务都会收到附加参数：

![客户端调用订单服务，订单服务调用库存服务，附加参数 trace-id 和 user 会到达两个服务。](/imgs/python/zh-cn/attachments.svg)

## 发送附加参数 {#send}

在客户端中，把调用放进 `dubbo.outgoing()` 代码块：

```python
import dubbo

# 在这个代码块中发起的每次调用都会携带这些附加参数
with dubbo.outgoing({"trace-id": "4bf92f35", "user": "alice"}) as call:
    print(await orders.place_order("book", 2))

# 提供者随结果一起返回的附加参数
print(call.response_attachments["served-by"])
```

键由字母、数字、`_`、`.` 和 `-` 组成，值是可打印的 ASCII 文本。Triple 不会发送不符合要求的附加参数，并会记录警告。HTTP 或协议保留的键，例如 `content-type` 和以 `grpc-` 开头的键，会使调用以 `INTERNAL` 失败。如果要发送字节或其他文本，请使用以 `-bin` 结尾的键，值为字节。

## 读取附加参数 {#read}

在订单服务中，通过 `dubbo.incoming()` 得到当前正在处理的调用：

```python
import dubbo


class OrdersImpl(Orders):
    def __init__(self, inventory: Inventory) -> None:
        self.inventory = inventory

    async def place_order(self, item: str, quantity: int) -> str:
        # 当前正在处理的调用
        call = dubbo.incoming()
        print(f"[{call.attachments['trace-id']}] order from {call.attachments['user']}")

        # 这次调用会自动带上 trace-id 和 user，不需要额外代码
        await self.inventory.reserve(item, quantity)

        # 随结果一起返回附加参数
        call.response_attachments["served-by"] = "order-server"
        return f"Ordered {quantity} x {item}"
```

它有以下属性：

| 属性 | 内容 |
|---|---|
| `attachments` | 调用方发送的附加参数 |
| `response_attachments` | 要随结果一起返回的附加参数 |
| `peer` | 调用方的网络地址 |

`dubbo.incoming()` 只能在处理调用的过程中使用，在其他位置会抛出 `LookupError`。

## 附加参数的链路传递 {#propagate}

在上面的例子中，订单服务调用库存服务时并没有提到 `trace-id` 和 `user`，但库存服务同样会收到它们。提供者收到的附加参数，会自动传递给它在处理该请求期间发起的所有调用。因此，只要在入口处设置一次追踪 ID，后面的每个服务都能收到。

有些附加参数只与单次调用有关，不会向后传递：`token`、`timeout`、`dubbo.tag`、被调用服务的标识，以及 `authorization` 等 HTTP 字段。

如果其他附加参数也不想传递，例如调用团队以外的服务时，可以用 `inherit=False` 重新开始：

```python
# 只发送 trace-id，不发送本方法收到的 user
with dubbo.outgoing({"trace-id": "4bf92f35"}, inherit=False):
    await self.inventory.reserve(item, quantity)
```

附加参数也可以跨语言传递。Java 和 Go 中对应的写法参见[多语言互通](../../interoperability/#attachments)。

## 适用范围 {#what}

附加参数描述的是请求本身，方法参数描述的是方法要做什么。如果缺少某个值方法就无法工作，或者结果取决于这个值，就应该把它作为方法参数。这样它会成为服务定义的一部分，并且有类型检查。

| 数据 | 发送方式 |
|---|---|
| 要取消的订单 ID | 方法参数 |
| 追踪 ID、租户、用户的语言 | 附加参数 |
| 当前登录的用户 | 附加参数，由校验过登录状态的应用设置 |

提供者收到的内容由调用方决定。如果要根据附加参数判断权限，请确保只有你信任的应用才能发起调用，参见[检查调用背后的用户](../security/#users)。

## 完整示例 {#samples}

[09_context](https://github.com/apache/dubbo-python/tree/main/samples/basics/09_context)
