---
description: 逐个主题学习 Dubbo Python。
linkTitle: 使用教程
title: 使用教程
type: docs
weight: 3
content:
    - 服务定义:
        - description: 用 IDL 或非 IDL 模式编写服务定义
          name: '[服务定义](service-definition/)'
    - Triple Content-Type:
        - description: 选择每次调用的消息格式，限制服务接收的格式并注册自定义编解码器
          name: '[Triple Content-Type](content-type/)'
    - 流式调用:
        - description: 在一次调用中收发多条消息
          name: '[流式调用](streaming/)'
    - 错误、超时与重试:
        - description: 报告和处理失败，限制调用时间
          name: '[错误、超时与重试](errors-and-timeouts/)'
    - 上下文与附加参数:
        - description: 随调用传递追踪 ID、用户信息等数据
          name: '[上下文与附加参数](context/)'
    - 服务发现:
        - description: 通过 ZooKeeper 或 Nacos 发现提供者
          name: '[服务发现](service-discovery/)'
    - 配置:
        - description: 组合使用代码、文件、环境变量和配置中心
          name: '[配置](configuration/)'
    - 流量管控:
        - description: 通过路由和负载均衡选择提供者，并应对故障
          name: '[流量管控](traffic-management/)'
    - HTTP 接入:
        - description: 向浏览器和 curl 开放服务，使用 HTTP/3
          name: '[HTTP 接入](http/)'
    - TLS 与鉴权:
        - description: 加密连接，校验调用方
          name: '[TLS 与鉴权](security/)'
    - 过滤器与扩展:
        - description: 自定义过滤器与扩展点
          name: '[过滤器与扩展](extensibility/)'
    - 日志与优雅停机:
        - description: 了解运行情况，停机时不影响调用
          name: '[日志与优雅停机](logging-and-shutdown/)'
hide_feedback: true
hide_summary: true
no_list: true
---

一次调用从双方共用的[服务定义](service-definition/)开始。消费者通过[服务发现](service-discovery/)找到提供者，再由[流量管控](traffic-management/)选择其中一个。[附加参数](context/)随调用一起传输，[过滤器](extensibility/)在调用前后执行，[错误与超时](errors-and-timeouts/)决定调用如何结束。其他主题围绕调用展开：配置、HTTP 接入、安全和运行。

{{% docs/content_box %}}
