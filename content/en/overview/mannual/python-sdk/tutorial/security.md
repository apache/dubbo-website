---
description: "Encrypt connections with TLS, check who calls, and compress messages."
linkTitle: TLS and Authentication
title: TLS and Authentication
type: docs
weight: 9
---

**By default, Dubbo sends data unencrypted and serves every caller**, as suits services inside a private network. When calls cross other networks, or only some applications may call a service, choose what you need:

| You want to | Use |
|---|---|
| Prevent others from reading or changing the data on its way | [TLS](#tls) |
| Admit only callers with a certificate from you | [Mutual TLS](#mtls) |
| Admit only callers that know a secret, or that use your registry | [Token](#token) |
| Admit callers by rules of your own, such as signed credentials | A [filter](../extensibility/#filters) |
| Decide by the user for whom a call is made | [Attachments and a filter](#users) |
| Serve only programs on the same machine | [A local address](#host) |
| Send large messages faster | [Compression](#compression) |

## Encrypt connections with TLS {#tls}

TLS encrypts a connection; HTTPS uses it as well. The provider presents a certificate, and the consumer checks that it trusts whoever issued it.

In the provider, set the certificate and its private key:

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, TLSConfig

app = Dubbo(
    application=ApplicationConfig(name="tls-server"),
    protocols={"tri": ProtocolConfig(port=50051)},
    tls=TLSConfig(
        # The certificate proves to consumers who the provider is
        certfile="server.pem",
        # The private key that belongs to it; keep it secret
        keyfile="server.key",
    ),
)
```

In the consumer, set the authority to trust. If the certificate comes from a public authority, `tls=TLSConfig()` without `cafile` is enough:

```python
# Trust certificates issued by this authority
app = Dubbo(tls=TLSConfig(cafile="ca.pem"))
greeter = app.refer(Greeter, url="tri://localhost:50051")
```

The certificate must be issued for the name that the consumer connects to, here `localhost`. If it is issued for another name, set that as `server_hostname` in the consumer.

These settings apply to the whole application, over both Triple and Dubbo.

## Check callers with mutual TLS {#mtls}

With TLS alone, the consumer knows the provider, but the provider doesn't know who calls. With mutual TLS, both sides present a certificate.

In the provider, add the authority that issues the certificates of your consumers:

```python
# With cafile, the provider accepts only callers whose certificate this authority issued
TLSConfig(certfile="server.pem", keyfile="server.key", cafile="ca.pem")
```

In the consumer, add its certificate and key:

```python
# The consumer now presents a certificate of its own
TLSConfig(cafile="ca.pem", certfile="client.pem", keyfile="client.key")
```

A caller without such a certificate can't connect.

## Require a token {#token}

A token is a simple shared secret. Set it on the provider:

```shell
DUBBO__PROVIDER__TOKEN=s3cret python server.py
```

Calls without the token fail with `PERMISSION_DENIED`. Consumers that find the provider through a registry get the token from there and send it by themselves, with no change to their code. A consumer that calls by `url` adds it to the URL:

```python
greeter = app.refer(Greeter, url="tri://127.0.0.1:50051?token=s3cret")
```

If you set the token to `true`, the provider makes up a random one. Then only applications with access to your registry can call it, and nobody can bypass the registry with a direct call.

A token is sent as it is, so use TLS as well if others could read the traffic.

## Check the user behind a call {#users}

Certificates and tokens tell which application is calling. Often that isn't enough. The same web application calls for an employee and for a manager, and they may not do the same things. Checking a call completely takes three steps:

1. **Identify the application.** Mutual TLS or a token lets in only applications that you trust.
2. **Pass on the user.** The application where the user signed in sends the user as an [attachment](../context/). Services pass it on to the services that they call.
3. **Check the permission.** This is up to the provider. A [filter](../extensibility/#refuse) suits rules about methods, and the service itself suits rules about data, such as "only your own orders".

The second step is only as reliable as the first. Without it, any caller could claim to be any user.

[Web frameworks](../../integrations/web-frameworks/#identity) shows how to send the user, and [AI agents](../../integrations/ai-agents/#access) has a complete example with a filter. If the services don't fully trust the applications that call them, send a signed token instead of a name, such as a JWT from your login system, and verify the signature in the filter.

## Serve the local machine only {#host}

A provider normally accepts connections from other machines. For a service that only programs on the same machine use, set the local address as `host`:

```python
ProtocolConfig(host="127.0.0.1", port=50051)
```

## Compress messages {#compression}

Large messages, such as long texts, are faster to send when they are compressed. For small ones, compressing takes more time than it saves. Triple supports `gzip`, `deflate` and `bzip2`:

```python
from dubbo.config import ConsumerConfig, TripleConfig

# Compress the requests that this consumer sends
app = Dubbo(consumer=ConsumerConfig(triple=TripleConfig(compressor="gzip")))
```

Each side decides about the messages that it sends. To compress responses too, set `compressor` in the [`triple` settings](../../configuration-reference/#triple) of the provider's protocol. The receiver recognizes compressed messages without any setting.

## Full sample {#samples}

[16_tls](https://github.com/apache/dubbo-python/tree/main/samples/basics/16_tls)
