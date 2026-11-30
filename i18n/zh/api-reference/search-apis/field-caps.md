---
layout: default
title: Field capabilities
parent: Search APIs
nav_order: 45
---

# Field capabilities API
**引入版本 1.0**
{: .label .label-purple }

`_field_caps` API 提供有关一个或多个索引中字段功能的信息。它通常由客户端用于确定字段的映射方式以及它们是否可用于跨多个索引的搜索、排序和聚合。

当索引具有不同的映射且查询需要评估这些索引之间的字段兼容性时，此 API 特别有用。

## 端点

```json
GET  /_field_caps
POST /_field_caps
GET  /{index}/_field_caps
POST /{index}/_field_caps
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | 列表或字符串 | 用于限制请求的数据流、索引和别名的逗号分隔列表。支持通配符 (*)。要针对所有数据流和索引，请省略此参数或使用 * 或 `_all`。_可选_。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `allow_no_indices` | Boolean | 如果为 `false`，当任何通配符表达式、索引别名或 `_all` 值仅针对缺失或关闭的索引时，请求会返回错误。即使请求针对其他开放索引，此行为也适用。例如，如果索引以 foo 开头但没有索引以 bar 开头，则针对 `foo*,bar*` 的请求会返回错误。默认值为 `true`。 |
| `expand_wildcards` | 列表或字符串 | 通配符模式可以匹配的索引类型。如果请求可以针对数据流，此参数确定通配符表达式是否匹配隐藏数据流。支持逗号分隔的值，例如 `open,hidden`。<br> 有效值为：<br> - `all`：匹配任何索引，包括隐藏索引。<br> - `closed`：匹配关闭的非隐藏索引。<br> - `hidden`：匹配隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> - `open`：匹配开放的非隐藏索引。<br> 默认值为 `open`。 |
| `fields` | 列表或字符串 | 要检索功能的字段的逗号分隔列表。支持通配符 (`*`) 表达式。 |
| `ignore_unavailable` | Boolean | 如果为 `true`，则响应中不包含缺失或关闭的索引。默认值为 `false`。 |
| `include_unmapped` | Boolean | 如果为 `true`，则响应中包含未映射的字段。默认值为 `false`。 |

## 请求正文字段

下表列出了可用的请求正文字段。

| 字段          | 数据类型 | 描述                                                             |
| :------------- | :-------- | :---------------------------------------------------------------------- |
| `index_filter` | Object | 用于过滤请求中包含的索引的查询 DSL 对象。请参阅[示例：使用索引过滤器](#example-using-an-index-filter)。_可选_。|

## 示例请求

为同一字段创建具有不同映射的两个索引：

```json
PUT /store-west
{
  "mappings": {
    "properties": {
      "product": { "type": "text" },
      "price": { "type": "float" }
    }
  }
}
```
{% include copy-curl.html %}

```json
PUT /store-east
{
  "mappings": {
    "properties": {
      "product": { "type": "keyword" },
      "price": { "type": "float" }
    }
  }
}
```
{% include copy-curl.html %}

查询两个索引的字段功能：

<!-- spec_insert_start
component: example_code
rest: GET /store-west,store-east/_field_caps?fields=product,price
-->
{% capture step1_rest %}
GET /store-west,store-east/_field_caps?fields=product,price
{% endcapture %}

{% capture step1_python %}


response = client.field_caps(
  index = "store-west,store-east",
  params = { "fields": "product,price" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例响应

响应提供可用字段的功能：

```json
{
  "indices": [
    "store-east",
    "store-west"
  ],
  "fields": {
    "product": {
      "text": {
        "type": "text",
        "searchable": true,
        "aggregatable": false,
        "indices": [
          "store-west"
        ]
      },
      "keyword": {
        "type": "keyword",
        "searchable": true,
        "aggregatable": true,
        "indices": [
          "store-east"
        ]
      }
    },
    "price": {
      "float": {
        "type": "float",
        "searchable": true,
        "aggregatable": true
      }
    }
  }
}
```

## 示例：使用索引过滤器

您可以使用 `index_filter` 限制考虑的索引。`index_filter` 根据字段级元数据（而不是实际文档内容）过滤索引。以下请求将索引选择限制为那些包含包含 `product` 字段的映射的索引，即使没有索引文档：

<!-- spec_insert_start
component: example_code
rest: POST /_field_caps?fields=product,price
body: |
{
  "index_filter": {
    "term": {
      "product": "notebook"
    }
  }
}
-->
{% capture step1_rest %}
POST /_field_caps?fields=product,price
{
  "index_filter": {
    "term": {
      "product": "notebook"
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.field_caps(
  params = { "fields": "product,price" },
  body =   {
    "index_filter": {
      "term": {
        "product": "notebook"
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

响应仅包括来自包含值为 `notebook` 的 `product` 字段的索引的字段：

```json
{
  "indices": [
    "store-east",
    "store-west"
  ],
  "fields": {
    "product": {
      "text": {
        "type": "text",
        "searchable": true,
        "aggregatable": false,
        "indices": [
          "store-west"
        ]
      },
      "keyword": {
        "type": "keyword",
        "searchable": true,
        "aggregatable": true,
        "indices": [
          "store-east"
        ]
      }
    },
    "price": {
      "float": {
        "type": "float",
        "searchable": true,
        "aggregatable": true
      }
    }
  }
}
```

### 响应正文字段

下表列出了所有响应正文字段。

| 字段                                            | 数据类型    | 描述                                                                                                              |
| :----------------------------------------------- | :----------- | :----------------------------------------------------------------------------------------------------------------------- |
| `indices` | 列表 | 响应中包含的索引列表。                                                                            |
| `fields` | Object | 类型到字段功能的映射，其中每个键是字段名称，其值是一个对象。                  |
| `fields.<field>.<type>.type` | String | 字段的数据类型（例如，`float`、`text`、`keyword`）。                                                           |
| `fields.<field>.<type>.searchable` | Boolean | 字段是否可搜索。在使用可插拔数据格式的索引中，数值、`date`、`date_nanos`、`ip` 和 `boolean` 字段不被索引，但 OpenSearch 仍然可以使用 doc values 对它们运行 `range`、`term` 和 `terms` 查询。从 OpenSearch 3.10 开始，当启用 `doc_values` 时，这些字段的 `searchable` 为 `true`。有关更多信息，请参阅[可插拔数据格式索引]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/index-parameter/#pluggable-data-format-indexes)。 |
| `fields.<field>.<type>.aggregatable` | Boolean | 字段是否可用于聚合，如 `sum` 或 `terms`。                                                  |
| `fields.<field>.<type>.indices` | 列表 | 此字段以相应类型出现的索引列表。                                                  |
| `fields.<field>.<type>.non_searchable_indices` | 列表或 null | 字段*不*可搜索的索引列表。`null` 表示该字段在任何索引中都不可搜索。                                   |
| `fields.<field>.<type>.non_aggregatable_indices` | 列表或 null | 字段*不*可聚合的索引列表。`null` 表示该字段在任何索引中都不可聚合。                               |
| `fields.<field>.<type>.meta` | Object | 来自所有映射的合并元数据值。键是自定义元数据键，值是跨索引的值数组。 |

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`indices:data/read/field_caps` 和 `indices:data/read/field_caps*`。
