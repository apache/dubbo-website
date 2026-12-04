---
description: "Use Dubbo in web applications and AI agents."
linkTitle: Integrations
title: Integrations
type: docs
weight: 5
content:
    - Web Frameworks:
        - description: Call services from FastAPI and other ASGI applications
          name: '[Web Frameworks](web-frameworks/)'
    - AI Agents:
        - description: Let agents use your services as tools, with Pydantic AI and others
          name: '[AI Agents](ai-agents/)'
hide_feedback: true
hide_summary: true
no_list: true
---

A `Dubbo` object is an ordinary Python object that runs while an `async with` block is open, so it fits into any framework that runs on asyncio. An application built with such a framework becomes a Dubbo consumer, with everything that this includes: it finds services through the registry, and its calls are subject to the same [load balancing, limits](../tutorial/traffic-management/), [timeouts and retries](../tutorial/errors-and-timeouts/) and [access control](../tutorial/security/) as calls between services.

Dubbo connects to every framework at the same four points:

| Point | In Dubbo |
|---|---|
| Start and stop | Enter `async with app` when the framework starts, and leave it when the framework stops |
| Calls | `app.refer()` returns an object whose unary methods are ordinary async functions |
| Data of the request, such as the user | [Attachments](../tutorial/context/), which you set once for each request |
| Failures | [`RpcError`](../tutorial/errors-and-timeouts/), which you translate into what the framework expects |

{{% docs/content_box %}}
