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

## Static Tag Backup Fallback (Backup Tag)

The sections above describe `dynamic rule tagging`. Dubbo also supports `static rule tagging` by setting the `dubbo.tag` parameter on a provider instance URL. When a request's `dubbo.tag` matches no provider's primary tag, the default behavior is to fall back to all providers without a tag. In canary/test scenarios this is often not flexible enough — you may want a provider to also serve fallback traffic for other tags when its own primary tag has no traffic. For this purpose Dubbo lets you declare backup tags inside `dubbo.tag` using the `-backup` suffix.

### Declaring Backup Tags in dubbo.tag

`dubbo.tag` is a provider-side URL parameter that accepts a comma-separated list of tag values. A value **ending with `-backup` is a backup tag**; its tag name is the value with the `-backup` suffix removed. A value not ending with `-backup` is a primary tag. The `-backup` suffix is only a marker that says "this tag is a backup" — **it never participates in equality comparison**.

For example, a provider whose primary tag is `tag1` and that also declares it can back up `tag2` and `tag3`:

```properties
# provider side
dubbo.tag = tag1,tag2-backup,tag3-backup
```

Here `tag1` is the primary tag, while `tag2-backup` and `tag3-backup` mean the instance can serve as a backup for `tag2` and `tag3`.

The static tag routing order is (the consumer requests a plain tag, without `-backup`):

1. **Primary match**: the request `dubbo.tag` equals one of the non-`-backup` values in the provider's `dubbo.tag`;
2. **Backup match**: the request `dubbo.tag` equals the name (suffix stripped) of one of the `-backup` values in the provider's `dubbo.tag`;
3. If still no match and `dubbo.force.tag` is not enabled, fall back to providers that declare no `dubbo.tag` at all.

For example, when a request with `dubbo.tag=tag2` finds no instance whose primary tag is `tag2` in the application, the instance above serves that traffic as a backup (matching its `tag2-backup` value).

### dubbo.recent.backup.tag

`dubbo.recent.backup.tag` (default `false`) enables "nearest fallback" mode: when both the primary tag and the exact backup match miss, it picks the **nearest** backup tag name upward in dictionary order (the smallest backup tag name not less than the request tag) and routes to the instance set under that backup tag. This suits swimlane isolation scenarios with hierarchically ranked tags — traffic for a given level, when no same-level instance exists, automatically floats up to the nearest higher-level swimlane.

For example, given the following `dubbo.tag` declarations in an application:

| Instance | dubbo.tag |
| --- | --- |
| A | tag1-backup |
| B | tag5-backup |

A request with `dubbo.tag=tag3` misses both the primary tag and the exact backup match; with `dubbo.recent.backup.tag=true` enabled, the smallest backup tag name not less than `tag3` is `tag5`, so traffic routes to instance B.

> When no qualifying backup tag exists (all backup tag names are less than the request tag), routing still falls back to providers that declare no `dubbo.tag` by default.

### Priority and Constraints

- `dubbo.force.tag=true` (force tag) has the highest priority: when enabled and the request tag misses the primary tag, **the exact backup-match fallback still applies** (it is still "routing by tag"), but the `dubbo.recent.backup.tag` nearest fallback and the no-tag fallback are skipped. If both the primary tag and the backup tag miss, no provider is returned.
- Backup tags (the `-backup` suffix) and `dubbo.recent.backup.tag` take effect only under **static tag routing**. When an enabled dynamic tag rule (`TagRouterRule`) is configured for the application, routing takes the dynamic branch and backup tags are not evaluated.
- `dubbo.tag` is a provider-side attribute; a same-named parameter configured on the consumer reference does not override the provider-declared value.
- The `-backup` suffix is only a marker; matching always compares the tag name with the suffix stripped, and `-backup` itself never enters equality. Therefore request tags should not carry the `-backup` suffix — a request tag ending in `-backup` matches no primary or backup tag.
