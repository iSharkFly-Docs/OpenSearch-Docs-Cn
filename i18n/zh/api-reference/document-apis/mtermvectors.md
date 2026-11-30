---
layout: default
title: 多文档词项向量
parent: 文档 API
nav_order: 80
---

# 多文档词项向量 API
**1.0 版本引入**
{: .label .label-purple }

`_mtermvectors` API 在一次请求中检索多个文档的词项向量信息。词项向量提供有关文档中词项（单词）的详细信息，包括词项频率、位置、偏移量和有效负载。这对于相关性评分、高亮显示或相似性计算等应用程序很有用。有关更多信息，请参阅[词项向量参数]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/text/#term-vector-parameter)。

<!-- spec_insert_start
api: mtermvectors
component: endpoints
-->
## 端点
```json
GET  /_mtermvectors
POST /_mtermvectors
GET  /{index}/_mtermvectors
POST /{index}/_mtermvectors
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: mtermvectors
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `index` | String | 包含文档的索引名称。 |

<!-- spec_insert_end -->

<!-- spec_insert_start
api: mtermvectors
component: query_parameters
columns: Parameter, Data type, Description
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `field_statistics` | Boolean | 如果为 `true`，响应包括文档计数、文档频率总和以及总词项频率总和。_(默认值：`true`)_ |
| `fields` | List or String | 以逗号分隔的列表或通配符表达式，指定要包含在统计信息中的字段。用作默认列表，除非在 `completion_fields` 或 `fielddata_fields` 参数中提供特定字段列表。 |
| `ids` | List | 以逗号分隔的文档 ID 列表。您必须在请求正文中提供 `docs` 字段，或在查询参数或请求正文中指定 `ids`。 |
| `offsets` | Boolean | 如果为 `true`，响应包括词项偏移量。_(默认值：`true`)_ |
| `payloads` | Boolean | 如果为 `true`，响应包括词项有效负载。_(默认值：`true`)_ |
| `positions` | Boolean | 如果为 `true`，响应包括词项位置。_(默认值：`true`)_ |
| `preference` | String | 指定应在哪个节点或分片上执行操作。有关可用选项的列表，请参阅 [preference 查询参数]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/#the-preference-query-parameter)。默认情况下，请求被随机路由到可用的分片副本（主分片或副本），不保证重复查询之间的一致性。 |
| `realtime` | Boolean | 如果为 `true`，请求是实时的而不是近实时的。_(默认值：`true`)_ |
| `routing` | List or String | 用于将操作路由到特定分片的自定义值。 |
| `term_statistics` | Boolean | 如果为 `true`，响应包括词项频率和文档频率。_(默认值：`false`)_ |
| `version` | Integer | 如果为 `true`，作为命中的一部分返回文档版本。 |
| `version_type` | String | 特定的版本类型。<br> 有效值为：<br> - `external`：版本号必须大于当前版本。<br> - `external_gte`：版本号必须大于或等于当前版本。<br> - `internal`：版本号由 OpenSearch 内部管理。 |

<!-- spec_insert_end -->

## 请求正文字段

下表列出了可以在请求正文中指定的字段。

| 字段 | 数据类型 | 说明 |
| `docs` | Array | 文档规范数组。 |
| `ids` | Array of strings | 要检索的文档 ID 列表。仅当所有文档共享请求路径或查询中指定的相同索引时才使用。 |
| `fields` | Array of strings | 要为其返回词项向量的字段名称列表。 |
| `offsets` | Boolean | 如果为 `true`，响应包括每个词项的字符偏移量。*(默认值：`true`)* |
| `payloads` | Boolean | 如果为 `true`，响应包括每个词项的有效负载。*(默认值：`true`)* |
| `positions` | Boolean | 如果为 `true`，响应包括词元位置。*(默认值：`true`)* |
| `field_statistics` | Boolean | 如果为 `true`，响应包括统计信息，如文档计数、文档频率总和以及总词项频率总和。*(默认值：`true`)* |
| `term_statistics` | Boolean | 如果为 `true`，响应包括词项频率和文档频率。*(默认值：`false`)* |
| `routing` | String | 用于标识分片的自定义路由值。如果在索引期间使用了自定义路由，则为必需。 |
| `version` | Integer | 要检索的文档的特定版本。 |
| `version_type` | String | 要使用的版本控制类型。有效值：`internal`、`external`、`external_gte`。 |
| `filter` | Object | 过滤响应中返回的词元（例如，按频率或位置）。有关支持的字段，请参阅[过滤词项]({{site.url}}{{site.baseurl}}/api-reference/document-apis/mtermvectors/#filtering-terms)。 |
| `per_field_analyzer` | Object | 指定要为每个字段使用的自定义分析器。格式：`{ "field_name": "analyzer_name" }`。 |

## 过滤词项

请求正文中的 `filter` 对象允许您过滤要包含在词项向量响应中的词元。`filter` 对象支持以下字段。

| 字段 | 数据类型 | 说明 |
| `max_num_terms` | Integer | 要返回的最大词项数。 |
| `min_term_freq` | Integer | 要包含词项所需的文档中的最小词项频率。 |
| `max_term_freq` | Integer | 要包含词项所需的文档中的最大词项频率。 |
| `min_doc_freq` | Integer | 要包含词项所需的索引中的最小文档频率。 |
| `max_doc_freq` | Integer | 要包含词项所需的索引中的最大文档频率。 |
| `min_word_length` | Integer | 要包含的词项的最小长度。 |
| `max_word_length` | Integer | 要包含的词项的最大长度。 |

## 示例请求


创建启用词项向量的索引：

```json
PUT /my-index
{
  "mappings": {
    "properties": {
      "text": {
        "type": "text",
        "term_vector": "with_positions_offsets_payloads"
      }
    }
  }
}
```
{% include copy-curl.html %}

索引第一个文档：

<!-- spec_insert_start
component: example_code
rest: POST /my-index/_doc/1
body: |
{
  "text": "OpenSearch is a search engine."
}
-->
{% capture step1_rest %}
POST /my-index/_doc/1
{
  "text": "OpenSearch is a search engine."
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "my-index",
  id = "1",
  body =   {
    "text": "OpenSearch is a search engine."
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

索引第二个文档：

<!-- spec_insert_start
component: example_code
rest: POST /my-index/_doc/2
body: |
{
  "text": "OpenSearch provides powerful features."
}
-->
{% capture step1_rest %}
POST /my-index/_doc/2
{
  "text": "OpenSearch provides powerful features."
}
{% endcapture %}

{% capture step1_python %}


response = client.index(
  index = "my-index",
  id = "2",
  body =   {
    "text": "OpenSearch provides powerful features."
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求

获取多个文档的词项向量：

<!-- spec_insert_start
component: example_code
rest: POST /_mtermvectors
body: |
{
  "docs": [
    {
      "_index": "my-index",
      "_id": "1",
      "fields": ["text"]
    },
    {
      "_index": "my-index",
      "_id": "2",
      "fields": ["text"]
    }
  ]
}
-->
{% capture step1_rest %}
POST /_mtermvectors
{
  "docs": [
    {
      "_index": "my-index",
      "_id": "1",
      "fields": [
        "text"
      ]
    },
    {
      "_index": "my-index",
      "_id": "2",
      "fields": [
        "text"
      ]
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.mtermvectors(
  body =   {
    "docs": [
      {
        "_index": "my-index",
        "_id": "1",
        "fields": [
          "text"
        ]
      },
      {
        "_index": "my-index",
        "_id": "2",
        "fields": [
          "text"
        ]
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

或者，您可以将 `ids` 和 `fields` 都指定为查询参数：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/_mtermvectors?ids=1,2&fields=text
-->
{% capture step1_rest %}
GET /my-index/_mtermvectors?ids=1,2&fields=text
{% endcapture %}

{% capture step1_python %}


response = client.mtermvectors(
  index = "my-index",
  params = { "ids": "1,2", "fields": "text" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

您还可以在 `ids` 数组中提供文档 ID，而不是指定 `docs`：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/_mtermvectors?fields=text
body: |
{
  "ids": [
     "1", "2"
  ]
}
-->
{% capture step1_rest %}
GET /my-index/_mtermvectors?fields=text
{
  "ids": [
    "1",
    "2"
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.mtermvectors(
  index = "my-index",
  params = { "fields": "text" },
  body =   {
    "ids": [
      "1",
      "2"
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

响应包含两个文档的词项向量信息：

```json
{
  "docs": [
    {
      "_index": "my-index",
      "_id": "1",
      "_version": 1,
      "found": true,
      "took": 10,
      "term_vectors": {
        "text": {
          "field_statistics": {
            "sum_doc_freq": 9,
            "doc_count": 2,
            "sum_ttf": 9
          },
          "terms": {
            "a": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 2,
                  "start_offset": 14,
                  "end_offset": 15
                }
              ]
            },
            "engine": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 4,
                  "start_offset": 23,
                  "end_offset": 29
                }
              ]
            },
            "is": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 1,
                  "start_offset": 11,
                  "end_offset": 13
                }
              ]
            },
            "opensearch": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 0,
                  "start_offset": 0,
                  "end_offset": 10
                }
              ]
            },
            "search": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 3,
                  "start_offset": 16,
                  "end_offset": 22
                }
              ]
            }
          }
        }
      }
    },
    {
      "_index": "my-index",
      "_id": "2",
      "_version": 1,
      "found": true,
      "took": 0,
      "term_vectors": {
        "text": {
          "field_statistics": {
            "sum_doc_freq": 9,
            "doc_count": 2,
            "sum_ttf": 9
          },
          "terms": {
            "features": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 3,
                  "start_offset": 29,
                  "end_offset": 37
                }
              ]
            },
            "opensearch": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 0,
                  "start_offset": 0,
                  "end_offset": 10
                }
              ]
            },
            "powerful": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 2,
                  "start_offset": 20,
                  "end_offset": 28
                }
              ]
            },
            "provides": {
              "term_freq": 1,
              "tokens": [
                {
                  "position": 1,
                  "start_offset": 11,
                  "end_offset": 19
                }
              ]
            }
          }
        }
      }
    }
  ]
}
```

## 响应正文字段

下表列出了所有响应正文字段。

| 字段 | 数据类型 | 说明 |
| -------- | --------- | ----------- |
| `docs` | Array | 包含词项向量的请求文档列表。 |

`docs` 数组的每个元素包含以下字段。

| 字段 | 数据类型 | 说明 |
| -------- | --------- | ----------- |
| `term_vectors` | Object | 包含每个字段的词项向量数据。 |
| `term_vectors.<field>.field_statistics` | Object | 包含有关字段的统计信息。 |
| `term_vectors.<field>.field_statistics.doc_count` | Integer | 包含指定字段中至少一个词项的文档数。 |
| `term_vectors.<field>.field_statistics.sum_doc_freq` | Integer | 字段中所有词项的文档频率总和。 |
| `term_vectors.<field>.field_statistics.sum_ttf` | Integer | 字段中所有词项的总词项频率总和。 |
| `term_vectors.<field>.terms` | Object | 字段中词项的映射，其中每个词项包括其频率（`term_freq`）和相关词元信息。 |
| `term_vectors.<field>.terms.<term>.tokens` | Array | 每个词项的词元对象数组，包括词元在文本中的 `position` 及其字符偏移量（`start_offset` 和 `end_offset`）。 |

## 所需权限

如果使用安全插件，请确保您具有适当的权限：`indices:data/read/mtv` 和 `indices:data/read/mtv*`。
