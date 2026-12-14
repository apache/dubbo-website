---
description: 调用重载方法、双向验证 Java 服务和开放 HTTP 接口
linkTitle: 跨语言互通
title: Python 与 Java、gRPC 和 HTTP 互通
type: docs
weight: 6
---

## 双向调用 Java

[Java 互通示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/interop/java)用 Nacos 发现两个服务。`Greeter` 共享 Protobuf IDL，`UserService` 按 Java 接口映射。准备 JDK 17 或更新版本、Maven 和 Docker Compose，在[源码根目录](../quick-start/)运行以下命令。

```sh
python -m pip install '.[nacos]'
docker compose -f samples/compose.yaml up -d --wait
cd samples/interop/java
mvn -q -f java/pom.xml compile exec:java -Dexec.mainClass=org.apache.dubbo.samples.JavaServer
```

1. 在另一个终端进入 `samples/interop/java`，运行 `python python_client.py`。检查 `Hello, Alice, from Java!`，以及 `int 7`、`long 7` 两种重载结果。查询用户 42 故意触发异常，便于观察错误映射。
2. 停止 Java 提供者，运行 `python python_server.py`。另一个终端运行 `mvn -q -f java/pom.xml compile exec:java -Dexec.mainClass=org.apache.dubbo.samples.JavaClient`，检查 `Hello, Alice, from Python!`。双方都停止后，从仓库根目录运行 `docker compose -f samples/compose.yaml down`。

## 区分重载和对象类型

为同名 Java 方法提供不同的 Python 方法名，`@dubbo.method` 指向同一远端方法。使用 Dubbo 协议或 [Triple Wrapper](../custom-serialization/)，保留参数签名。

```python
import typing
import dubbo
import hessian2

@dubbo.service("org.apache.dubbo.samples.UserService")
class Users(typing.Protocol):
    @dubbo.method("pick")
    async def pick_int(self, value: int) -> str: ...

    @dubbo.method("pick")
    async def pick_long(self, value: hessian2.Long) -> str: ...
```

调用时分别传入 `7` 和 `hessian2.Long(7)`。用 `int | None` 表示示例中的装箱整数，`list[str]` 与 `tuple[str, ...]` 区分列表和数组。用 `@hessian2.java_class("org.apache.dubbo.samples.User")` 标注数据类，字段与 Java 类型对齐。见[完整契约](https://github.com/apache/dubbo-python/blob/v3.0.0/samples/interop/java/users.py)。没有本地契约的工具可以通过 [`app.refer_generic`](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/17_generic) 按服务名获取代理，在应用上下文内调用 `await users.call("get_user", 1)`。

## 开放 HTTP 和 gRPC

- **gRPC** 支持共享 IDL 的[一元和流式调用](../streaming/)。按 [gRPC 示例](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/interop/grpc)核对完整服务名和方法路径。可用 `TripleConfig` 的 `health_enabled`、`reflection_enabled` 控制健康检查和反射。
- **HTTP JSON** 在 [18_rest](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/18_rest) 目录运行 `python server.py`，再执行下面的请求。依次检查 200、404 和 OpenAPI 文档。在 `ProtocolConfig` 中配置 `triple=TripleConfig(rest=RestConfig(enabled=True, openapi=OpenAPIConfig(enabled=True)))`，并在契约上声明路由。按需要用 `CorsConfig` 限制浏览器来源。

```sh
curl -i http://127.0.0.1:50051/todos/1
curl -i http://127.0.0.1:50051/todos/9
curl -i http://127.0.0.1:50051/dubbo/openapi/openapi.json
```

- **HTTP/3** 需要安装 `.[http3]`、配置 TLS 并放通 UDP。[19_http3](https://github.com/apache/dubbo-python/tree/v3.0.0/samples/basics/19_http3) 配置 `TripleConfig(http3=Http3Config(enabled=True))`。客户端先走 HTTP/2，从 `alt-svc` 获知 HTTP/3，在 QUIC 不可用时继续使用 HTTP/2。
