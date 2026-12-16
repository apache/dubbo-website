---
description: Dubbo Python 的全部配置项及其默认值。
linkTitle: 配置参考
title: 配置参考
type: docs
weight: 6
---

刚开始配置 Dubbo 时，请先阅读[配置](../tutorial/configuration/)，其中说明了各配置来源的优先级。

<pre class="config-tree">
<a href="#application">application</a>                     应用的名称、版本和注册地址
<a href="#protocols">protocols</a>                       提供服务所用的协议和端口
├── <a href="#dubbo">dubbo</a>                       Dubbo 协议
└── <a href="#triple">triple</a>                      Triple 协议
    ├── <a href="#http3">http3</a>                   HTTP/3
    └── <a href="#rest">rest</a>                    普通 HTTP 接入
        ├── <a href="#cors">cors</a>                来自其他网站的调用
        └── <a href="#openapi">openapi</a>             OpenAPI 文档和 Swagger UI
<a href="#registries">registries</a>                      在哪里注册和发现服务
<a href="#provider">provider</a>                        应用提供的服务
└── <a href="#services">services</a>                    单个服务
    └── <a href="#methods">methods</a>                 单个方法
<a href="#consumer">consumer</a>                        应用调用的服务
├── <a href="#triple">triple</a>                      通过 Triple 协议发起的调用
└── <a href="#references">references</a>                  单个服务
    └── <a href="#methods">methods</a>                 单个方法
<a href="#config-center">config_center</a>                   从哪里读取共用配置
<a href="#metadata-report">metadata_report</a>                 元数据存放在哪里
<a href="#tls">tls</a>                             证书与加密
<a href="#shutdown">shutdown</a>                        停止过程的时间限制
</pre>

下面的每个部分既是配置文件中的一部分，也是 `dubbo.config` 中的一个类；每个键就是这个类的一个字段。因此，以下两种写法等价：

```yaml
# server.yaml
application:
  name: greeter-server
protocols:
  tri:
    port: 50051
    triple:
      # 8 MiB
      max_receive_message_size: 8388608
provider:
  timeout: 2
```

```python
Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    protocols={
        "tri": ProtocolConfig(
            port=50051,
            # 8 MiB
            triple=TripleConfig(max_receive_message_size=8388608),
        ),
    },
    provider=ProviderConfig(timeout=2),
)
```

所有时长以秒为单位，所有大小以字节为单位。说明中标为列表的配置项，即使只有一个值也要写成列表，例如 `["*"]`。

`parameters` 中的键是 URL 参数，在各语言的 Dubbo 中相同。其中的时长以毫秒为单位，例如 `session: 30000`。

## application {#application}

`ApplicationConfig`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `name` | 未设置 | 应用名称。配置了注册中心时必填 |
| `version` | 未设置 | 应用版本 |
| `owner` | 未设置 | 应用负责人，用逗号分隔 |
| `organization` | 未设置 | 应用所属的组织 |
| `architecture` | 未设置 | 应用所属的架构，例如业务领域 |
| `environment` | 未设置 | 运行环境，例如 `develop`、`test` 或 `product` |
| `metadata_type` | `local` | 消费者从哪里读取实例的元数据：`local` 表示从实例读取，`remote` 表示从元数据中心或注册中心读取 |
| `advertised_host` | 自动查找 | 注册时使用的地址，用来代替监听地址。也可以用 `DUBBO_IP_TO_REGISTRY` 设置 |
| `advertised_port` | 监听的端口 | 注册时使用的端口，用来代替监听端口。也可以用 `DUBBO_PORT_TO_REGISTRY` 设置 |

## protocols {#protocols}

`ProtocolConfig`，以名称为键。没有配置任何协议时，应用在 50051 端口提供 `tri`。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `name` | 协议的键 | 协议：`tri` 或 `dubbo` |
| `host` | `0.0.0.0` | 监听的地址 |
| `port` | `tri` 为 `50051`，`dubbo` 为 `20880` | 监听的端口，`0` 表示由操作系统分配 |
| `advertised_port` | 与 `application` 相同 | 注册时使用的端口，用来代替监听端口 |
| `dubbo` | 未设置 | `dubbo` 服务端的配置，参见[下文](#dubbo) |
| `triple` | 未设置 | `tri` 服务端的配置，参见[下文](#triple) |
| `parameters` | 未设置 | 其他 URL 参数 |

### dubbo {#dubbo}

`DubboProtocolConfig`。Dubbo 协议用于对接已经使用它的应用，新服务请使用 [`triple`](#triple)。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `payload` | 8 MiB | 请求体或响应体的最大字节数 |
| `heartbeat` | `60` | 某个方向上没有流量多少秒后，由消费者发送心跳 |
| `heartbeat_timeout` | `heartbeat` 的 3 倍 | 多少秒没有收到任何数据后关闭连接，至少为 `heartbeat` 的 2 倍 |
| `max_concurrent_calls` | `200` | 同时处理的调用数，超出的调用会被拒绝。`0` 表示不限制 |

### triple {#triple}

`TripleConfig`。位于协议之下时，对服务端生效；位于 `consumer` 或某个引用之下时，对发起的调用生效。`health_enabled`、`reflection_enabled` 和 `rest` 只对服务端有效，`connect_timeout` 只对发起的调用有效。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `content_types` | 未设置 | 仅服务端生效。限定该协议下所有服务可接受的 [Triple 消息格式](../tutorial/content-type/) |
| `max_receive_message_size` | 4 MiB | 接收消息的最大字节数 |
| `compressor` | 未设置 | 发送消息时使用的压缩方式：`gzip`、`deflate` 或 `bzip2` |
| `max_concurrent_streams` | `100` | 对端在一个连接上可以同时进行的调用数 |
| `initial_window_size` | 1 MiB，可增长至 16 MiB | 对端在一次调用上最多可以发送多少字节，之后需要等待 |
| `connection_initial_window_size` | 16 MiB | 对端在一个连接上最多可以发送多少字节，之后需要等待 |
| `max_header_list_size` | 64 KiB | 接收的头部块的最大字节数 |
| `keep_alive_interval` | 未设置 | 没有流量多少秒后发送 PING 检查连接。未设置时不发送 PING |
| `keep_alive_timeout` | `20` | 等待 PING 响应的秒数，超过后关闭连接 |
| `connect_timeout` | `3` | 消费者等待连接建立的秒数 |
| `health_enabled` | `false` | 是否提供 gRPC 健康检查服务 |
| `reflection_enabled` | `false` | 是否提供 gRPC 反射服务 |
| `http3` | 未设置 | HTTP/3 配置，参见[下文](#http3) |
| `rest` | 未设置 | 普通 HTTP 访问的配置，参见[下文](#rest) |
| `parameters` | 未设置 | 协议的其他选项 |

### triple.http3 {#http3}

`Http3Config`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `false` | 是否提供或使用 HTTP/3。需要 TLS 和 `apache-dubbo[http3]` |
| `negotiation` | `true` | 消费者是否先使用 HTTP/2，等提供者声明支持 HTTP/3 后再切换。`false` 表示只使用 HTTP/3 |
| `max_concurrent_streams` | 与 Triple 相同 | 对端在一个连接上可以同时进行的调用数 |
| `initial_window_size` | 与 Triple 相同 | 对端在一次调用上最多可以发送多少字节，之后需要等待 |
| `connection_initial_window_size` | 与 Triple 相同 | 对端在一个连接上最多可以发送多少字节，之后需要等待 |
| `max_concurrent_uni_streams` | `3` | 对端可以同时打开的单向流数量，至少为 3 |
| `initial_uni_window_size` | 256 KiB | 对端在一个单向流上最多可以发送多少字节，之后需要等待 |
| `idle_timeout` | `30` | 没有流量多少秒后关闭连接，`0` 表示不限制 |
| `max_ack_delay` | `0.025` | 确认可以延迟的秒数，必须小于 16.384 |
| `ack_delay_exponent` | `3` | 编码确认延迟时使用的指数，取值 0 到 20 |
| `disable_active_migration` | `false` | 连接期间对端是否必须保持地址不变 |
| `congestion_control` | `cubic` | `cubic`、`reno` 或 `bbr` |

### triple.rest {#rest}

`RestConfig`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `false` | 是否通过普通 HTTP 提供方法 |
| `enable_default_mapping` | `true` | 没有路由的方法是否通过 `/{接口名}/{方法名}` 提供 |
| `cors` | 未设置 | CORS 配置，参见[下文](#cors) |
| `openapi` | 未设置 | OpenAPI 文档的配置，参见[下文](#openapi) |

### triple.rest.cors {#cors}

`CorsConfig`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `allowed_origins` | 未设置 | 允许访问的来源列表，`*` 表示任意来源。未设置时关闭 CORS |
| `allowed_methods` | `GET`, `HEAD`, `POST` | 允许使用的 HTTP 方法列表，`*` 表示任意方法 |
| `allowed_headers` | 任意 | 允许发送的请求头列表 |
| `exposed_headers` | 未设置 | 脚本可以额外读取的响应头列表，`*` 表示任意响应头 |
| `allow_credentials` | `false` | 是否允许发送 cookie 等凭证。不能与来源 `*` 同时使用 |
| `max_age` | `1800` | 浏览器可以缓存预检响应的秒数 |

### triple.rest.openapi {#openapi}

`OpenAPIConfig`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `false` | 是否提供文档、Swagger UI 和 ReDoc |
| `path` | `/dubbo/openapi` | 提供它们的路径 |
| `info_title` | `Dubbo OpenAPI` | 文档标题 |
| `info_version` | `1.0.0` | 文档版本 |
| `info_description` | 未设置 | 文档描述 |
| `servers` | 文档所在的 URL | API 的访问地址列表 |
| `security_schemes` | 未设置 | 按名称列出的 OpenAPI 安全方案。只用于描述 API，不会校验调用 |
| `security` | 未设置 | 每个操作的 OpenAPI 安全要求 |
| `settings` | 未设置 | Swagger UI 和 ReDoc 的设置，例如 `swagger-ui.cdn` |

## registries {#registries}

`RegistryConfig`，以名称为键。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `address` | 必填 | 注册中心的 URL，例如 `zookeeper://127.0.0.1:2181`。多个主机用逗号分隔 |
| `group` | 未设置 | 在同一集群中隔离不同的数据。在 ZooKeeper 中是根节点，默认为 `dubbo`；在 Nacos 中是分组，默认为 `DEFAULT_GROUP` |
| `namespace` | 未设置 | Nacos 命名空间 ID，未设置时为 `public`。ZooKeeper 会忽略它 |
| `mode` | `all` | `interface`、`instance` 或 `all`，参见[服务发现](../tutorial/service-discovery/#mode) |
| `register` | `true` | 是否注册服务和引用 |
| `subscribe` | `true` | 引用是否通过它发现提供者 |
| `preferred` | `false` | 引用使用多个注册中心时，是否优先调用它的提供者 |
| `zone` | 未设置 | 注册中心所在的区域，调用可以用附加参数 `registry.zone` 选择 |
| `weight` | `100` | 引用使用多个注册中心时，分到的调用比例 |
| `parameters` | 未设置 | 其他选项，例如 `session` |
| `use_as_config_center` | 第一个合适的注册中心 | 没有设置 `config_center` 时，是否同时作为配置中心 |

## provider {#provider}

`ProviderConfig`。应用所提供的全部服务的默认值。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `group` | 未设置 | 服务分组 |
| `version` | 未设置 | 服务版本 |
| `timeout` | 未设置 | 一元调用最多执行的秒数，供通过注册中心发现该提供者且没有设置超时的消费者使用 |
| `weight` | `100` | 提供者分到的调用比例 |
| `warmup` | `600` | 注册后权重升至完整值所需的秒数 |
| `tag` | 未设置 | 用于[标签路由](../tutorial/traffic-management/#tag)的标签 |
| `content_types` | 未设置 | 服务接受的 Triple 消息格式，与协议、方法等层级的限制取交集 |
| `serialization` | `tri` 为 `protobuf`，`dubbo` 为 `hessian2` | `tri` 可以使用 `protobuf`、`hessian2`、`json` 或 `msgpack`，`dubbo` 只能使用 `hessian2` |
| `registries` | 全部 | 要注册到的注册中心的名称列表 |
| `protocols` | 全部 | 提供服务所用协议的名称列表 |
| `filters` | 未设置 | [过滤器](../tutorial/extensibility/#filters)的名称列表，最外层的在最前 |
| `token` | 未设置 | 每次调用必须携带的令牌。`true` 表示随机生成，`false` 表示不需要 |
| `accesslog` | `false` | 是否记录每次调用 |
| `executes` | 未设置 | 每个方法同时处理的调用数，`0` 表示不限制 |
| `tps` | 未设置 | 每个服务在每个 `tps_interval` 内处理的调用数，所有方法合计，`0` 表示不限制 |
| `tps_interval` | `60` | `tps` 的时间窗口长度，单位为秒 |
| `parameters` | 未设置 | 其他 URL 参数 |
| `services` | 未设置 | 单个服务的配置，以导出服务时使用的名称为键 |

### provider.services {#services}

`ServiceConfig`，以服务的名称为键；除非调用 `export` 时传入了 `name`，否则名称就是接口名。它支持 `provider` 中除 `services` 以外的键，以及：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `deprecated` | `false` | 消费者首次调用每个方法时是否记录警告 |
| `methods` | 未设置 | 单个方法的配置，参见[下文](#methods) |

## consumer {#consumer}

`ConsumerConfig`。应用中全部引用的默认值。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `group` | 未设置 | 要调用的服务分组 |
| `version` | 未设置 | 要调用的服务版本 |
| `timeout` | 提供者的设置，没有则为 `1` | 一元调用最多执行的秒数 |
| `retries` | `2` | 一元调用的某次尝试以 `UNAVAILABLE` 失败后，最多再尝试的次数。集群策略为 `failback` 时，表示在后台重新调用的次数，默认为 `3` |
| `cluster` | `failover` | [集群容错](../tutorial/traffic-management/#cluster)策略 |
| `loadbalance` | `random` | [负载均衡](../tutorial/traffic-management/#loadbalance)策略 |
| `sticky` | `false` | 提供者可用时，是否一直调用同一个提供者 |
| `check` | `true` | 如果 3 秒内没有连接到提供者，应用是否启动失败 |
| `tag` | 未设置 | 要请求的标签，除非调用自身指定了标签 |
| `protocol` | 未设置 | 按协议筛选直连和注册发现的地址，例如 `tri` 或 `dubbo` |
| `content_type` | 未设置 | 发起 Triple 请求的 [Content-Type](../tutorial/content-type/)，可按方法或调用覆盖 |
| `http_version` | 未设置 | Triple 默认使用 `"2"`。`"1.1"` 仅适用于普通 HTTP 一元请求 |
| `serialization` | `tri` 为 `protobuf`，`dubbo` 为 `hessian2` | `tri` 可以使用 `protobuf`、`hessian2`、`json` 或 `msgpack`，`dubbo` 只能使用 `hessian2` |
| `registries` | 全部 | 用于发现提供者的注册中心的名称列表。设置了 `urls` 的引用只使用它自身设置的注册中心 |
| `triple` | 未设置 | 通过 `tri` 发起调用的配置，参见[上文](#triple) |
| `filters` | 未设置 | 每次调用执行一次的过滤器的名称列表，最外层的在最前 |
| `attempt_filters` | 未设置 | 每次尝试都执行的过滤器的名称列表，最外层的在最前 |
| `routers` | `tag`, `condition` | 路由的名称列表，按顺序执行 |
| `actives` | 未设置 | 每个方法同时向单个提供者发起的调用数，`0` 表示不限制 |
| `parameters` | 未设置 | 其他 URL 参数 |
| `references` | 未设置 | 单个引用的配置，以引用服务时使用的名称为键 |

### consumer.references {#references}

`ReferenceConfig`，以引用的名称为键；除非调用 `refer` 时传入了 `name`，否则名称就是接口名。它支持 `consumer` 中除 `references` 以外的键，以及：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `urls` | 未设置 | 直连的提供者地址列表，例如 `["tri://10.0.0.5:50051"]` |
| `provided_by` | 自动查找 | 提供该服务的应用名称列表，用于应用级服务发现 |
| `methods` | 未设置 | 单个方法的配置，参见[下文](#methods) |

## methods {#methods}

`MethodConfig`，位于服务或引用之下，以方法在网络上传输时使用的名称为键。没有设置的键使用服务或引用的值。最后一列说明各个键在哪里生效：

| 配置项 | 生效位置 |
|---|---|
| `content_types` | 服务 |
| `content_type` | 引用 |
| `timeout` | 服务、引用 |
| `retries` | 引用 |
| `loadbalance` | 引用 |
| `sticky` | 引用 |
| `actives` | 引用 |
| `weight` | 服务 |
| `executes` | 服务 |
| `tps` | 服务 |
| `tps_interval` | 服务 |
| `deprecated` | 服务 |

## config_center {#config-center}

`ConfigCenterConfig`。没有设置时使用注册中心，参见[配置](../tutorial/configuration/#config-center)。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `address` | 必填 | 配置中心的 URL，例如 `zookeeper://127.0.0.1:2181` |
| `namespace` | 未设置 | 用于隔离不同环境。在 ZooKeeper 中，条目位于 `/{namespace}/config` 下，未设置时命名空间为 `dubbo`；在 Nacos 中是命名空间 ID，未设置时为 `public` |
| `group` | `dubbo` | 条目所在的分组 |
| `config_file` | `dubbo.yaml` | 条目的键 |
| `format` | `config_file` 的后缀 | 条目的格式，例如 `yaml` |
| `timeout` | `30` | 每次操作最多持续的秒数 |
| `check` | `true` | 无法读取条目时，应用是否启动失败 |
| `parameters` | 未设置 | 其他选项，例如 `session` |

## metadata_report {#metadata-report}

`MetadataReportConfig`。应用级服务发现使用的元数据中心。没有设置时，元数据存储在各个注册中心。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `address` | 必填 | 元数据中心的 URL，例如 `zookeeper://127.0.0.1:2181` |
| `group` | 未设置 | 在同一 ZooKeeper 集群中隔离不同的数据，未设置时为 `dubbo`。Nacos 会忽略它 |
| `namespace` | 未设置 | Nacos 命名空间 ID，未设置时为 `public`。ZooKeeper 会忽略它 |
| `parameters` | 未设置 | 其他选项，例如 `timeout` |

## tls {#tls}

`TLSConfig`。没有设置时，连接不加密。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `certfile` | 未设置 | 要出示的证书链的 PEM 文件。提供者必填，除非设置了 `server_context` |
| `keyfile` | 未设置 | 私钥的 PEM 文件。如果 `certfile` 已包含私钥，则不需要 |
| `cafile` | 未设置 | 受信任的颁发机构的 PEM 文件。未设置时，消费者信任系统中的颁发机构，提供者不要求客户端出示证书；在提供者上设置后，客户端必须出示证书 |
| `server_hostname` | 提供者的主机名 | 提供者证书必须对其有效的名称 |
| `server_context` | 未设置 | 提供者一侧使用的 `ssl.SSLContext`，用来代替文件。只能在代码中设置。用于 `tri` 时，必须启用 ALPN `h2` |
| `client_context` | 未设置 | 消费者一侧使用的 `ssl.SSLContext`，用来代替文件。只能在代码中设置。用于 `tri` 时，必须启用 ALPN `h2` |

## shutdown {#shutdown}

`ShutdownConfig`

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `unregister_wait` | `3` | 从注册中心注销后继续服务的秒数 |
| `grace` | `10` | 整个停止过程最多持续的秒数 |
