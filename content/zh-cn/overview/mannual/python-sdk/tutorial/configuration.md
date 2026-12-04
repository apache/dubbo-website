---
aliases:
    - /zh-cn/overview/mannual/python-sdk/configuration/
description: 通过代码、文件、环境变量和配置中心配置应用。
linkTitle: 配置
title: 配置
type: docs
weight: 6
---

同一个应用会运行在你的电脑、测试环境和生产环境中，每次使用的端口和注册中心都不一样。因此，Dubbo 允许你在多个位置设置配置，并把它们组合起来。

如果同一个配置项出现在多个位置，**以优先级高的为准**：

![优先级从高到低：代码、环境变量、配置中心、文件、默认值。](/imgs/python/zh-cn/configuration-priority.svg)

例如，`server.yaml` 把端口设为 50051，而环境变量设为 50052，那么应用会使用 50052。文件中的其他配置仍然有效，因为每个来源只会覆盖它自己设置的键。

代码的优先级最高，文件、环境变量和配置中心都不会覆盖代码中的值，只有[动态配置规则](#override-rules)可以在运行时修改其中一部分。请只在代码中设置固定不变的内容，把随环境变化的配置放在文件中。

所有来源使用相同的名称。全部配置项及其默认值参见[配置参考](../../configuration-reference/)。

{{% alert title="如果你用过其他语言的 Dubbo" color="primary" %}}
各个部分与你熟悉的相同：`application`、`protocols`、`registries`、`provider` 和 `consumer`。有一点不同：时长的单位是秒，而不是毫秒。
{{% /alert %}}

| 你想要 | 参见 |
|---|---|
| 用文件、代码或环境变量设置配置 | [配置来源](#sources) |
| 为某个服务或方法单独设置 | [服务级与方法级配置](#scope) |
| 集中管理多个应用的配置 | [配置中心](#config-center) |
| 不重启就修改配置 | [动态配置规则](#override-rules) |
| 查看最终生效的配置 | [查看生效的配置](#result) |

## 配置来源 {#sources}

同样的配置，用不同形式编写分别如下：

{{< tabpane text=true persist=disabled >}}
{{% tab header="文件" %}}
在 `server.yaml` 中描述应用：

```yaml
# 应用名
application:
  name: greeter-server

# 用什么协议提供服务：Triple，50051 端口
protocols:
  tri:
    port: 50051

# 把服务注册到哪里
registries:
  default:
    address: zookeeper://127.0.0.1:2181

# 本应用所提供服务的配置
provider:
  # 调用的超时时间，单位为秒
  timeout: 1
```

然后传入文件路径：

```python
# 第一个参数是文件路径
app = Dubbo("server.yaml")
app.export(GreeterImpl())
```
{{% /tab %}}
{{% tab header="代码" %}}
每个部分对应 `dubbo.config` 中的一个类，每个键对应类的一个参数，编辑器可以自动补全并检查：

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
{{% tab header="环境变量" %}}
变量名以 `DUBBO__` 开头，各级键之间用两个下划线连接：

```shell
# 对应 application.name
export DUBBO__APPLICATION__NAME=greeter-server
# 对应 protocols.tri.port
export DUBBO__PROTOCOLS__TRI__PORT=50051
# 对应 registries.default.address
export DUBBO__REGISTRIES__DEFAULT__ADDRESS=zookeeper://127.0.0.1:2181
# 对应 provider.timeout
export DUBBO__PROVIDER__TIMEOUT=1
python server.py
```

如果值是列表或映射，请写成 JSON，例如 `["a", "b"]`。
{{% /tab %}}
{{< /tabpane >}}

大多数应用用文件保存各个环境的配置，用环境变量设置随单次部署变化的内容，例如端口或密码。

Dubbo 根据后缀识别文件格式：`.yaml`、`.yml` 或 `.json`；安装 `properties` extra 后，还支持 `.properties`。你可以传入多个文件，后面的覆盖前面的，例如 `Dubbo("base.yaml", "production.yaml")`。

## 服务级与方法级配置 {#scope}

超时时间等配置往往因服务而异。你可以先为整个应用设置通用值，再为某个服务或它的某个方法单独设置。越具体的配置优先级越高：

```yaml
consumer:
  # 对本应用的所有调用生效
  timeout: 1
  references:
    org.apache.dubbo.samples.Greeter:
      # 对调用 Greeter 生效
      timeout: 2
      methods:
        ExportGreetings:
          # 只对这个方法生效
          timeout: 5
```

`consumer` 用于本应用调用的服务，在 `references` 下逐个列出；`provider` 用于本应用提供的服务，在 `services` 下逐个列出。

服务以接口名为键，方法以它在网络上使用的名称为键。如果在 `export` 或 `refer` 中传入了 `name`，则用这个名称代替接口名。

## 配置中心 {#config-center}

当许多应用使用相同的注册中心或超时时间时，可以把这些配置集中存放在 ZooKeeper 或 Nacos 中：

```python
from dubbo.config import ApplicationConfig, ConfigCenterConfig

app = Dubbo(
    application=ApplicationConfig(name="greeter-server"),
    # 启动时从这里读取共用配置
    config_center=ConfigCenterConfig(address="zookeeper://127.0.0.1:2181"),
)
```

应用启动时会读取 `dubbo` 分组中的 `dubbo.yaml` 条目，内容的写法与配置文件相同。在 ZooKeeper 中，它对应节点 `/dubbo/config/dubbo/dubbo.yaml`。

如果使用了注册中心，但没有设置 `config_center`，注册中心会同时作为配置中心。如果不希望这样，请把注册中心的 `use_as_config_center` 设为 `false`。

### 动态配置规则 {#override-rules}

以上配置只在启动时读取一次。如果要在运行时修改，例如在数据库变慢时临时延长超时时间，可以在配置中心发布动态配置规则，相关的应用会立即生效：

```yaml
configVersion: v3.0
# 规则针对某一个服务
scope: service
key: org.apache.dubbo.samples.Greeter
enabled: true
configs:
  # 该服务的消费者最多等待 3000 毫秒
  - side: consumer
    parameters:
      timeout: 3000
```

发布时使用的键取决于规则针对的对象：

| 规则针对 | 键 | 示例 |
|---|---|---|
| 某一个服务 | `{接口}:{版本}:{分组}.configurators` | `org.apache.dubbo.samples.Greeter::.configurators` |
| 某一个应用 | `{应用名}.configurators` | `greeter-server.configurators` |

第一个示例中，版本和分组为空。规则的格式与其他语言的 Dubbo 相同，同一条规则对它们都有效，规则中的超时时间也因此以毫秒为单位。

对于消费者，规则可以修改 `timeout`、`retries`、`loadbalance`、`sticky` 和 `weight`，但不能修改 `cluster`。规则只对通过注册中心发现的提供者生效，对用 `url` 直连的不生效。

## 查看生效的配置 {#result}

应用启动后，`app.config` 中保存着所有来源合并后的配置：

```python
async with app:
    print(app.config.provider)
    print(app.config.consumer)
```

当某项配置没有生效时，可以从输出中看到最终采用的值。常见的原因有：

| 看到的结果 | 原因 |
|---|---|
| 来自其他来源的值 | 那个来源的优先级更高，参见本页开头的图，最常见的是代码 |
| 值是正确的，但调用的行为不同 | 针对服务或方法的配置[更具体](#scope)，或者有[规则](#override-rules)在运行时修改了它 |
| `None` | 没有任何来源设置这个键，例如环境变量缺少 `DUBBO__` 前缀。这时 Dubbo 使用[默认值](../../configuration-reference/) |
| 应用无法启动，并报告 `ConfigError` | 键名拼写错误，或放错了位置。错误消息会指出是哪个键 |

规则不会出现在 `app.config` 中，因为它们在应用运行时针对单个服务生效。

## 完整示例 {#samples}

[05_configuration](https://github.com/apache/dubbo-python/tree/main/samples/basics/05_configuration)、[12_config_center](https://github.com/apache/dubbo-python/tree/main/samples/basics/12_config_center)
