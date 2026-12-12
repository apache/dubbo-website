---
aliases:
    - /zh/docs3-v2/java-sdk/advanced-features-and-usage/security/tls/
    - /zh-cn/docs3-v2/java-sdk/advanced-features-and-usage/security/tls/
    - /zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/security/tls/
    - /zh-cn/overview/mannual/java-sdk/reference-manual/protocol/tls/
description: ' 了解在 Dubbo 的 TLS 保证传输安全'
linkTitle: TLS支持
title: TLS支持
type: docs
weight: 10
---





## 特性说明

内置的 Dubbo Netty Server 和新引入的 gRPC 协议都提供了基于 TLS 的安全链路传输机制。

TLS 的配置都有统一的入口。

## 使用场景

对全链路有加密需求的用户可以使用 TLS。

> 参考用例
[dubbo-samples-ssl](https://github.com/apache/dubbo-samples/tree/master/4-governance/dubbo-samples-ssl)

## 使用方式

### Provider 端
```java
SslConfig sslConfig = new SslConfig();
sslConfig.setServerKeyCertChainPath("path to cert");
sslConfig.setServerPrivateKeyPath(args[1]);
// 如果开启双向 cert 认证
if (mutualTls) {
  sslConfig.setServerTrustCertCollectionPath(args[2]);
}

ProtocolConfig protocolConfig = new ProtocolConfig("dubbo/grpc");
protocolConfig.setSslEnabled(true);
```
如果要使用的是 gRPC 协议，在开启 TLS 时会使用到协议协商机制，因此必须使用支持 ALPN 机制的 Provider，推荐使用的是 netty-tcnative，具体可参见 gRPC Java 社区的 [总结]( https://github.com/grpc/grpc-java/blob/master/SECURITY.md)


### Consumer 端

```java
if (!mutualTls) {}
    sslConfig.setClientTrustCertCollectionPath(args[0]);
} else {
    sslConfig.setClientTrustCertCollectionPath(args[0]);
    sslConfig.setClientKeyCertChainPath(args[1]);
    sslConfig.setClientPrivateKeyPath(args[2]);
}
```

为尽可能保证应用启动的灵活性，TLS Cert 的指定还能通过 -D 参数或环境变量等方式来在启动阶段根据部署环境动态指定，参考 Dubbo [配置读取规则](/zh-cn/docs/advanced/config-rule)


> 在服务调用的安全性上，Dubbo 在后续的版本中会持续投入，其中服务发现/调用的鉴权机制预计在接下来的版本中就会和大家见面。

## 轮换 TCP TLS 证书并定位建连失败

以下配置用于 [Java 3.3 开发分支](https://github.com/apache/dubbo/blob/3.3/docs/tcp-tls-rotation.md)的 Netty TCP 传输，覆盖 Dubbo 和 HTTP/2 Triple。原生 Istio 接管的端口请按 [xDS 证书生命周期](../../mesh/xds-operations/)处理。在应用已有证书配置上增加以下选项。

```properties
dubbo.ssl.refresh-interval-ms=10000
dubbo.ssl.server-handshake.enabled=true
dubbo.ssl.server-handshake.threads=4
dubbo.ssl.server-handshake.queue-capacity=1024
```

- 内置 `SslConfig` 文件证书提供者默认不轮询（间隔为 0）。示例每 10 秒检查一次。更新证书、私钥和信任材料后，使用**新连接**核对证书，已建立的连接保留原 TLS 会话。刷新失败时只有在旧证书仍有效的情况下才可以继续使用旧身份。自定义证书提供者自行负责刷新。
- 服务端默认将可委派的握手任务交给有界线程池，默认线程数为可用处理器数的一半向下取整，最少 1、最多 8。队列默认 1024，两个数值都必须为正。示例指定 4 个线程。高峰时先检查 CPU、建连频率和队列拒绝。
- 客户端 `connect.timeout` 覆盖 TCP 与 TLS，端口复用客户端还需在剩余时间内完成适用的 HTTP/2 前言。URL 参数 `ssl.handshake.timeout` 单独限制握手，默认 10000 毫秒。只增大它不会扩大总建连预算。

从消费者网络运行以下检查，替换地址和信任文件。二进制 Dubbo 去掉 `-alpn h2`。双向 TLS 另传获准的测试身份 `-cert client.pem -key client.key`。

```sh
openssl s_client -connect provider.example:50051 \
  -servername provider.example -verify_hostname provider.example \
  -CAfile ca.pem -verify_return_error -alpn h2 </dev/null
```

先确认 TCP 可达，再核对证书有效期、SAN、信任链和 HTTP/2 的 ALPN。握手成功后再查 RPC 截止时间。每个握手失败日志记录器在 10 秒窗口内最多输出 5 条，后续窗口可看到被抑制的数量。排查时可[短时调高日志级别](../../observability/rpc-diagnostics/)查看 `org.apache.dubbo.remoting.transport.netty4.ssl.SslContexts` 选择的 TLS 实现。
