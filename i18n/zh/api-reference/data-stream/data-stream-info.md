---
layout: default
title: 获取数据流
parent: 数据流 API
nav_order: 20
---

# 获取数据流 API
**1.0 版本引入**
{: .label .label-purple }

获取数据流 API 返回有关一个或多个数据流的信息，包括它们的后备索引、代数和状态。

<!-- spec_insert_start
api: indices.get_data_stream
component: endpoints
-->
## 端点
```json
GET /_data_stream
GET /_data_stream/{name}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: indices.get_data_stream
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | List or String | 用于限制请求的数据流名称的逗号分隔列表。支持通配符（`*`）表达式。如果省略，则返回所有数据流。 |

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

以下示例请求返回集群中所有数据流的信息：

<!-- spec_insert_start
component: example_code
rest: GET /_data_stream
-->
{% capture step1_rest %}
GET /_data_stream
{% endcapture %}

{% capture step1_python %}

response = client.indices.get_data_stream()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

要返回有关特定数据流的信息，请将其名称作为 `name` 路径参数提供：

<!-- spec_insert_start
component: example_code
rest: GET /_data_stream/logs-app
-->
{% capture step1_rest %}
GET /_data_stream/logs-app
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_data_stream(
  name = "logs-app"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "data_streams": [
    {
      "name": "logs-app",
      "timestamp_field": {
        "name": "@timestamp"
      },
      "indices": [
        {
          "index_name": ".ds-logs-app-000001",
          "index_uuid": "23dD0HE5Sg2kSLLAP_YtNA"
        }
      ],
      "generation": 1,
      "status": "YELLOW",
      "template": "template-logs-app"
    }
  ]
}
```

## 响应体字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `data_streams` | Array | 对象列表，每个数据流一个对象。有关对象字段，请参阅[数据流对象](#数据流对象)。 |

### 数据流对象

每个数据流对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | String | 数据流的名称。 |
| `timestamp_field` | Object | 数据流的时间戳字段配置。 |
| `timestamp_field.name` | String | 时间戳字段的名称，通常为 `@timestamp`。 |
| `indices` | Array | 数据流的后备索引列表。数组中的最后一项是当前写入索引。有关对象字段，请参阅[后备索引对象](#后备索引对象)。 |
| `generation` | Integer | 数据流的当前代数。此数字在每次滚动时增加一。 |
| `status` | String | 数据流的健康状态，基于其后备索引的健康状况。有效值为 `GREEN`、`YELLOW` 和 `RED`。 |
| `template` | String | 用于创建数据流的索引模板的名称。 |
| `hidden` | Boolean | 数据流是否隐藏。 |
| `system` | Boolean | 数据流是否由 OpenSearch 内部管理，不能通过正常用户交互进行修改。 |
| `ilm_policy` | String | 关联的索引状态管理（ISM）策略的名称（如果已配置）。 |
| `allow_custom_routing` | Boolean | 数据流是否允许在写入请求上使用自定义路由。 |
| `_meta` | Object | 附加到数据流的自定义元数据。 |

### 后备索引对象

每个后备索引对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index_name` | String | 后备索引的名称。 |
| `index_uuid` | String | 后备索引的 UUID。 |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/data_stream/get`。

## 相关文档

- [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)
- [获取数据流统计信息]({{site.url}}{{site.baseurl}}/api-reference/data-stream/data-stream-stats/)
