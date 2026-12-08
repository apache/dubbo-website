---
aliases:
    - /en/overview/core-features/traffic/tag-rule/
    - /en/overview/core-features/traffic/tag-rule/
description: ""
linkTitle: Tag Routing
title: Tag Routing Rules
type: docs
weight: 2
---



Tag routing divides instances of a service into different groups, constraining traffic with specific tags to flow only within designated groups. Different groups serve different traffic scenarios, achieving traffic isolation. This can be the basis for scenarios such as blue-green deployment and canary release. Currently, there are two ways to tag instances: `dynamic rule tagging` and `static rule tagging`. `Dynamic rule tagging` can dynamically enclose a group of machine instances at runtime, while `static rule tagging` requires instance restart to take effect. Dynamic rules have higher priority compared to static rules, and when both rules exist and conflict, dynamic rules will prevail.

This article discusses tag routing rules, specifically `dynamic rule tagging`.

Tag routing is a strictly isolated traffic system. For the same application, once tagged, the subset of addresses is isolated. Only requests with the corresponding tag can access this subset of addresses. This subset will no longer receive traffic without tags or with different tags.

For example, if we tag an application and divide it into three address subsets: tag-a, tag-b, and no tag, then the traffic accessing this application will either route to tag-a (when the request context dubbo.tag=tag-a), route to tag-b (dubbo.tag=tag-b), or route to the no tag address subset (dubbo.tag not set). There will be no mixed routing.

The scope of tag routing is the provider application, and the consumer application does not need to configure tag routing rules. All services within a provider application can only have one grouping rule. There will not be a situation where service A uses one routing rule and service B uses another. The following conditional routing example encloses an isolated environment `gray` in the `shop-detail` application. The `gray` environment includes all machine instances marked with `env=gray`.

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
The main body of the tag routing rule. Defines the target application for which the routing rule is effective, tag classification rules, and behaviors in specific scenarios.

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| configVersion | string | The version of the tag rule definition, currently available version is `v3.0` | Yes |
| key | string | The identifier of the target application that this rule is about to control| Yes |
| enabled | bool | Whether to enable this rule or not, set `enabled:false` to disable this rule. | Yes |
| tags | Tag[] | The tag definition of this rule. | Yes |
| force | bool | The behavior when the instance subset is empty after routing. `true` means return no provider exception while `false` means fallback to subset without any tags. | No |
| runtime | bool | Whether to run the routing rule for every RPC invocation or use routing cache if available. | No |

## Tag
Tag definition, filtering out a subset of addresses based on `match` conditions.

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| name | string | The name of the tag used to match the `dubbo.tag` value in the request context. | Yes |
| match | MatchCondition | A set of criteria to be met for instances to be classified as members of this tag.  | No |

## MatchCondition
Defines instance filtering conditions based on specific parameters in the Dubbo URL address.

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| key | string | The name of the key in the Dubbo URL address. | Yes |
| value | StringMatch (oneof) | The matching condition for the value in the Dubbo URL address. | Yes |

## Multiple Tags in dubbo.tag (Static Tag Routing)

The sections above describe `dynamic rule tagging`. Dubbo also supports `static rule tagging` by setting the `dubbo.tag` parameter on a provider instance URL. `dubbo.tag` accepts a **comma-separated, ordered list** of tag values, and the request's `dubbo.tag` matches a provider if it appears **anywhere** in that list. The order of the list is the priority — see below.

### Declaring Multiple Tags

`dubbo.tag` is a provider-side URL parameter. Each value in the comma-separated list is a tag the instance can serve. List **order** is what expresses priority.

For example, an instance that serves `tag1` and should also serve `tag2` and `tag3` when no higher-priority instance is available:

```properties
# provider side
dubbo.tag = tag1,tag2,tag3
```

Here the instance serves `tag1`, `tag2` and `tag3`; `tag1` is listed first so it is the highest-priority tag for this instance.

A common pattern: an instance that acts as a backup lists its own main tag first, then the tags it backs up at later positions (a later position is lower priority — the instance serves them only when no instance declares them earlier):

```properties
# a backup instance that primarily serves tagA but also backs up tagB
dubbo.tag = A,B
```

### Matching Order

When a request carries `dubbo.tag=X`, the router matches `X` against every provider's ordered `dubbo.tag` list and groups the matches by the **position** at which `X` is declared. The list order is the priority: a value at an earlier position is a higher-priority tier.

1. **Earliest-position tier wins**: among all providers that declare `X`, those that declare it at the **earliest (smallest) position** form the highest-priority tier and are returned alone; providers declaring `X` at a later position are only used when no earlier tier is non-empty. Tiers are not merged.
2. **No match → no-tag fallback**: if no provider declares `X` at any position and `dubbo.force.tag` is not enabled, the request falls back to providers that declare no `dubbo.tag` at all.

For example, given:

| Instance | dubbo.tag |
| --- | --- |
| A | tagA,tagB |
| B | tagB |

A request with `dubbo.tag=tagB` matches both instances, but instance B declares `tagB` at position 0 while instance A declares it at position 1. The position-0 tier `{B}` is non-empty, so it wins and instance A is excluded. A request with `dubbo.tag=tagA` matches only instance A (at position 0), so instance A is returned.

### Priority and Constraints

- `dubbo.force.tag=true` (force tag) disables the no-tag fallback: when no provider declares the requested tag at any position, no provider is returned.
- Multiple tags in `dubbo.tag` take effect under **static tag routing**. When an enabled dynamic tag rule (`TagRouterRule`) matches the requested tag, the dynamic rule takes precedence; for a tag the dynamic rule does not define, the ordered `dubbo.tag` list is still evaluated.
- `dubbo.tag` is a provider-side attribute; a same-named parameter configured on the consumer reference does not override the provider-declared value.
- Request tags are matched exactly against the list values.
