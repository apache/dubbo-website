---
description: Configure an application with code, files, environment variables and a configuration center.
linkTitle: Configuration
title: Configuration
type: docs
weight: 6
---

The same application runs on your laptop, in a test environment and in production, with other ports and other registries each time. You can therefore set its configuration in several places, and combine them.

If a setting appears in more than one place, **the place with the higher priority applies**:

![Priority from high to low: code, environment variables, configuration center, files, defaults.](/imgs/python/en/configuration-priority.svg)

For example, if `server.yaml` sets port 50051 and an environment variable sets 50052, the application uses 50052. All other settings in the file stay in effect, because a source only replaces the keys that it sets.

Code comes first, so no file, environment variable or configuration center replaces what you set there. Only an [override rule](#override-rules) can change some of it at runtime. Use code for what never varies, and put settings that differ between environments in a file.

All sources use the same names. The [configuration reference](../../configuration-reference/) lists every setting and its default.

{{% alert title="If you have used Dubbo in another language" color="primary" %}}
The sections are the ones you know: `application`, `protocols`, `registries`, `provider` and `consumer`. One thing differs: durations are in seconds, not milliseconds.
{{% /alert %}}

| If you want to | See |
|---|---|
| Set something in a file, in code or in an environment variable | [Write the configuration](#sources) |
| Give one service or method a setting of its own | [Configure one service or one method](#scope) |
| Keep settings of many applications in one place | [Share configuration through a configuration center](#config-center) |
| Change a setting without a restart | [Change settings while applications run](#override-rules) |
| Check which settings take effect | [See the result](#result) |

## Write the configuration {#sources}

The same settings look like this in each form:

{{< tabpane text=true persist=disabled >}}
{{% tab header="File" %}}
Describe the application in `server.yaml`:

```yaml
# The name of the application
application:
  name: greeter-server

# What to serve on: Triple, on port 50051
protocols:
  tri:
    port: 50051

# Where to register the services
registries:
  default:
    address: zookeeper://127.0.0.1:2181

# Settings of the services that this application provides
provider:
  # Seconds that a call may take
  timeout: 1
```

Then pass the path of the file:

```python
# The path of the file is the first argument
app = Dubbo("server.yaml")
app.export(GreeterImpl())
```
{{% /tab %}}
{{% tab header="Code" %}}
Each section is a class of `dubbo.config`, and each key one of its arguments. Your editor can complete and check them:

```python
from dubbo import Dubbo
from dubbo.config import ApplicationConfig, ProtocolConfig, ProviderConfig, RegistryConfig

app = Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    protocols={"tri": ProtocolConfig(port=50051)},
    registries={"default": RegistryConfig(address="zookeeper://127.0.0.1:2181")},
    provider=ProviderConfig(timeout=1),
)
```
{{% /tab %}}
{{% tab header="Environment variables" %}}
Start the name with `DUBBO__`, and join the keys with two underscores:

```shell
# application.name
export DUBBO__APPLICATION__NAME=greeter-server
# protocols.tri.port
export DUBBO__PROTOCOLS__TRI__PORT=50051
# registries.default.address
export DUBBO__REGISTRIES__DEFAULT__ADDRESS=zookeeper://127.0.0.1:2181
# provider.timeout
export DUBBO__PROVIDER__TIMEOUT=1
python server.py
```

If the value is a list or a mapping, write it as JSON, such as `["a", "b"]`.
{{% /tab %}}
{{< /tabpane >}}

Most applications use a file for the settings of each environment, and environment variables for what changes with a single deployment, such as a port or a password.

Dubbo recognizes the format of a file by its suffix: `.yaml`, `.yml` or `.json`, and also `.properties` if you install the `properties` extra. You can pass several files. A later one overrides an earlier one, for example `Dubbo("base.yaml", "production.yaml")`.

## Configure one service or one method {#scope}

Some settings, such as timeouts, should differ between services. Set the common value for the whole application, then exceptions for a service, or for one of its methods. The most specific value applies:

```yaml
consumer:
  # For every call of this application
  timeout: 1
  references:
    org.apache.dubbo.samples.Greeter:
      # For calls to Greeter
      timeout: 2
      methods:
        ExportGreetings:
          # For this method only
          timeout: 5
```

`consumer` is for services that this application calls, and lists them under `references`. `provider` is for services that it provides, and lists them under `services`.

A service is listed under its interface, and a method under its name on the network. If you pass a `name` to `export` or `refer`, use that name instead of the interface.

## Share configuration through a configuration center {#config-center}

When many applications use the same registry or the same timeouts, you can keep these settings in one place, in ZooKeeper or Nacos:

```python
from dubbo.config import ApplicationConfig, ConfigCenterConfig

app = Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    # Read the shared configuration from here at startup
    config_center=ConfigCenterConfig(address="zookeeper://127.0.0.1:2181"),
)
```

At startup, the application reads the entry `dubbo.yaml` in the group `dubbo`. Write it like a configuration file. In ZooKeeper, the entry is the node `/dubbo/config/dubbo/dubbo.yaml`.

If you use a registry and set no `config_center`, the registry also serves as configuration center. If you don't want that, set `use_as_config_center` of the registry to `false`.

### Change settings while applications run {#override-rules}

The configuration above is read once, at startup. To change a setting at runtime, for example to allow more time while a database is slow, publish an override rule in the configuration center. All applications that it concerns apply it at once:

```yaml
configVersion: v3.0
# The rule is for one service
scope: service
key: org.apache.dubbo.samples.Greeter
enabled: true
configs:
  # Consumers of the service wait up to 3000 milliseconds
  - side: consumer
    parameters:
      timeout: 3000
```

The key to publish it under depends on what it is for:

| The rule is for | Key | Example |
|---|---|---|
| One service | `{interface}:{version}:{group}.configurators` | `org.apache.dubbo.samples.Greeter::.configurators` |
| One application | `{application}.configurators` | `greeter-server.configurators` |

In the first example, version and group are empty. The rules have the same format in every Dubbo language, so one rule works for all of them. That is also why the timeout in a rule is in milliseconds.

For consumers, a rule can change `timeout`, `retries`, `loadbalance`, `sticky` and `weight`, but not `cluster`. It applies to providers found through a registry, and not to those called by `url`.

## See the result {#result}

After the application has started, `app.config` holds the configuration that all sources add up to:

```python
async with app:
    print(app.config.provider)
    print(app.config.consumer)
```

When a setting doesn't take effect, the output shows which value has won. The usual causes are:

| What you see | Cause |
|---|---|
| The value from another source | That source has a higher priority, as shown at the top of this page. Most often it is the code |
| The right value, but calls behave differently | A setting for the service or method is [more specific](#scope), or a [rule](#override-rules) changes it at runtime |
| `None` | No source sets the key, for example because an environment variable lacks the prefix `DUBBO__`. Dubbo then uses the [default](../../configuration-reference/) |
| The application doesn't start, and reports `ConfigError` | A key is misspelled or in the wrong section. The message names it |

Rules don't appear in `app.config`, because they apply to single services while the application runs.

## Full samples {#samples}

[05_configuration](https://github.com/apache/dubbo-python/tree/main/samples/basics/05_configuration), [12_config_center](https://github.com/apache/dubbo-python/tree/main/samples/basics/12_config_center)
