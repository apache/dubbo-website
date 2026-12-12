---
description: Invoke a selected signature and instance, use Triple reflection and check affinity or script routing
linkTitle: Service debugging and routing
title: Debug services and verify routing in Admin
type: docs
weight: 7
---

This guide targets the Vue 3 console on [Dubbo Admin develop](https://github.com/apache/dubbo-admin/tree/develop). Debugging calls a real instance. Select a side-effect-free method in a test environment and confirm the mesh, service group and version first.

## Invoke a method

1. Open the debug tab in service details under resources. Select a provider instance and an exact method signature. Distinguish overloads by parameter type and recheck metadata after switching instances.
2. Enter an ordered JSON argument array. Use `["hello"]` for a string, `[["a","b"]]` for one list and `[]` for no arguments. For Java `char` use `["A"]`. Hessian2 sends a single-character string. Avoid multi-character strings and characters requiring two UTF-16 code units.
3. Add optional attachments and a timeout in milliseconds. Invoke the method and inspect `elapsedMs` and `rawResult`. Missing or nonpositive timeouts default to 3000 ms. Dubbo and Triple clients use the remaining budget, capped by any earlier outer deadline.

For authenticated Console API calls, send this JSON to `POST /api/v1/service/generic/invoke`. Substitute the actual names and signature. Add `group`, `version` and a string map of `attachments` as needed.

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

## Debug Triple IDL

Select a Triple endpoint with gRPC reflection enabled. The service, method, request and response types in the catalog must match the reflected descriptors. Only unary RPCs are supported. Supply exactly one ProtoJSON message in `args`, for example `[{"name":"Ada"}]`. Unknown fields are rejected. For secured endpoints requiring credentials, use a properly authenticated SDK client. This reflection path cannot supply them.

For signature errors check the metadata bound to the selected instance. Reflection is process-wide. Group and version cannot disambiguate conflicting descriptors for the same service name. If invocation succeeded but response encoding failed, the method already ran. Verify its outcome before considering a retry.

## Verify routing

Create a YAML rule on the affinity routing page under traffic governance. This application-scoped example uses the `region` attribute. Replace `demo-provider` with the test provider application and make the attribute available on both sides.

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

Reopen the saved rule to check the YAML. Send several requests from a normal consumer and compare the regions of the responding instances. A debug request pinned to one instance cannot verify consumer routing. Disable or remove the rule afterwards.

- For script routing, start from the editor's `v3.0`, `type: javascript` template. Keep the initial function returning the original `invokers`. Confirm runtime support before testing filtering in isolation.
- Confirm priority when creating condition rules. Recheck each address list after editing tag rules. For unexpected instance selection, review [provider tag order](../../java-sdk/tasks/traffic-management/isolation/) and [observability](../observability/).
