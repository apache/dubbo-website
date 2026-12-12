---
aliases:
  - /zh/overview/reference/admin/tutorial/resources/script-rule/
  - /zh-cn/overview/reference/admin/tutorial/resources/script-rule/
description: ""
linkTitle: 脚本路由
no_list: true
title: 脚本路由
type: docs
weight: 8
---

## 规则说明

脚本路由（Script Routing）允许通过自定义脚本（如 JavaScript）动态编写路由筛选逻辑，根据当前可用的提供者列表（`invokers`）、调用信息（`invocation`）和上下文（`context`）返回最终可路由的实例子集，适用于条件路由和标签路由难以表达的复杂流量调度场景。

## 新增与编辑脚本路由规则

Dubbo Admin 在“流量管控 -> 脚本路由”中提供了 YAML 编辑器来管理脚本路由规则（规则后缀为 `.script-router`）。以下是一个应用级脚本路由规则示例：

```yaml
configVersion: v3.0
scope: application
key: shop-comment
enabled: true
type: javascript
script: |-
  (function route(invokers, invocation, context) {
    return invokers;
  })(invokers, invocation, context)
```

操作步骤：

1. 在左侧一级菜单“流量管控”中选择“脚本路由”，点击新增规则；
   <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="script-rule-list" src="/imgs/v3/reference/admin/console-new/script-rule/list.png"/>
2. 在 YAML 编辑器中填写 `scope`（`application` 或 `service`）、`key`、`type` 以及 `script` 路由脚本；
   <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="script-rule-editor" src="/imgs/v3/reference/admin/console-new/script-rule/editor.png"/>
3. 保存后，规则会下发到配置中心并在列表中展示，可在列表中继续编辑或删除该规则。
