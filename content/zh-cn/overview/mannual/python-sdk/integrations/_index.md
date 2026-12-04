---
description: "在 Web 应用和 AI 智能体中使用 Dubbo。"
linkTitle: 集成其他框架
title: 集成其他框架
type: docs
weight: 5
content:
    - Web 框架:
        - description: 在 FastAPI 等 ASGI 应用中调用服务
          name: '[Web 框架](web-frameworks/)'
    - AI 智能体:
        - description: 通过 Pydantic AI 等框架，让智能体把服务当作工具
          name: '[AI 智能体](ai-agents/)'
hide_feedback: true
hide_summary: true
no_list: true
---

`Dubbo` 对象就是一个普通的 Python 对象，在 `async with` 代码块打开期间运行，因此可以放进任何基于 asyncio 的框架。用这些框架构建的应用会成为 Dubbo 消费者，并具备消费者的全部能力：通过注册中心发现服务，它的调用与服务之间的调用一样，受[负载均衡和限流](../tutorial/traffic-management/)、[超时与重试](../tutorial/errors-and-timeouts/)以及[访问控制](../tutorial/security/)的管理。

Dubbo 与各个框架的连接点都是以下四个：

| 连接点 | Dubbo 中的做法 |
|---|---|
| 启动和停止 | 框架启动时进入 `async with app`，停止时离开 |
| 调用 | `app.refer()` 返回一个对象，它的一元方法就是普通的异步函数 |
| 用户等请求级数据 | [附加参数](../tutorial/context/)，每个请求只需设置一次 |
| 失败 | [`RpcError`](../tutorial/errors-and-timeouts/)，把它转换为框架需要的形式 |

{{% docs/content_box %}}
