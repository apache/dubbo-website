---
description: 通过实例和方法签名执行调用，验证 Triple 反射、亲和和脚本路由
linkTitle: 服务调试与路由
title: 在 Admin 中调试服务和验证路由
type: docs
weight: 7
---

本页适用 [Dubbo Admin develop](https://github.com/apache/dubbo-admin/tree/develop) 的 Vue 3 控制台。服务调试会调用真实实例。请在测试环境选择无副作用的方法，先核对当前 Mesh、服务分组和版本。

## 调用一个方法

1. 在资源管理中进入服务详情的调试页，选择提供者实例和具体方法签名。重载方法要区分参数类型，切换实例后重新核对元数据。
2. 按参数顺序填写 JSON 数组。字符串参数用 `["hello"]`，一个列表参数用 `[["a","b"]]`，无参方法用 `[]`。Java `char` 可用 `["A"]`，Hessian2 按单字符字符串发送。不要填多字符文本或需要两个 UTF-16 码元的字符。
3. 根据需要填写附件和毫秒超时，执行后查看 `elapsedMs` 和 `rawResult`。超时未设置或非正时默认 3000 毫秒。Dubbo 和 Triple 客户端使用剩余预算，外层请求更早到期时以更短时间为准。

使用已认证的控制台 API 时，向 `POST /api/v1/service/generic/invoke` 发送如下 JSON。替换名称与签名，`group`、`version` 和字符串映射 `attachments` 按实际情况添加。

```json
{
  "mesh": "test-mesh",
  "serviceName": "example.EchoService",
  "instanceName": "provider-1",
  "methodName": "echo",
  "signature": "java.lang.String->java.lang.String",
  "args": ["hello"],
  "timeoutMs": 1500
}
```

## 调试 Triple IDL

选择暴露 Triple 且启用 gRPC 反射的实例。目录中的服务、方法、请求和响应类型必须与反射描述符一致。仅支持一元 RPC。`args` 中恰好放一条 ProtoJSON 消息，例如 `[{"name":"Ada"}]`，未知字段会报错。该反射调用路径不支持需要凭据的安全端点，使用已配置身份的 SDK 客户端验证此类服务。

签名不匹配时核对所选实例绑定的元数据。反射是进程级的，不能靠分组和版本区分同一服务名下不兼容的描述符。若返回“调用成功但响应编码失败”，方法已经执行，检查结果后再决定是否重试。

## 验证路由

在流量治理的亲和性路由页面新建 YAML 规则。下例以应用为作用域，使用 `region` 属性。把 `demo-provider` 改成测试提供者应用名，确认调用双方都能提供该属性。

```yaml
configVersion: v3.1
scope: application
key: demo-provider
enabled: true
runtime: true
affinityAware:
  key: region
  ratio: 80
```

保存后重新打开规则核对 YAML，并从正常消费应用连续发起多次请求，对比命中实例的地域。上面的调试功能已指定实例，无法替代消费端路由验证。测试完成后停用或移除规则。

- 脚本路由使用独立编辑页。以编辑器自带的 `v3.0`、`type: javascript` 模板开始，先保留返回原 `invokers` 的逻辑，确认目标 SDK 支持脚本规则，再在隔离环境验证筛选效果。
- 新建条件路由时确认优先级，编辑标签路由时回读各标签下的地址列表。遇到实例选择异常时，结合[服务端标签顺序](../../java-sdk/tasks/traffic-management/isolation/)和[观测数据](../observability/)排查。
