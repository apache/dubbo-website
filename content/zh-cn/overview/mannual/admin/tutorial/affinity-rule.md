---
aliases:
  - /zh/overview/reference/admin/tutorial/resources/affinity-rule/
  - /zh-cn/overview/reference/admin/tutorial/resources/affinity-rule/
description: ""
linkTitle: 亲和路由
no_list: true
title: 亲和路由
type: docs
weight: 7
---

## 规则说明

亲和路由（Affinity Routing）用于按指定标签维度（如机房 / 可用区 `region`）优先将请求路由到与调用方具有相同标签值的提供者实例，在同标签可用实例比例低于设定阈值（`ratio`）时再降级到其他实例，常用于同机房 / 同区域优先调用场景。

## 新增与编辑亲和路由规则

Dubbo Admin 在“流量管控 -> 亲和路由”中提供了 YAML 编辑器来创建和修改亲和路由规则（规则后缀为 `.affinity-router`）。以下是一个应用级亲和路由规则示例：

```yaml
configVersion: v3.1
scope: application
key: shop-comment
enabled: true
runtime: true
affinityAware:
  key: region
  ratio: 80
```

上述规则表示：调用 `shop-comment` 应用时，优先路由到与消费者 `region` 标签一致的提供者实例；当同区域可用实例占比低于 `80%` 时，允许跨区域路由。

操作步骤：

1. 在左侧一级菜单“流量管控”中选择“亲和路由”，点击新增规则；
   <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="affinity-rule-list" src="/imgs/v3/reference/admin/console-new/affinity-rule/list.png"/>
2. 在 YAML 编辑器中按需修改 `scope`（`application` 或 `service`）、`key` 以及 `affinityAware`（`key`、`ratio`）配置；
   <img style="display:block;max-width:min(800px, 100%);height:auto;margin:12px 0;" alt="affinity-rule-editor" src="/imgs/v3/reference/admin/console-new/affinity-rule/editor.png"/>
3. 保存后，规则会下发到配置中心并在列表中展示，可在列表中继续编辑或删除该规则。
