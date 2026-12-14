---
aliases:
  - /zh/overview/reference/admin/search/
  - /zh-cn/overview/reference/admin/search/
title: "查询服务、实例和接口绑定"
linkTitle: "服务查询与绑定"
description: "定位应用、发现来源和服务版本，处理接口没有提供者或存在多个候选的情况。"
type: docs
weight: 3
no_list: true
---

以[安装包中的示例](../../../reference/setup/install/)为例，`order` 通过接口调用 `inventory`。排查时先确认当前集群、命名空间和发现来源，再看调用方如何选中提供者。

## 查找托管服务

1. 登录 Admin，进入 **流量管控 → xDS 服务治理**。默认集群标识为 `local`，应用命名空间为 `dubbo-apps`。
2. 选择 `inventory`，核对协议、端口、接口和发现来源。在版本列表中检查 `v1`、`v2` 的注册数和就绪数。已注册的实例可能尚未就绪。
3. 在 **客户端接收与调用** 中检查 `order`。如果没有该调用方，先看接口绑定、消费实例是否在线，以及 SDK 是否完成上报。

在提供者实例列表中查看应用元数据 revision，悬停可查看完整值。展开消费者查看版本确认次数、元数据中心读取次数和直连读取次数。同一版本的多个实例可以共享一次完整读取。应用元数据 revision 与灰度规则版本相互独立。

运行 `./dubbo-admin diagnose` 查看 `metadataRevisions`、`confirmed`、`centerReads` 和 `directReads`。启用了元数据中心但只有直连读取时，检查 Secret、元数据读写权限和网络连通性。SDK 监听映射变更与删除，每 15 秒核对一次。若多个提供者都符合条件，候选映射需要在消费者的各个副本上保持一致。

## 处理接口绑定

一个引用由接口全名、分组、接口版本和协议确定。进入 **接口绑定**，找到消费应用及其服务账号对应的引用，选择 **查看绑定**。

| 当前情况 | 处理方式 |
| --- | --- |
| 唯一候选 | 保持“唯一目标自动绑定”，确认状态为“已解析” |
| 暂无提供方 | 检查提供者是否已就绪，核对双方接口、分组、接口版本和协议 |
| 多个候选 | 核对目标应用和端口，选择“固定目标”，保存绑定 |
| 指定目标不可用 | 恢复原目标，或明确选择新目标。系统不会自行改选 |
| 需要停止该引用的发现 | 选择“停用”并保存。恢复时重新选择绑定模式 |

固定目标解决的是调用哪个服务。若只想改变同一服务两个版本的流量比例，保持绑定不变，使用[流量治理](../governance/)。

## 对照 Kubernetes 资源

```sh
kubectl -n dubbo-apps get deployments,pods -L app,version
kubectl -n dubbo-apps get dubboworkloads,dubbobindings
kubectl -n dubbo-apps get services,endpointslices
kubectl -n dubbo-apps get serviceentries.networking.istio.io
```

Kubernetes 来源重点看 Service 和就绪端点。Nacos 来源还要检查命名空间、分组和实例健康。使用托管 ZooKeeper 或 `dual-zookeeper` 时，对照 `inventory` 的 ZooKeeper 标记与下列资源。

```sh
kubectl -n dubbo-apps get pods -l app=inventory -o custom-columns=NAME:.metadata.name,UID:.metadata.uid,IP:.status.podIP
kubectl -n dubbo-apps get serviceentry.networking.istio.io dubbo-inventory -o yaml
```

在 ZooKeeper 中查看 `/dubbo-xds/local/dubbo-apps/inventory`，核对子节点名与 Pod UID。ServiceEntry 的 `spec.endpoints` 反映当前选定来源中的可用地址。双注册时，Kubernetes 和 ZooKeeper 清单可以不同。请在 Admin 修改绑定与治理规则，Controller 会重新生成受管资源。

## 查询传统 Nacos 服务

启用 `nacos.traditional` 后，在控制台选择传统目录，默认名称为 `local / Nacos (traditional)`。按应用或接口查询实例，核对注册分组和地址。只出现在这里的传统消费者继续使用原有规则，在 xDS 客户端列表中看不到它是正常现象。

## 查询传统 ZooKeeper 服务

启用 [ZooKeeper 传统目录](../profiles/) 后，选择 `local / ZooKeeper (traditional)`，核对应用、接口与实例。若列表为空，请确认应用和 Admin 指向同一个 ZooKeeper，检查 `/services`、`/dubbo/metadata` 和 `/dubbo/mapping` 的读取权限。保存规则失败时检查 `/dubbo/config` 的权限。Nacos 与 ZooKeeper 的目录和规则相互独立。
