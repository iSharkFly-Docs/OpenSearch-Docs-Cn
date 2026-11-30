---
layout: default
title: 获取数据流统计信息
parent: 数据流 API
nav_order: 30
redirect_from:
  - /api-reference/index-apis/data-stream-stats/
---

# 数据流统计信息 API
**1.0 版本引入**
{: .label .label-purple }

数据流统计信息 API 提供有关一个或多个数据流的统计信息，包括后备索引的数量、存储大小和最大时间戳。使用此 API 监控数据流的存储和索引活动。

<!-- spec_insert_start
api: indices.data_streams_stats
component: endpoints
-->
## 端点
```json
GET /_data_stream/_stats
GET /_data_stream/{name}/_stats
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: indices.data_streams_stats
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | List or String | 用于限制请求的数据流的逗号分隔列表。支持通配符表达式（`*`）。要定位集群中的所有数据流，请省略此参数或使用 `*`。 |

<!-- spec_insert_end -->

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `error_trace` | Boolean | 是否包含返回错误的堆栈跟踪。 | `false` |
| `filter_path` | List or String | 用于减少响应。此参数采用以逗号分隔的过滤器列表。它支持使用通配符匹配任何字段或字段名称的一部分。您还可以使用 `-` 排除字段。 | N/A |
| `human` | Boolean | 是否返回统计信息的人类可读值。 | `false` |
| `pretty` | Boolean | 是否对返回的 JSON 响应进行美化格式化。 | `false` |
| `source` | String | URL 编码的请求定义。对于不接受非 POST 请求的请求体的库很有用。 | N/A |

## 示例请求

创建一个具有匹配模式和启用数据流的索引模板：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/template-logs-app
body: |
{
  "index_patterns": ["logs-app*"],
  "data_stream": {}
}
-->
{% capture step1_rest %}
PUT /_index_template/template-logs-app
{
  "index_patterns": [
    "logs-app*"
  ],
  "data_stream": {}
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_index_template(
  name = "template-logs-app",
  body =   {
    "index_patterns": [
      "logs-app*"
    ],
    "data_stream": {}
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

创建数据流：

<!-- spec_insert_start
component: example_code
rest: PUT /_data_stream/logs-app
body: {}
-->
{% capture step1_rest %}
PUT /_data_stream/logs-app
{}
{% endcapture %}

{% capture step1_python %}


response = client.indices.create_data_stream(
  name = "logs-app",
  body =   {}
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

索引一个文档以生成后备索引：

<!-- spec_insert_start
component: example_code
rest: POST /logs-app/_doc
body: |
{
  "@timestamp": "2025-06-23T10:00:00Z",
  "message": "app started"
}
-->
{% capture step1_rest %}
POST /logs-app/_doc
{
  "@timestamp": "2025-06-23T10:00:00Z",
  "message": "app started"
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "logs-app",
  body =   {
    "@timestamp": "2025-06-23T10:00:00Z",
    "message": "app started"
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

检索数据流的统计信息：

<!-- spec_insert_start
component: example_code
rest: GET /_data_stream/logs-app/_stats?human=true
-->
{% capture step1_rest %}
GET /_data_stream/logs-app/_stats?human=true
{% endcapture %}

{% capture step1_python %}


response = client.indices.data_streams_stats(
  name = "logs-app",
  params = { "human": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "data_stream_count": 1,
  "backing_indices": 1,
  "total_store_size": "16.8kb",
  "total_store_size_bytes": 17304,
  "data_streams": [
    {
      "data_stream": "logs-app",
      "backing_indices": 1,
      "store_size": "16.8kb",
      "store_size_bytes": 17304,
      "maximum_timestamp": 1750673100000
    }
  ]
}
```

## 响应体字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_shards.total` | Integer | 请求涉及的分片总数。 |
| `_shards.successful` | Integer | 成功获取的分片数量。 |
| `_shards.failed` | Integer | 获取失败的分片数量。 |
| `data_stream_count` | Integer | 响应中返回的数据流总数。 |
| `backing_indices` | Integer | 所有数据流的后备索引总数。 |
| `total_store_size` | String | 所有数据流存储的人类可读总大小。仅当 `human=true` 时存在。 |
| `total_store_size_bytes` | Integer | 所有数据流使用的总存储，以字节为单位。 |
| `data_streams` | Array | 对象列表，每个数据流一个对象。有关对象字段，请参阅[数据流对象](#数据流对象)。 |

### 数据流对象

每个数据流对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `data_stream` | String | 数据流的名称。 |
| `backing_indices` | Integer | 数据流的后备索引数量。 |
| `store_size` | String | 数据流使用的人类可读存储。仅当 `human=true` 时存在。 |
| `store_size_bytes` | Integer | 数据流使用的总存储，以字节为单位。 |
| `maximum_timestamp` | Long | 数据流中所有文档的最大时间戳。 |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:monitor/data_stream/stats`。

## 相关文档

- [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)
- [获取数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/data-stream-info/)
