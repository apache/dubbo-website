---
description: Every setting of Dubbo for Python, with its default.
linkTitle: Configuration Reference
title: Configuration Reference
type: docs
weight: 6
---

If you are new to configuring Dubbo, start with [Configuration](../tutorial/configuration/), which explains which source wins.

<pre class="config-tree">
<a href="#application">application</a>                     name, version and registered address of the application
<a href="#protocols">protocols</a>                       protocols and ports to serve on
├── <a href="#dubbo">dubbo</a>                       the Dubbo protocol
└── <a href="#triple">triple</a>                      the Triple protocol
    ├── <a href="#http3">http3</a>                   HTTP/3
    └── <a href="#rest">rest</a>                    plain HTTP
        ├── <a href="#cors">cors</a>                calls from other websites
        └── <a href="#openapi">openapi</a>             OpenAPI document and Swagger UI
<a href="#registries">registries</a>                      where to register and discover services
<a href="#provider">provider</a>                        services that the application provides
└── <a href="#services">services</a>                    one service
    └── <a href="#methods">methods</a>                 one method
<a href="#consumer">consumer</a>                        services that the application calls
├── <a href="#triple">triple</a>                      calls over the Triple protocol
└── <a href="#references">references</a>                  one service
    └── <a href="#methods">methods</a>                 one method
<a href="#config-center">config_center</a>                   where to read shared configuration
<a href="#metadata-report">metadata_report</a>                 where to store metadata
<a href="#tls">tls</a>                             certificates and encryption
<a href="#shutdown">shutdown</a>                        how long stopping may take
</pre>

Each section below is a part of the configuration file, and also a class in `dubbo.config`. Each key is a field of that class. So these two are equivalent:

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

All durations are in seconds, and all sizes in bytes. Keys described as a list take a list even for a single value, such as `["*"]`.

The keys under `parameters` are URL parameters, which are the same in every Dubbo language. Durations there are in milliseconds, for example `session: 30000`.

## application {#application}

`ApplicationConfig`

| Key | Default | Description |
|---|---|---|
| `name` | Not set | Name of the application. Required if a registry is configured |
| `version` | Not set | Version of the application |
| `owner` | Not set | People responsible for the application, separated by commas |
| `organization` | Not set | Organization that owns the application |
| `architecture` | Not set | Architecture of the application, such as a business domain |
| `environment` | Not set | Environment, such as `develop`, `test` or `product` |
| `metadata_type` | `local` | Where consumers read the metadata of instances: `local` from the instance, `remote` from the metadata center or registry |
| `advertised_host` | Found automatically | Address to register instead of the one it listens on. Also set by `DUBBO_IP_TO_REGISTRY` |
| `advertised_port` | The port it listens on | Port to register instead of the one it listens on. Also set by `DUBBO_PORT_TO_REGISTRY` |

## protocols {#protocols}

`ProtocolConfig`, by name. Without any, the application serves `tri` on port 50051.

| Key | Default | Description |
|---|---|---|
| `name` | The key of the protocol | Protocol: `tri` or `dubbo` |
| `host` | `0.0.0.0` | Address to listen on |
| `port` | `50051` for `tri`, `20880` for `dubbo` | Port to listen on; `0` lets the operating system choose |
| `advertised_port` | That of `application` | Port to register instead of the one it listens on |
| `dubbo` | Not set | Settings of a `dubbo` server, see [below](#dubbo) |
| `triple` | Not set | Settings of a `tri` server, see [below](#triple) |
| `parameters` | Not set | Further URL parameters |

### dubbo {#dubbo}

`DubboProtocolConfig`. The Dubbo protocol is for applications that already use it. For new services, use [`triple`](#triple).

| Key | Default | Description |
|---|---|---|
| `payload` | 8 MiB | Largest request or response body, in bytes |
| `heartbeat` | `60` | Seconds without traffic in one direction before the consumer sends a heartbeat |
| `heartbeat_timeout` | 3 × `heartbeat` | Seconds without receiving anything before the connection closes; at least twice `heartbeat` |
| `max_concurrent_calls` | `200` | Calls served at once; further calls are refused. `0` means no limit |

### triple {#triple}

`TripleConfig`. Under a protocol, it applies to the server. Under `consumer` or a reference, it applies to the calls made. `health_enabled`, `reflection_enabled` and `rest` only have an effect on a server, `connect_timeout` only on calls.

| Key | Default | Description |
|---|---|---|
| `content_types` | Not set | Server only. Restrict the [Triple formats](../tutorial/content-type/) accepted by all services on this protocol |
| `max_receive_message_size` | 4 MiB | Largest message received, in bytes |
| `compressor` | Not set | Compression of the messages sent: `gzip`, `deflate` or `bzip2` |
| `max_concurrent_streams` | `100` | Calls that the other side may run at once on one connection |
| `initial_window_size` | 1 MiB, growing to 16 MiB | Bytes that the other side may send on one call before it waits |
| `connection_initial_window_size` | 16 MiB | Bytes that the other side may send on one connection before it waits |
| `max_header_list_size` | 64 KiB | Largest header block received, in bytes |
| `keep_alive_interval` | Not set | Seconds without traffic before a PING checks the connection. If not set, no PING is sent |
| `keep_alive_timeout` | `20` | Seconds to wait for the answer to a PING before the connection closes |
| `connect_timeout` | `3` | Seconds that a consumer waits for a connection |
| `health_enabled` | `false` | Whether to serve the gRPC health service |
| `reflection_enabled` | `false` | Whether to serve the gRPC reflection service |
| `http3` | Not set | HTTP/3, see [below](#http3) |
| `rest` | Not set | Plain HTTP, see [below](#rest) |
| `parameters` | Not set | Further options of the protocol |

### triple.http3 {#http3}

`Http3Config`

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Whether to serve or use HTTP/3. Requires TLS and `apache-dubbo[http3]` |
| `negotiation` | `true` | Whether a consumer starts on HTTP/2 and waits for the provider to announce HTTP/3. `false` uses HTTP/3 only |
| `max_concurrent_streams` | Triple's | Calls that the other side may run at once on one connection |
| `initial_window_size` | Triple's | Bytes that the other side may send on one call before it waits |
| `connection_initial_window_size` | Triple's | Bytes that the other side may send on one connection before it waits |
| `max_concurrent_uni_streams` | `3` | Unidirectional streams that the other side may open at once; at least 3 |
| `initial_uni_window_size` | 256 KiB | Bytes that the other side may send on one unidirectional stream before it waits |
| `idle_timeout` | `30` | Seconds without traffic before the connection closes; `0` means no limit |
| `max_ack_delay` | `0.025` | Seconds that an acknowledgement may be delayed; less than 16.384 |
| `ack_delay_exponent` | `3` | Exponent of the encoded acknowledgement delays, from 0 to 20 |
| `disable_active_migration` | `false` | Whether the other side must keep its address while connected |
| `congestion_control` | `cubic` | `cubic`, `reno` or `bbr` |

### triple.rest {#rest}

`RestConfig`

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Whether to serve methods over plain HTTP |
| `enable_default_mapping` | `true` | Whether methods without a route are served at `/{interface}/{method}` |
| `cors` | Not set | CORS, see [below](#cors) |
| `openapi` | Not set | OpenAPI document, see [below](#openapi) |

### triple.rest.cors {#cors}

`CorsConfig`

| Key | Default | Description |
|---|---|---|
| `allowed_origins` | Not set | List of the origins that may call, or of `*`. If not set, CORS is off |
| `allowed_methods` | `GET`, `HEAD`, `POST` | List of the HTTP methods that they may use, or of `*` |
| `allowed_headers` | Any | List of the request headers that they may send |
| `exposed_headers` | Not set | List of further response headers that scripts may read, or of `*` |
| `allow_credentials` | `false` | Whether they may send cookies and other credentials. Not allowed with the origin `*` |
| `max_age` | `1800` | Seconds that a browser may cache a preflight response |

### triple.rest.openapi {#openapi}

`OpenAPIConfig`

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Whether to serve the document, Swagger UI and ReDoc |
| `path` | `/dubbo/openapi` | Path that they are served under |
| `info_title` | `Dubbo OpenAPI` | Title of the document |
| `info_version` | `1.0.0` | Version of the document |
| `info_description` | Not set | Description of the document |
| `servers` | The URL of the document | List of the URLs that the API is reached at |
| `security_schemes` | Not set | OpenAPI security schemes by name. They only describe the API, and don't check calls |
| `security` | Not set | OpenAPI security requirements of every operation |
| `settings` | Not set | Settings of Swagger UI and ReDoc, such as `swagger-ui.cdn` |

## registries {#registries}

`RegistryConfig`, by name.

| Key | Default | Description |
|---|---|---|
| `address` | Required | URL of the registry, such as `zookeeper://127.0.0.1:2181`. List further hosts after commas |
| `group` | Not set | Separates the data from that of others in the same cluster. In ZooKeeper, this is the root node, `dubbo` by default. In Nacos, it is the group, `DEFAULT_GROUP` by default |
| `namespace` | Not set | Nacos namespace ID; `public` if not set. ZooKeeper ignores it |
| `mode` | `all` | `interface`, `instance` or `all`, see [Service discovery](../tutorial/service-discovery/#mode) |
| `register` | `true` | Whether to register services and references |
| `subscribe` | `true` | Whether references discover providers through it |
| `preferred` | `false` | Whether its providers are called first when a reference uses several registries |
| `zone` | Not set | Zone of the registry, which the `registry.zone` attachment of a call can select |
| `weight` | `100` | Share of the calls when a reference uses several registries |
| `parameters` | Not set | Further options, such as `session` |
| `use_as_config_center` | The first suitable registry | Whether the registry is also the configuration center if `config_center` isn't set |

## provider {#provider}

`ProviderConfig`. The defaults of all services that the application provides.

| Key | Default | Description |
|---|---|---|
| `group` | Not set | Group of the services |
| `version` | Not set | Version of the services |
| `timeout` | Not set | Seconds that a unary call may take; used by consumers that discover the provider and set none |
| `weight` | `100` | Share of the calls that the provider takes |
| `warmup` | `600` | Seconds over which the weight rises to its full value after registration |
| `tag` | Not set | Tag for [tag routing](../tutorial/traffic-management/#tag) |
| `content_types` | Not set | Accepted Triple formats, intersected with protocol and method restrictions |
| `serialization` | `protobuf` for `tri`, `hessian2` for `dubbo` | `protobuf`, `hessian2`, `json` or `msgpack` for `tri`; only `hessian2` for `dubbo` |
| `registries` | All | List of the registries to register with, by name |
| `protocols` | All | List of the protocols to serve on, by name |
| `filters` | Not set | List of the [filters](../tutorial/extensibility/#filters), by name, outermost first |
| `token` | Not set | Secret that each call must carry; `true` generates a random one, `false` requires none |
| `accesslog` | `false` | Whether to log each call |
| `executes` | Not set | Calls of each method served at once; `0` means no limit |
| `tps` | Not set | Calls of each service served in each `tps_interval`, all methods together; `0` means no limit |
| `tps_interval` | `60` | Length of the interval of `tps`, in seconds |
| `parameters` | Not set | Further URL parameters |
| `services` | Not set | Settings of single services, by the name that they are exported with |

### provider.services {#services}

`ServiceConfig`, by the name of the service, which is its interface unless `export` is given a `name`. It takes the keys of `provider` except `services`, and these:

| Key | Default | Description |
|---|---|---|
| `deprecated` | `false` | Whether consumers log a warning the first time they call each method |
| `methods` | Not set | Settings of single methods, see [below](#methods) |

## consumer {#consumer}

`ConsumerConfig`. The defaults of all references of the application.

| Key | Default | Description |
|---|---|---|
| `group` | Not set | Group of the services to call |
| `version` | Not set | Version of the services to call |
| `timeout` | The provider's, or `1` | Seconds that a unary call may take |
| `retries` | `2` | Further attempts after an attempt of a unary call fails with `UNAVAILABLE`. With the cluster `failback`, calls repeated in the background, `3` by default |
| `cluster` | `failover` | [Cluster fault tolerance](../tutorial/traffic-management/#cluster) strategy |
| `loadbalance` | `random` | [Load balancing](../tutorial/traffic-management/#loadbalance) strategy |
| `sticky` | `false` | Whether to keep calling the same provider while it is available |
| `check` | `true` | Whether the application fails to start if no provider is connected within 3 seconds |
| `tag` | Not set | Tag to ask for, unless a call asks for one itself |
| `protocol` | Not set | Filter direct and discovered addresses by protocol, such as `tri` or `dubbo` |
| `content_type` | Not set | Request [Content-Type](../tutorial/content-type/) for Triple, overridable per method or call |
| `http_version` | Not set | Triple defaults to `"2"`. Use `"1.1"` only for unary HTTP requests without gRPC framing |
| `serialization` | `protobuf` for `tri`, `hessian2` for `dubbo` | `protobuf`, `hessian2`, `json` or `msgpack` for `tri`; only `hessian2` for `dubbo` |
| `registries` | All | List of the registries to discover providers in, by name. A reference with `urls` only uses those that it sets itself |
| `triple` | Not set | Settings of calls over `tri`, see [above](#triple) |
| `filters` | Not set | List of the filters that run once for each call, by name, outermost first |
| `attempt_filters` | Not set | List of the filters that run for each attempt, by name, outermost first |
| `routers` | `tag`, `condition` | List of the routers, by name, in order |
| `actives` | Not set | Calls of each method made to one provider at once; `0` means no limit |
| `parameters` | Not set | Further URL parameters |
| `references` | Not set | Settings of single references, by the name that they are referred to with |

### consumer.references {#references}

`ReferenceConfig`, by the name of the reference, which is its interface unless `refer` is given a `name`. It takes the keys of `consumer` except `references`, and these:

| Key | Default | Description |
|---|---|---|
| `urls` | Not set | List of the providers to call directly, such as `["tri://10.0.0.5:50051"]` |
| `provided_by` | Found automatically | List of the applications that provide the service, by name, for application-level discovery |
| `methods` | Not set | Settings of single methods, see [below](#methods) |

## methods {#methods}

`MethodConfig`, by the name of the method on the wire, under a service or reference. A key that isn't set takes the value of the service or reference. The last column shows where each key has an effect:

| Key | Has an effect on |
|---|---|
| `content_types` | Service |
| `content_type` | Reference |
| `timeout` | Service, reference |
| `retries` | Reference |
| `loadbalance` | Reference |
| `sticky` | Reference |
| `actives` | Reference |
| `weight` | Service |
| `executes` | Service |
| `tps` | Service |
| `tps_interval` | Service |
| `deprecated` | Service |

## config_center {#config-center}

`ConfigCenterConfig`. If not set, a registry is used, see [Configuration](../tutorial/configuration/#config-center).

| Key | Default | Description |
|---|---|---|
| `address` | Required | URL of the configuration center, such as `zookeeper://127.0.0.1:2181` |
| `namespace` | Not set | Separates environments. In ZooKeeper, entries are under `/{namespace}/config`, and the namespace is `dubbo` if not set. In Nacos, this is the namespace ID, `public` if not set |
| `group` | `dubbo` | Group of the entry |
| `config_file` | `dubbo.yaml` | Key of the entry |
| `format` | Suffix of `config_file` | Format of the entry, such as `yaml` |
| `timeout` | `30` | Seconds that each operation may take |
| `check` | `true` | Whether the application fails to start if the entry can't be read |
| `parameters` | Not set | Further options, such as `session` |

## metadata_report {#metadata-report}

`MetadataReportConfig`. The metadata center of application-level discovery. If not set, the metadata is stored in each registry.

| Key | Default | Description |
|---|---|---|
| `address` | Required | URL of the metadata center, such as `zookeeper://127.0.0.1:2181` |
| `group` | Not set | Separates the data from that of others in the same ZooKeeper cluster; `dubbo` if not set. Nacos ignores it |
| `namespace` | Not set | Nacos namespace ID; `public` if not set. ZooKeeper ignores it |
| `parameters` | Not set | Further options, such as `timeout` |

## tls {#tls}

`TLSConfig`. If not set, connections aren't encrypted.

| Key | Default | Description |
|---|---|---|
| `certfile` | Not set | PEM file of the certificate chain to present. Required for a provider, unless `server_context` is set |
| `keyfile` | Not set | PEM file of the private key, unless `certfile` contains it |
| `cafile` | Not set | PEM file of the authorities to trust. If not set, a consumer trusts those of the system, and a provider asks for no certificate. If set on a provider, clients must present one |
| `server_hostname` | Host of the provider | Name that the certificate of the provider must be valid for |
| `server_context` | Not set | An `ssl.SSLContext` for the provider side, instead of files. Only in code. For `tri`, it must offer ALPN `h2` |
| `client_context` | Not set | An `ssl.SSLContext` for the consumer side, instead of files. Only in code. For `tri`, it must offer ALPN `h2` |

## shutdown {#shutdown}

`ShutdownConfig`

| Key | Default | Description |
|---|---|---|
| `unregister_wait` | `3` | Seconds that services keep serving after they leave the registries |
| `grace` | `10` | Seconds that stopping may take in total |
