---
layout: default
title: 集群设置
nav_order: 50
parent: 集群 API
redirect_from:
  - /api-reference/cluster-settings/
  - /opensearch/rest-api/cluster-settings/
---

# 集群设置
**1.0 版本引入**
{: .label .label-purple }

集群设置操作允许你检查集群的当前设置、查看默认设置和更改设置。当你使用 API 更新设置时，OpenSearch 会将其应用于集群中的所有节点。

## 路径和 HTTP 方法

```
GET _cluster/settings
PUT _cluster/settings
```

## 路径参数

所有集群设置参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
flat_settings | 布尔值 | 是否以扁平形式返回设置，这可以提高可读性，特别是对于嵌套较深的设置。例如，`"cluster": { "max_shards_per_node": 500 }` 的扁平形式是 `"cluster.max_shards_per_node": "500"`。
include_defaults（仅 GET） | 布尔值 | 是否将默认设置作为响应的一部分包含。此参数对于识别要更新的设置的名称和当前值很有用。
cluster_manager_timeout | 时间单位 | 等待集群管理器节点响应的时间量。默认为 `30 秒`。
timeout（仅 PUT） | 时间单位 | 等待集群响应的时间量。默认为 `30 秒`。


#### 示例请求

```json
GET _cluster/settings?include_defaults=true
```
{% include copy-curl.html %}

#### 示例响应

```json
PUT _cluster/settings
{
   "persistent":{
      "action.auto_create_index": false
   }
}
```

## 请求字段

GET 操作没有请求正文选项。所有集群设置字段参数都是可选的。

并非所有集群设置都可以使用集群设置 API 更新。当尝试通过 API 配置这些设置时，你将收到错误消息 `"setting [cluster.some.setting], not dynamically updateable"`。
{: .note }

有关所有集群设置的列表，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

#### 示例请求

对于 PUT 操作，请求正文必须包含 `transient` 或 `persistent`，以及你要更新的设置：

```json
PUT _cluster/settings
{
   "persistent":{
      "cluster.max_shards_per_node": 500
   }
}
```
{% include copy-curl.html %}

有关临时设置、持久设置和优先级的更多信息，请参阅 [OpenSearch 配置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/)。

#### 示例响应

```json
{
   "acknowledged":true,
   "persistent":{
      "cluster":{
         "max_shards_per_node":"500"
      }
   },
   "transient":{}
}
```
