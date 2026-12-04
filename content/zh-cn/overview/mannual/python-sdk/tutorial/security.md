---
description: "用 TLS 加密连接，校验调用方身份，并压缩消息。"
linkTitle: TLS 与鉴权
title: TLS 与鉴权
type: docs
weight: 9
---

**默认情况下，Dubbo 以明文传输数据，并处理所有调用方的请求**，适合内网中的服务。当调用需要经过其他网络，或者只允许部分应用调用某个服务时，可以按需选择：

| 你的需求 | 使用 |
|---|---|
| 防止数据在传输途中被读取或篡改 | [TLS](#tls) |
| 只允许持有你所签发证书的调用方 | [双向 TLS](#mtls) |
| 只允许知道密钥，或使用你的注册中心的调用方 | [令牌](#token) |
| 用自己的规则校验调用方，例如签名凭证 | [过滤器](../extensibility/#filters) |
| 根据调用所代表的用户决定是否允许 | [附加参数和过滤器](#users) |
| 只为同一台机器上的程序提供服务 | [本机地址](#host) |
| 更快地传输较大的消息 | [压缩](#compression) |

## 用 TLS 加密连接 {#tls}

TLS 会加密连接，HTTPS 用的也是它。提供者出示证书，消费者检查自己是否信任签发证书的机构。

在提供者中，设置证书和对应的私钥：

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, TLSConfig

app = Dubbo(
    application=ApplicationConfig(name="tls-server"),
    protocols={"tri": ProtocolConfig(port=50051)},
    tls=TLSConfig(
        # 证书，向消费者证明提供者的身份
        certfile="server.pem",
        # 与证书对应的私钥，需要妥善保管
        keyfile="server.key",
    ),
)
```

在消费者中，设置要信任的颁发机构。如果证书由公共机构签发，写 `tls=TLSConfig()` 即可，不需要 `cafile`：

```python
# 信任由这个颁发机构签发的证书
app = Dubbo(tls=TLSConfig(cafile="ca.pem"))
greeter = app.refer(Greeter, url="tri://localhost:50051")
```

证书必须是为消费者所连接的名称签发的，这里是 `localhost`。如果证书是为其他名称签发的，请在消费者中把 `server_hostname` 设为该名称。

这些配置对整个应用生效，同时适用于 Triple 和 Dubbo 协议。

## 用双向 TLS 校验调用方 {#mtls}

只使用 TLS 时，消费者能确认提供者的身份，但提供者不知道是谁在调用。使用双向 TLS 时，双方都要出示证书。

在提供者中，加入为消费者签发证书的机构：

```python
# 设置 cafile 后，提供者只接受持有该机构所签发证书的调用方
TLSConfig(certfile="server.pem", keyfile="server.key", cafile="ca.pem")
```

在消费者中，加入自己的证书和私钥：

```python
# 消费者也要出示自己的证书
TLSConfig(cafile="ca.pem", certfile="client.pem", keyfile="client.key")
```

没有这种证书的调用方无法建立连接。

## 要求令牌 {#token}

令牌是一种简单的共享密钥。在提供者上设置：

```shell
DUBBO__PROVIDER__TOKEN=s3cret python server.py
```

没有携带令牌的调用会以 `PERMISSION_DENIED` 失败。通过注册中心发现提供者的消费者，会从注册中心得到令牌并自动发送，不需要修改代码。通过 `url` 直连的消费者，需要把令牌加到 URL 中：

```python
greeter = app.refer(Greeter, url="tri://127.0.0.1:50051?token=s3cret")
```

如果把令牌设为 `true`，提供者会随机生成一个令牌。这样，只有能访问注册中心的应用才能调用它，任何人都无法绕过注册中心直连。

令牌以原文发送。如果其他人可能读取到网络流量，请同时使用 TLS。

## 检查调用背后的用户 {#users}

证书和令牌说明的是哪个应用在调用，而这往往还不够：同一个 Web 应用既会代表普通员工发起调用，也会代表经理发起调用，两者能做的事情并不相同。完整地检查一次调用需要三步：

1. **确认应用。** 通过双向 TLS 或令牌，只允许你信任的应用。
2. **传递用户。** 由用户登录的那个应用把用户作为[附加参数](../context/)发送，服务会继续传递给自己调用的其他服务。
3. **检查权限。** 由提供者完成。方法级的规则适合放在[过滤器](../extensibility/#refuse)中；数据级的规则，例如“只能查看自己的订单”，适合写在服务中。

第二步是否可靠取决于第一步。没有第一步，任何调用方都可以自称是任何用户。

如何发送用户信息，参见 [Web 框架](../../integrations/web-frameworks/#identity)；包含过滤器的完整例子，参见 [AI 智能体](../../integrations/ai-agents/#access)。如果服务并不完全信任调用它的应用，请发送带签名的令牌而不是用户名，例如登录系统签发的 JWT，并在过滤器中校验签名。

## 只为本机提供服务 {#host}

提供者默认接受来自其他机器的连接。如果服务只供同一台机器上的程序使用，可以把 `host` 设为本机地址：

```python
ProtocolConfig(host="127.0.0.1", port=50051)
```

## 压缩消息 {#compression}

长文本等较大的消息，压缩后传输更快；较小的消息，压缩花费的时间往往比节省的更多。Triple 支持 `gzip`、`deflate` 和 `bzip2`：

```python
from dubbo.config import ConsumerConfig, TripleConfig

# 压缩该消费者发送的请求
app = Dubbo(consumer=ConsumerConfig(triple=TripleConfig(compressor="gzip")))
```

每一方只决定自己发送的消息是否压缩。如果响应也要压缩，请在提供者协议的 [`triple` 配置](../../configuration-reference/#triple)中设置 `compressor`。接收方会自动识别压缩过的消息，不需要配置。

## 完整示例 {#samples}

[16_tls](https://github.com/apache/dubbo-python/tree/main/samples/basics/16_tls)
