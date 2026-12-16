---
aliases:
    - /zh/overview/core-features/traffic/tag-rule/
    - /zh-cn/overview/core-features/traffic/tag-rule/
description: ""
linkTitle: 标签路由
title: 标签路由规则
type: docs
weight: 2
---



标签路由通过将某一个服务的实例划分到不同的分组，约束具有特定标签的流量只能在指定分组中流转，不同分组为不同的流量场景服务，从而达到实现流量隔离的目的，可以作为蓝绿发布、灰度发布等场景能力的基础。目前有两种方式可以对实例打标，分别是`动态规则打标`和`静态规则打标`。`动态规则打标` 可以在运行时动态的圈住一组机器实例，而 `静态规则打标` 则需要实例重启后才能生效，其中，动态规则相较于静态规则优先级更高，而当两种规则同时存在且出现冲突时，将以动态规则为准。

本文要讲的就是标签路由规则就是 `动态规则打标`。

标签路由是一套严格隔离的流量体系，对于同一个应用而言，一旦打了标签则这部分地址子集就被隔离出来，只有带有对应标签的请求流量可以访问这个地址子集，这部分地址不再接收没有标签或者具有不同标签的流量。

举个例子，如果我们将一个应用进行打标，打标后划分为 tag-a、tag-b、无 tag 三个地址子集，则访问这个应用的流量，要么路由到 tag-a (当请求上下文 dubbo.tag=tag-a)，要么路由到 tag-b (dubbo.tag=tag-b)，或者路由到无 tag 的地址子集 (dubbo.tag 未设置)，不会出现混调的情况。

标签路由的作用域是提供者应用，消费者应用无需配置标签路由规则。一个提供者应用内的所有服务只能有一条分组规则，不会有服务 A 使用一条路由规则、服务 B 使用另一条路由规则的情况出现。以下条件路由示例，在 `shop-detail` 应用中圈出了一个隔离环境 `gray`，`gray` 环境包含所有带有 `env=gray` 标识的机器实例。

```yaml
configVersion: v3.0
force: true
enabled: true
key: shop-detail
tags:
  - name: gray
    match:
      - key: env
        value:
          exact: gray
```
## TagRule
标签路由规则主体。定义路由规则生效的目标应用、标签分类规则以及一些特定场景下的行为。

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| configVersion | string | The version of the tag rule definition, currently available version is `v3.0` | Yes |
| key | string | The identifier of the target application that this rule is about to control| Yes |
| enabled | bool | Whether enable this rule or not, set `enabled:false` to disable this rule. | Yes |
| tags | Tag[] | The tag definition of this rule. | Yes |
| force | bool | The behaviour when the instance subset is empty after routing. `true` means return no provider exception while `false` means fallback to subset without any tags. | No |
| runtime | bool | Whether run routing rule for every rpc invocation or use routing cache if available. | No |

## Tag
标签定义，根据 `match` 条件筛选出一部分地址子集。

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| name | string | The name of the tag used to match the `dubbo.tag` value in the request context. | Yes |
| match | MatchCondition | A set of criterion to be met for instances to be classified as member of this tag.  | No |

## MatchCondition
定义实例过滤条件，根据 Dubbo URL 地址中的特定参数进行过滤。

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| key | string | The name of the key in the Dubbo url address. | Yes |
| value | StringMatch (oneof) | The matching condition for the value in the Dubbo url address. | Yes |

## dubbo.tag 中的多个标签（静态标签路由）

前文描述的是 `动态规则打标`。Dubbo 同样支持在 provider 实例 URL 上通过 `dubbo.tag` 参数进行 `静态规则打标`。`dubbo.tag` 接受**以逗号分隔、有序**的标签值列表，请求携带的 `dubbo.tag` 只要出现在该列表的**任意位置**即视为命中。列表的顺序即为优先级——详见下文。

### 声明多个标签

`dubbo.tag` 是 provider 侧 URL 参数，逗号分隔列表中的每个值都是该实例可服务的标签。**列表顺序**才是用来表达优先级的。

例如，一个服务 `tag1`、并希望在无更高优先级实例时也服务 `tag2`、`tag3` 的实例：

```properties
# provider 端配置
dubbo.tag = tag1,tag2,tag3
```

上例中该实例可服务 `tag1`、`tag2`、`tag3`；`tag1` 排在最前，因此对该实例而言是最高优先级的标签。

一种常见做法是：一个作为备份的实例，把自身主标签放在最前，再把它兜底的其他标签放在后面（位置靠后意味着优先级更低，只有没有更早声明该标签的实例时它才会承接）：

```properties
# 一个备份实例：主要服务 tagA，同时也兜底 tagB
dubbo.tag = A,B
```

### 匹配顺序

当请求携带 `dubbo.tag=X` 时，路由器将 `X` 与每个 provider 的有序 `dubbo.tag` 列表进行匹配，并按 `X` 被声明的**位置**对命中结果分组。列表顺序即为优先级：位置越靠前（越小），优先级越高。

1. **最早位置的一档胜出**：在所有声明了 `X` 的 provider 中，把 `X` 声明在**最早（最小）位置**的那一组构成最高优先级的一档，**仅返回这一档**；把 `X` 声明在更靠后位置的 provider 只有在更早的位置都没有命中实例时才会被使用。各档之间不会合并。
2. **未命中 → 无标签兜底**：如果没有任何 provider 在任意位置声明了 `X`，且未开启 `dubbo.force.tag`，则回落到没有声明任何 `dubbo.tag` 的 provider。

例如，给定：

| 实例 | dubbo.tag |
| --- | --- |
| A | tagA,tagB |
| B | tagB |

请求 `dubbo.tag=tagB` 同时命中两个实例，但实例 B 把 `tagB` 声明在位置 0，实例 A 声明在位置 1。位置 0 的一档 `{B}` 非空，因此胜出，实例 A 被排除。请求 `dubbo.tag=tagA` 只命中实例 A（位置 0），因此返回实例 A。

### 优先级与约束

- `dubbo.force.tag=true`（强制标签）关闭无标签回落：当没有任何 provider 在任意位置声明请求 tag 时，直接返回无可用 provider。
- `dubbo.tag` 中的多个标签在**静态标签路由**下生效。当已启用的动态标签规则（`TagRouterRule`）匹配到请求 tag 时，动态规则优先；对于动态规则未定义的 tag，仍会对有序 `dubbo.tag` 列表进行计算。
- `dubbo.tag` 是 provider 侧属性，消费端 reference 上配置的同名参数不会覆盖 provider 声明的值。
- 请求 tag 与列表中的值进行精确匹配。
