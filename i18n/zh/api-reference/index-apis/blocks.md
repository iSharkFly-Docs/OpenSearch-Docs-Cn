---
layout: default
title: 块
parent: 索引块和分配
grand_parent: 索引 API
nav_order: 10
---

# 块 API
**引入版本 1.0**
{: .label .label-purple }

使用块 API 限制指定索引上的某些操作。不同类型的块允许您限制索引的写入、读取或元数据操作。
例如，通过 API 添加 `write` 块可确保所有索引分片在返回成功响应之前正确记录该块。对索引的任何正在进行的写入操作必须在 `write` 块生效之前完成。

## 端点

```json
PUT /{index}/_block/{block}
```

## 路径参数

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | String | 逗号分隔的索引名称列表。支持通配符表达式（`*`）。要针对集群中的所有索引，请使用 `_all` 或 `*`。不支持数据流名称，并且您不能将块添加到数据流的写入索引。必需。 |
| `block` | String | 要应用于索引的块类型。必需。有效值为：<br> - `metadata`：阻止检索和更改索引元数据。例如，您无法关闭索引或获取其设置。<br> - `read`：阻止读取操作。<br> - `read_only`：阻止写入操作和元数据更改。<br> - `write`：阻止写入操作但允许元数据更改。<br> - `search_only`：阻止索引和写入操作，但允许通过搜索副本进行只读访问。<br> OpenSearch 通过 Scale API 自动管理此块，作为读写分离机制的一部分。因此，请勿手动设置此参数。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `ignore_unavailable` | Boolean | 当为 `false` 时，如果请求针对缺失或关闭的索引，则返回错误。默认为 `false`。 |
| `allow_no_indices` | Boolean | 当为 `false` 时，如果通配符表达式、索引别名或 `_all` 不匹配任何索引，则请求返回错误。默认为 `true`。 |
| `expand_wildcards` | String | 通配符表达式可以匹配的索引类型。支持逗号分隔的值，例如 `open,hidden`。有效值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认为 `open`。 |
| `cluster_manager_timeout` | Time | 等待与集群管理器节点连接的时间量。默认为 `30s`。 |
| `timeout` | Time | 等待请求返回的时间量。默认为 `30s`。 |

## 示例请求

以下示例请求禁用对测试索引的任何 `write` 操作：

<!-- spec_insert_start
component: example_code
rest: PUT /test-index/_block/write
-->
{% capture step1_rest %}
PUT /test-index/_block/write
{% endcapture %}

{% capture step1_python %}


response = client.indices.add_block(
  block = "write",
  index = "test-index"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "acknowledged" : true,
  "shards_acknowledged" : true,
  "indices" : [ {
    "name" : "test-index",
    "blocked" : true
  } ]
}
```

## 移除块

块 API 仅添加块。要移除块，请使用更新索引设置 API 将相应的索引设置设为 `false`。设置名称遵循块名称：`index.blocks.read`、`index.blocks.read_only`、`index.blocks.metadata` 或 `index.blocks.write`。有关更多信息，请参阅[更新索引设置 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/)。

以下示例请求从测试索引中移除 `write` 块：

```json
PUT /test-index/_settings
{
  "index.blocks.write": false
}
```
{% include copy-curl.html %}

如果索引具有 `read_only`、`read_only_allow_delete` 或 `metadata` 块，则移除该块的请求必须仅包含该块设置。在更新任何其他设置之前，在单独的请求中移除该块。

OpenSearch 会将 `index.blocks.read_only_allow_delete` 块添加到在磁盘使用率超过洪水阶段水位线的节点上具有分片的索引。当磁盘使用率降至高水位线以下时，OpenSearch 会移除该块。有关更多信息，请参阅[集群级路由和分配设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/cluster-settings/#cluster-level-routing-and-allocation-settings)。

OpenSearch 通过 Scale API 管理 `search_only` 块，因此请勿使用更新索引设置 API 移除它。要禁用仅搜索模式，请参阅 [Scale API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/scale/)。
