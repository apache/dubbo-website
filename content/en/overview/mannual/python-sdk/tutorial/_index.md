---
description: Learn Dubbo for Python one topic at a time.
linkTitle: Tutorial
title: Tutorial
type: docs
weight: 3
content:
    - Service Definition:
        - description: Write service definitions in IDL or non-IDL mode
          name: '[Service Definition](service-definition/)'
    - Triple Content-Type:
        - description: Select a request format, restrict accepted formats and register a custom codec
          name: '[Triple Content-Type](content-type/)'
    - Streaming:
        - description: Send and receive many messages in one call
          name: '[Streaming](streaming/)'
    - Errors, Timeouts and Retries:
        - description: Report and handle failures, and limit how long calls take
          name: '[Errors, Timeouts and Retries](errors-and-timeouts/)'
    - Context and Attachments:
        - description: Pass trace IDs and user information along with calls
          name: '[Context and Attachments](context/)'
    - Service Discovery:
        - description: Find providers through ZooKeeper or Nacos
          name: '[Service Discovery](service-discovery/)'
    - Configuration:
        - description: Combine code, files, environment variables and a configuration center
          name: '[Configuration](configuration/)'
    - Traffic Management:
        - description: Choose providers with routing and load balancing, and handle failed ones
          name: '[Traffic Management](traffic-management/)'
    - HTTP Access:
        - description: Open services to browsers and curl, and use HTTP/3
          name: '[HTTP Access](http/)'
    - TLS and Authentication:
        - description: Encrypt connections and check who calls
          name: '[TLS and Authentication](security/)'
    - Filters and Extensions:
        - description: Custom filters and extension points
          name: '[Filters and Extensions](extensibility/)'
    - Logging and Graceful Shutdown:
        - description: See what happens, and stop without failing calls
          name: '[Logging and Graceful Shutdown](logging-and-shutdown/)'
hide_feedback: true
hide_summary: true
no_list: true
---

A call starts with a [service definition](service-definition/) that both sides share. The consumer finds the providers through [service discovery](service-discovery/), and [traffic management](traffic-management/) chooses one of them. [Attachments](context/) travel along, [filters](extensibility/) run around the call, and [errors and timeouts](errors-and-timeouts/) decide how it ends. The other topics cover what surrounds the calls: configuration, access over HTTP, security and operation.

{{% docs/content_box %}}
