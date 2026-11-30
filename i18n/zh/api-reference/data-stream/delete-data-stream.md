---
layout: default
title: 删除数据流
parent: 数据流 API
nav_order: 50
---

# 删除数据流 API
**1.0 版本引入**
{: .label .label-purple }

删除数据流 API 删除数据流及其后备索引。

<!-- spec_insert_start
api: indices.delete_data_stream
component: endpoints
-->
## 端点
```json
DELETE /_data_stream/{name}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: indices.delete_data_stream
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `name` | **必需** | List or String | 要删除的数据流的逗号分隔列表。支持通配符（`*`）表达式。 |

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

以下示例请求删除 `logs-app` 数据流及其后备索引：

<!-- spec_insert_start
component: example_code
rest: DELETE /_data_stream/logs-app
-->
{% capture step1_rest %}
DELETE /_data_stream/logs-app
{% endcapture %}

{% capture step1_python %}


response = client.indices.delete_data_stream(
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
  "acknowledged": true
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/data_stream/delete`。

## 相关文档

- [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)
- [创建或更新数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/create-data-stream/)
