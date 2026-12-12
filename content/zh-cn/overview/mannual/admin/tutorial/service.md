---
aliases:
  - /zh/overview/reference/admin/tutorial/resources/sevice/
  - /zh-cn/overview/reference/admin/tutorial/resources/service/
description: ""
linkTitle: 服务
no_list: true
title: 服务
type: docs
weight: 3
---

在 Dubbo 中，​服务​​是业务逻辑的最小协作单元（如一个 Java 接口），通过注册中心暴露接口定义与调用规则，直接参与服务注册、发现及治理。而在云原生场景中，​Kubernetes Service​​ 负责为容器化应用（如 Dubbo 服务实例）提供统一访问入口和负载均衡。两者的核心差异在于：​Dubbo 服务是业务逻辑的协作单元，聚焦接口定义与远程调用治理；而 K8s Service 是基础设施的网络抽象单元，聚焦流量分发与容器化资源的路由管理​​。如果没有特殊说明，Dubbo Admin中的服务（Service）指的就是第一种：[RPC接口集合](https://opensergo.io/zh-cn/docs/what-is-opensergo/concepts/)

## 分布

服务分布 Tab 展示了当前服务的**提供者**与**消费者**部署分布情况，帮助确认服务暴露与订阅是否符合预期：

- 可查看提供该服务及消费该服务的应用名、实例数量、实例地址（IP:Port）、分组/版本及调用参数等元数据；
- 点击对应的应用或实例可快速跳转查看更细粒度的运行状态。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-distribution" src="/imgs/v3/reference/admin/console-new/service/service-distribution.png"/>

## 调试

调试 Tab 提供了服务在线测试能力，开发者无需编写客户端代码即可直接验证服务端接口行为：

- **方法浏览**：左侧展示当前服务的全部方法及参数个数，支持按关键字快速搜索；
- **参数与调用**：顶部选择目标提供者实例，页面自动解析并展示入参 / 出参类型结构，填写 JSON 请求参数即可发起调用；
- **多协议支持**：同时支持传统 Dubbo 泛化调用以及基于反射的 Triple IDL 一元调用，执行后实时展示响应结果与调用耗时。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-debug" src="/imgs/v3/reference/admin/console-new/service/service-debug.png"/>

## 拓扑

拓扑 Tab 以当前服务为中心，可视化展示消费方应用、服务本身与提供方应用之间的调用依赖关系：

- 帮助快速梳理单个核心接口的上下游影响面，辅助变更评估与故障定位；
- 支持拖拽与缩放画布查看完整依赖链路。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-topology" src="/imgs/v3/reference/admin/console-new/service/service-topology.png"/>

## 监控

监控 Tab 以**服务（Service）维度**聚合展示该接口的实时调用指标（配置方式见[配置说明](../../configuration/#监控指标)）：

- 覆盖当前服务的请求量（QPS）、响应耗时分布（RT）、成功率与异常统计；
- 便于针对核心业务接口观察流量波动和 SLO 达成情况。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-metric-dashboard" src="/imgs/v3/reference/admin/console-new/service/service-metric.png"/>

## 链路追踪

链路追踪 Tab 聚焦当前服务维度的分布式调用链数据（配置方式见[配置说明](../../configuration/#链路追踪)）：

- 支持筛选最近调用该接口的 Trace 列表，快速定位慢请求或报错调用；
- 点击单条记录可查看端到端 Span 瀑布图及跨服务调用耗时。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-trace-dashboard" src="/imgs/v3/reference/admin/console-new/service/service-trace.png"/>

## 事件

事件 Tab 以时间线形式记录该服务相关的注册中心与治理事件：

- 涵盖消费者订阅变更、元数据更新及配置变更等事件记录；
- 支持按「全部 / 正常 / 告警」筛选，便于追溯接口侧的变化时间点。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-event" src="/imgs/v3/reference/admin/console-new/service/service-event.png"/>

## 场景配置

### 开始之前
1. [部署并打开shop商城项目](../../quickstart/)
2. [部署并打开Dubbo Admin](../../quickstart/)



### 超时时间
Dubbo 提供动态调整服务超时时间的能力，在无需重启应用的情况下调整服务的超时时间，这对于临时解决一些服务上下游依赖不稳定而导致的调用失败问题非常有效
商城项目通过`org.apache.dubbo.samples.UserService`提供用户信息管理服务，访问 http://localhost:8080/ 打开商城并输入任意账号密码，点击 Login 即可以正常登录到系统。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="timeout1" src="/imgs/v3/tasks/timeout/timeout1.png"/>
有些场景下，User 服务的运行速度会变慢，比如存储用户数据的数据库负载过高导致查询变慢，这时就会出现 UserService 访问超时的情况，导致登录失败。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="timeout2" src="/imgs/v3/tasks/timeout/timeout2.png"/>

在示例系统中，可通过下图 Timeout Login 模拟突发的 UserService 访问超时异常
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="timeout4" src="/imgs/v3/tasks/timeout/timeout4.png"/>

为了解决突发的登录超时问题，我们只需要适当增加 UserService 服务调用的等待时间即可。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="timeout3" src="/imgs/v3/tasks/timeout/timeout3.png"/>

在新版Dubbo Admin的控制台中，可以通过如下两种途径来调整超时时间。

1. 在动态配置原子规则的配置中，新增如下配置规则。
  ```yaml
  configVersion: v3.0
  enabled: true
  configs:
    - side: provider
      parameters:
        timeout: 2000
  ```
2. 找到`org.apache.dubbo.samples.UserService`的这个服务，在场景配置中，配置对应的超时时间。事实上，场景配置背后也是转化成了同样的动态配置规则下发到dubbo服务的。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-timeout" src="/imgs/v3/reference/admin/console-new/service/service-timeout.png"/>

保存后，尝试多次刷新页面，发现用户详情数据总是能正常显示，虽然有时由于重试的缘故加载时间会明显变长。

### 重试次数

重试次数用于定义消费者在调用失败后的自动重试次数​​，表示若首次调用失败，消费者会最多尝试 ​n 次重试，若仍失败则抛出异常。
在服务初次调用失败后，通过重试能有效的提升总体调用成功率。但也要注意重试可能带来的响应时间增长，系统负载升高等，另外，重试一般适用于只读服务，或者具有幂等性保证的写服务。

成功登录商城项目后，商城会默认在首页展示当前登录用户的详细信息。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="retry1" src="/imgs/v3/tasks/retry/retry1.png"/>
但有些时候，提供用户详情的 Dubbo 服务也会由于网络不稳定等各种原因变的不稳定，比如我们提供用户详情的 User 服务就很大概率会调用失败，导致用户无法看到账户的详细信息。用户账户详情查询失败后的系统界面如下：
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="retry4" src="/imgs/v3/tasks/retry/retry4.png"/>
商城为了获得带来更好的使用体验，用户信息的加载过程是异步的，因此用户信息加载失败并不会影响对整个商城页面的正常访问，但如果能始终展示完整的用户信息总能给使用者留下更好的印象。
考虑到访问用户详情的过程是异步的（隐藏在页面加载背后），只要最终数据能加载出来，适当的增加等待时间并不是大的问题。因此，我们可以考虑通过对每次用户访问增加重试次数的方式，提高服务详情服务的整体访问成功率。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="retry3" src="/imgs/v3/tasks/retry/retry3.png"/>

同样，我们有两种途径来动态调整重试次数
1. 在动态配置中，新增如下规则:
  ```yaml
    configVersion: v3.0
    enabled: true
    configs:
      - side: consumer
        parameters:
          retries: 5
  ```
2. 找到`org.apache.dubbo.samples.UserService`的服务，在场景配置中，配置重试次数为5即可。Admin背后会转化成同样的动态配置规则下发到Dubbo 服务。
  <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-retry" src="/imgs/v3/reference/admin/console-new/service/service-retry.png"/>

### 同区域优先
为了保证服务的整体高可用，我们经常会采用把服务部署在多个可用区(机房)的策略，通过这样的冗余/容灾部署模式，当一个区域出现故障的时候，我们仍可以保证服务整体的可用性。

当应用部署在多个不同机房/区域的时候，应用之间相互调用就会出现跨区域的情况，而跨区域调用会增加响应时间，影响用户体验。同机房/区域优先是指应用调用服务时，优先调用同机房/区域的服务提供者，避免了跨区域带来的网络延时，从而减少了调用的响应时间


Detail 应用和 Comment 应用都有双区域部署，其中 Detail v1 与 Comment v1 部署在区域 Beijing，Detail v2 与 Comment v2 部署在区域 Hangzhou 区域。为了保证服务调用的响应速度，我们需要增加同区域优先的调用规则，确保 Beijing 区域内的 Detail v1 始终默认调用 Comment v1，Hangzhou 区域内的 Detail v2 始终调用 Comment v2。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="region1" src="/imgs/v3/tasks/region/region1.png"/>
当同区域内的服务出现故障或不可用时，则允许跨区域调用。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="region2" src="/imgs/v3/tasks/region/region2.png"/>

正常登录商城系统后，首页默认展示商品详情信息，多次刷新页面，发现商品详情 (description) 与评论 (comment) 选项会出现多个不同版本的组合，结合上面 Detail 和 Comment 的部署结构，这说明服务调用并没有遵循同区域优先的原则。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="region3" src="/imgs/v3/tasks/region/region3.png"/>

因此，接下来我们需要添加同区域优先规则，保证：

beijing 区域的 Detail 服务调用同区域的 Comment 服务，即 description v1 与 comment v1 始终组合展示
hangzhou 区域的 Detail 服务调用同区域的 Comment 服务，即 description v2 与 comment v2 始终组合展示

在新版admin console上，找到对应服务的场景配置也，一键开启同区域优先即可
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="same-region-first" src="/imgs/v3/reference/admin/console-new/service/same-region-first.png"/>

同区域优先开启后，此时再尝试刷新商品详情页面，可以看到 description 与 comment 始终保持 v1 或 v2 的同步。
<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="region4" src="/imgs/v3/tasks/region/region4.png"/>

这个开关对应admin下发的规则如下：
```yml
configVersion: v3.0
enabled: true
force: false
key: org.apache.dubbo.samples.CommentService
conditions:
  - '=> region = $region'
```

### 参数路由

在灰度测试、VIP 用户分流或按业务主键隔离流量的场景下，往往需要根据 RPC 请求中的**具体参数值**将流量导向特定版本的提供者实例。

在服务场景配置的**参数路由**中，可以通过表单直接配置而无需手写条件路由表达式：

1. **选择方法**：从当前服务的真实方法列表中选择要生效的方法（例如 `DetailService.getItem`）；
2. **指定方法参数**：填写参数索引（从 `0` 开始）、匹配关系（如 `=`）和目标值；
3. **配置路由目的地**：通过提供者实例标签（如 `detailVersion = v2` 或 `region = hangzhou`）筛选目标实例子集。

<img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="service-param-route" src="/imgs/v3/reference/admin/console-new/service/service-param-route.png"/>

提交后，Dubbo Admin 会自动将其转化为对应的服务级条件路由规则（`ConditionRoute`）下发到配置中心。

