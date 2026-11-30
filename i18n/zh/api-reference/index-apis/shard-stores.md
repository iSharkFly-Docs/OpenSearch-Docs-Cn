---
layout: default
title: 索引分片存储
parent: 索引操作
grand_parent: 索引 API
nav_order: 95
redirect_from:
  - /api-reference/cluster-api/shard-stores/
---

# 索引分片存储 API
**引入版本 1.0**
{: .label .label-purple }

`_shard_stores` API 提供有关一个或多个索引的分片副本的信息。此 API 通过指示分片未分配的原因并提供其当前状态来帮助诊断未分配分片的问题。

## 端点
```json
GET /_shard_stores
GET /{index}/_shard_stores
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | List 或 String | 用于限制请求的数据流、索引和别名列表。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| `allow_no_indices` | Boolean | 如果为 `false`，则当任何通配符表达式、索引别名或 `_all` 值仅针对缺失或关闭的索引时，请求返回错误。即使请求针对其他打开的索引，此行为也适用。 | `false` |
| `expand_wildcards` | List 或 String | 通配符模式可以匹配的索引类型。如果请求可以针对数据流，则此参数确定通配符表达式是否匹配隐藏的数据流。<br> 有效值为：<br> - `all`：匹配任何索引，包括隐藏的索引。<br> - `closed`：匹配关闭的非隐藏索引。<br> - `hidden`：匹配隐藏索引。必须与 open、closed 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> - `open`：匹配打开的非隐藏索引。 | `open`  |
| `ignore_unavailable` | Boolean | 如果为 `true`，则响应中不包括缺失或关闭的索引。 | `false` |
| `status` | List 或 String | 用于限制请求的分片健康状态列表。<br> 有效值为：<br> - `all`：返回所有分片，无论健康状态如何。<br> - `green`：主分片和所有副本分片均已分配。<br> - `red`：主分片未分配。<br> - `yellow`：一个或多个副本分片未分配。 | `yellow,red` |

## 示例请求

在单节点集群上创建具有多个主分片的索引：

```json
PUT /logs-shardstore
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "message": { "type": "text" }
    }
  }
}
```
{% include copy-curl.html %}

索引一个文档：

<!-- spec_insert_start
component: example_code
rest: POST /logs-shardstore/_doc
body: |
{
  "timestamp": "2025-06-20T12:00:00Z",
  "message": "Log message 1"
}
-->
{% capture step1_rest %}
POST /logs-shardstore/_doc
{
  "timestamp": "2025-06-20T12:00:00Z",
  "message": "Log message 1"
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "logs-shardstore",
  body =   {
    "timestamp": "2025-06-20T12:00:00Z",
    "message": "Log message 1"
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

获取 `logs-shardstore` 索引的分片存储状态：

<!-- spec_insert_start
component: example_code
rest: GET /logs-shardstore/_shard_stores?status=all
-->
{% capture step1_rest %}
GET /logs-shardstore/_shard_stores?status=all
{% endcapture %}

{% capture step1_python %}


response = client.indices.shard_stores(
  index = "logs-shardstore",
  params = { "status": "all" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

响应列出了分配给每个分片的存储。如果分片没有分配的存储，则标记为 `unassigned`：

```json
{
  "indices": {
    "logs-shardstore": {
      "shards": {
        "0": {
          "stores": [
            {
              "UFyVYVMCSDOObiRwPxSW5w": {
                "name": "opensearch-node1",
                "ephemeral_id": "vkSB_-M7QVyFXvgda6oRZg",
                "transport_address": "172.19.0.2:9300",
                "attributes": {
                  "shard_indexing_pressure_enabled": "true"
                }
              },
              "allocation_id": "PEM5YjEWSz-jJEj-Not6Aw",
              "allocation": "primary"
            }
          ]
        },
        "1": {
          "stores": []
        }
      }
    }
  }
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述|
| `indices` | Object | 包含每个索引的分片存储信息。 |
| `indices.<index>.shards` | Object | 包含索引中每个分片的存储数据。 |
| `shards.<shard_id>.stores` | Array |  分片的存储条目列表。|
| `stores[n].<node_id>` | Object | 节点元数据，包括名称、传输地址和属性。 |
| `stores[n].allocation` | String | 此节点上的分片角色（`primary` 或 `replica`）。 |
| `stores[n].allocation_id` | String | 此分片副本的唯一分配 ID。|
| `stores[n].store_exception` | Object（可选） | 读取分片存储时遇到的存储异常。 |
| `stores[n].store_exception.type` | String | 异常类型。|
| `stores[n].store_exception.reason` | String | 异常的原因消息。|

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:monitor/shard_stores`。
