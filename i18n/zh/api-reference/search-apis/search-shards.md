---
layout: default
title: 搜索分片
parent: 搜索 API
nav_order: 85
---

# 搜索分片 API
**引入版本 1.0**
{: .label .label-purple }

`_search_shards` API 提供有关如果执行搜索请求时 OpenSearch 会将其路由到哪些分片的信息。这有助于您了解 OpenSearch 如何计划在分片之间分配查询，而无需实际运行搜索。此 API 不执行搜索，但允许您检查路由决策、分片分布以及将处理请求的节点。

## 端点

```json
GET /_search_shards
GET /{index}/_search_shards
POST /_search_shards
POST /{index}/_search_shards
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| --------- | ------ | ------------------------------------------------------ |
| `<index>` | 字符串 | 目标索引名称的逗号分隔列表。|

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| `allow_no_indices` | 布尔值 | 如果为 `true`，当通配符表达式或索引别名解析为没有具体索引时，请求不会失败。默认为 `true`。|
| `expand_wildcards` | 字符串 | 控制如何扩展通配符表达式。选项包括：`open`（默认）、`closed`、`hidden`、`none` 或 `all`。|
| `ignore_unavailable` | 布尔值 | 如果为 `true`，则忽略缺失或关闭的索引。默认为 `false`。|
| `local` | 布尔值 | 如果为 `true`，则操作仅在本地节点上执行，而不从集群管理节点检索状态。默认为 `false`。|
| `preference` | 字符串 | 在选择要定位的分片或节点时指定首选项。有关更多信息，请参阅 [`preference` 查询参数]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/#the-preference-query-parameter)。|
| `routing` | 字符串 | 用于分片选择的特定路由值的逗号分隔列表。|


## 请求体字段

请求体可以包含完整的搜索查询以模拟请求将如何路由：

```json
{
  "query": {
    "term": {
      "user": "alice"
    }
  }
}
```

## 示例

创建索引：

```json
PUT /logs-demo
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "user": { "type": "keyword" },
      "message": { "type": "text" },
      "@timestamp": { "type": "date" }
    }
  }
}
```
{% include copy-curl.html %}

使用 `routing=user1` 索引第一个文档：

<!-- spec_insert_start
component: example_code
rest: POST /logs-demo/_doc?routing=user1
body: |
{
  "@timestamp": "2025-05-23T10:00:00Z",
  "user": "user1",
  "message": "User login successful"
}
-->
{% capture step1_rest %}
POST /logs-demo/_doc?routing=user1
{
  "@timestamp": "2025-05-23T10:00:00Z",
  "user": "user1",
  "message": "User login successful"
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "logs-demo",
  params = { "routing": "user1" },
  body =   {
    "@timestamp": "2025-05-23T10:00:00Z",
    "user": "user1",
    "message": "User login successful"
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

使用 `routing=user2` 索引第二个文档：

<!-- spec_insert_start
component: example_code
rest: POST /logs-demo/_doc?routing=user2
body: |
{
  "@timestamp": "2025-05-23T10:01:00Z",
  "user": "user2",
  "message": "User login failed"
}
-->
{% capture step1_rest %}
POST /logs-demo/_doc?routing=user2
{
  "@timestamp": "2025-05-23T10:01:00Z",
  "user": "user2",
  "message": "User login failed"
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "logs-demo",
  params = { "routing": "user2" },
  body =   {
    "@timestamp": "2025-05-23T10:01:00Z",
    "user": "user2",
    "message": "User login failed"
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求

使用 `_search_shards` 模拟路由：

<!-- spec_insert_start
component: example_code
rest: POST /logs-demo/_search_shards?routing=user1
body: |
{
  "query": {
    "term": {
      "user": "user1"
    }
  }
}
-->
{% capture step1_rest %}
POST /logs-demo/_search_shards?routing=user1
{
  "query": {
    "term": {
      "user": "user1"
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search_shards(
  index = "logs-demo",
  params = { "routing": "user1" },
  body =   {
    "query": {
      "term": {
        "user": "user1"
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


### 示例响应

响应显示如果执行搜索将搜索的节点和分片：

```json
{
  "nodes": {
    "12ljrWLsQyiWHLzhFZgL9Q": {
      "name": "opensearch-node3",
      "ephemeral_id": "-JPvYKPMSGubd0VmSEzlbw",
      "transport_address": "172.18.0.4:9300",
      "attributes": {
        "shard_indexing_pressure_enabled": "true"
      }
    }
  },
  "indices": {
    "logs-demo": {}
  },
  "shards": [
    [
      {
        "state": "STARTED",
        "primary": true,
        "node": "12ljrWLsQyiWHLzhFZgL9Q",
        "relocating_node": null,
        "shard": 1,
        "index": "logs-demo",
        "allocation_id": {
          "id": "HwEjTdYQQJuULdQn10FRBw"
        }
      }
    ]
  ]
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| `nodes` | 对象 | 包含节点 ID 到节点元数据的映射，例如名称和传输地址。|
| `indices` | 对象 | 包含请求中包含的索引名称的映射。|
| `shards` | 数组的数组 | 表示请求的分片副本（主分片/副本分片）的嵌套数组。|
| `shards.index` | 字符串 | 索引名称。|
| `shards.shard` | 整数 | 分片编号。|
| `shards.node` | 字符串 | 包含此分片的节点的节点 ID。|
| `shards.primary` | 布尔值 | 这是否是主分片。|
| `shards.state` | 字符串 | 当前分片状态。|
| `shards.allocation_id.id` | 字符串 | 此分片分配的唯一 ID。|

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/shards/search_shards`。
