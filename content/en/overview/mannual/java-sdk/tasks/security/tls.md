---
aliases:
    - /en/docs3-v2/java-sdk/advanced-features-and-usage/security/tls/
    - /en/docs3-v2/java-sdk/advanced-features-and-usage/security/tls/
    - /en/overview/mannual/java-sdk/advanced-features-and-usage/security/tls/
    - /en/overview/mannual/java-sdk/reference-manual/protocol/tls/
description: 'Understand how TLS ensures transmission security in Dubbo'
linkTitle: TLS Support
title: TLS Support
type: docs
weight: 10
---





## Feature Description

The built-in Dubbo Netty Server and the newly introduced gRPC protocol provide TLS-based secure link transmission mechanisms.

TLS configuration has a unified entry point.

## Use Cases

Users with encryption requirements for end-to-end links can use TLS.

> Reference Use Case
[dubbo-samples-ssl](https://github.com/apache/dubbo-samples/tree/master/4-governance/dubbo-samples-ssl)

## Usage

### Provider Side
```java
SslConfig sslConfig = new SslConfig();
sslConfig.setServerKeyCertChainPath("path to cert");
sslConfig.setServerPrivateKeyPath(args[1]);
// If mutual cert authentication is enabled
if (mutualTls) {
  sslConfig.setServerTrustCertCollectionPath(args[2]);
}

ProtocolConfig protocolConfig = new ProtocolConfig("dubbo/grpc");
protocolConfig.setSslEnabled(true);
```
If using the gRPC protocol, protocol negotiation will be used when enabling TLS, so a Provider supporting the ALPN mechanism must be used, with netty-tcnative recommended. See the gRPC Java community's [summary]( https://github.com/grpc/grpc-java/blob/master/SECURITY.md).

### Consumer Side

```java
if (!mutualTls) {}
    sslConfig.setClientTrustCertCollectionPath(args[0]);
} else {
    sslConfig.setClientTrustCertCollectionPath(args[0]);
    sslConfig.setClientKeyCertChainPath(args[1]);
    sslConfig.setClientPrivateKeyPath(args[2]);
}
```

To ensure flexibility in application startup, the TLS Cert specification can also be dynamically set during startup based on the deployment environment using -D parameters or environment variables. Refer to Dubbo's `configuration reading rules`.

> Regarding the security of service calls, Dubbo will continue to invest in this area in future versions, with authentication mechanisms for service discovery/calls expected to be available in upcoming releases.

## Rotate TCP TLS certificates and diagnose connection failures

These settings apply to Netty TCP for Dubbo and HTTP/2 Triple on the [Java 3.3 development branch](https://github.com/apache/dubbo/blob/3.3/docs/tcp-tls-rotation.md). For native Istio ports follow the [xDS certificate lifecycle](../../mesh/xds-operations/). Add these options to an application with existing certificate settings.

```properties
dubbo.ssl.refresh-interval-ms=10000
dubbo.ssl.server-handshake.enabled=true
dubbo.ssl.server-handshake.threads=4
dubbo.ssl.server-handshake.queue-capacity=1024
```

- The built-in `SslConfig` file provider defaults to a zero interval, disabling polling. This example checks every ten seconds. After updating certificates, keys and trust material, inspect a **new connection**. Existing connections retain their TLS sessions. Failed refreshes can retain the previous identity only while its certificate remains valid. Custom providers own their refresh logic.
- Servers use a bounded executor for delegated handshake tasks by default. The default thread count is half the available processors rounded down, bounded to 1–8. The queue defaults to 1024. Both values must be positive. The example selects four threads. During spikes check CPU, connection churn and queue rejections.
- Client `connect.timeout` covers TCP and TLS together. On port-unification clients the remaining budget also covers the HTTP/2 preface when applicable. URL parameter `ssl.handshake.timeout` separately limits the handshake to 10000 ms by default. Increasing it alone leaves the total budget unchanged.

Run this from the consumer network with your address and trust file. Omit `-alpn h2` for binary Dubbo. For mutual TLS add an authorized test identity with `-cert client.pem -key client.key`.

```sh
openssl s_client -connect provider.example:50051 \
  -servername provider.example -verify_hostname provider.example \
  -CAfile ca.pem -verify_return_error -alpn h2 </dev/null
```

Check TCP reachability first, then validity dates, SANs, trust chains and HTTP/2 ALPN. After a successful handshake inspect RPC deadlines. Each handshake failure logger emits up to five entries per ten-second window and can report suppressed counts in the next window. [Temporarily enable debug logging](../../observability/rpc-diagnostics/) for `org.apache.dubbo.remoting.transport.netty4.ssl.SslContexts` to identify the TLS provider.
