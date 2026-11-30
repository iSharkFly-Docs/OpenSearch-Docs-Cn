---
layout: default
title: 词项向量
parent: 文档 API
nav_order: 70
---

# 词项向量 API
**1.0 版本引入**
{: .label .label-purple }

`_termvectors` API 检索单个文档的词项向量信息。词项向量提供有关文档中词项（单词）的详细信息，包括词项频率、位置、偏移量和有效负载。这对于相关性评分、高亮显示或相似性计算等应用程序很有用。有关更多信息，请参阅[词项向量参数]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/text/#term-vector-parameter)。

<!-- spec_insert_start
api: termvectors
component: endpoints
-->
## 端点
```json
GET  /{index}/_termvectors
POST /{index}/_termvectors
GET  /{index}/_termvectors/{id}
POST /{index}/_termvectors/{id}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: termvectors
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 说明 |
| :--- | :--- | :--- | :--- |
| `index` | **必需** | String | 包含文档的索引名称。 |
| `id` | _可选_ | String | 文档的唯一标识符。 |

<!-- spec_insert_end -->

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `field_statistics` | Boolean | 如果为 `true`，响应包括文档计数、文档频率总和以及总词项频率总和。*(默认值：`true`)* |
| `fields` | List or String | 以逗号分隔的列表或通配符表达式，指定要包含在统计信息中的字段。用作默认列表，除非在 `completion_fields` 或 `fielddata_fields` 参数中提供特定字段列表。 |
| `offsets` | Boolean | 如果为 `true`，响应包括词项偏移量。*(默认值：`true`)* |
| `payloads` | Boolean | 如果为 `true`，响应包括词项有效负载。*(默认值：`true`)* |
| `positions` | Boolean | 如果为 `true`，响应包括词项位置。*(默认值：`true`)* |
| `preference` | String | 指定应在哪个节点或分片上执行操作。有关可用选项的列表，请参阅 [preference 查询参数]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/#the-preference-query-parameter)。默认情况下，请求被随机路由到可用的分片副本（主分片或副本），不保证重复查询之间的一致性。 |
| `realtime` | Boolean | 如果为 `true`，请求是实时的而不是近实时的。*(默认值：`true`)* |
| `routing` | List or String | 用于将操作路由到特定分片的自定义值。 |
| `term_statistics` | Boolean | 如果为 `true`，响应包括词项频率和文档频率。*(默认值：`false`)* |
| `version` | Integer | 如果为 `true`，作为命中的一部分返回文档版本。 |
| `version_type` | String | 特定的版本类型。<br> 有效值为：<br> - `external`：版本号必须大于当前版本。<br> - `external_gte`：版本号必须大于或等于当前版本。<br> - `force`：版本号被强制为给定值。<br> - `internal`：版本号由 OpenSearch 内部管理。 |

## 请求正文字段

下表列出了可以在请求正文中指定的字段。

| 字段 | 数据类型 | 说明 |
| `doc` | Object | 要分析的文档。如果提供，API 不会从索引中检索现有文档，而是使用提供的内容。 |
| `fields` | Array of strings | 要为其返回词项向量的字段名称列表。 |
| `offsets` | Boolean | 如果为 `true`，响应包括每个词项的字符偏移量。*(默认值：`true`)* |
| `payloads` | Boolean | 如果为 `true`，响应包括每个词项的有效负载。*(默认值：`true`)* |
| `positions` | Boolean | 如果为 `true`，响应包括词元位置。*(默认值：`true`)* |
| `field_statistics` | Boolean | 如果为 `true`，响应包括统计信息，如文档计数、文档频率总和以及总词项频率总和。*(默认值：`true`)* |
| `term_statistics` | Boolean | 如果为 `true`，响应包括词项频率和文档频率。*(默认值：`false`)* |
| `routing` | String | 用于标识分片的自定义路由值。如果在索引期间使用了自定义路由，则为必需。 |
| `version` | Integer | 要检索的文档的特定版本。 |
| `version_type` | String | 要使用的版本控制类型。有效值：`internal`、`external`、`external_gte`、`force`。 |
| `filter` | Object | 允许过滤响应中返回的词元（例如，按频率或位置）。有关可用选项，请参阅[过滤词项]({{site.url}}{{site.baseurl}}/api-reference/document-apis/termvector/#filtering-terms)。 |
| `per_field_analyzer` | Object | 指定要为每个字段使用的自定义分析器。格式：`{ "field_name": "analyzer_name" }`。 | 
| `preference` | String | 指定分片或节点路由首选项。请参阅 [preference 查询参数]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/#the-preference-query-parameter)。|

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

创建索引：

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

索引文档：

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

### 示例请求

检索词项向量：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/_termvectors/1
body: |
{
  "fields": ["text"],
  "term_statistics": true
}
-->
{% capture step1_rest %}
GET /my-index/_termvectors/1
{
  "fields": [
    "text"
  ],
  "term_statistics": true
}
{% endcapture %}

{% capture step1_python %}


response = client.termvectors(
  index = "my-index",
  id = "1",
  body =   {
    "fields": [
      "text"
    ],
    "term_statistics": true
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

或者，您可以将 `fields` 和 `term_statistics` 作为查询参数提供：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/_termvectors/1?fields=text&term_statistics=true
-->
{% capture step1_rest %}
GET /my-index/_termvectors/1?fields=text&term_statistics=true
{% endcapture %}

{% capture step1_python %}


response = client.termvectors(
  index = "my-index",
  id = "1",
  params = { "fields": "text", "term_statistics": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例响应

响应显示词项向量信息：

```json
{
  "_index": "my-index",
  "_id": "1",
  "_version": 1,
  "found": true,
  "took": 1,
  "term_vectors": {
    "text": {
      "field_statistics": {
        "sum_doc_freq": 5,
        "doc_count": 1,
        "sum_ttf": 5
      },
      "terms": {
        "a": {
          "doc_freq": 1,
          "ttf": 1,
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
          "doc_freq": 1,
          "ttf": 1,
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
          "doc_freq": 1,
          "ttf": 1,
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
          "doc_freq": 1,
          "ttf": 1,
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
          "doc_freq": 1,
          "ttf": 1,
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
}
```

## 响应正文字段

下表列出了所有响应正文字段。

| 字段 | 数据类型 | 说明 |
| `term_vectors` | Object | 包含每个指定字段的词项向量数据。 |
| `term_vectors.text` | Object | 包含 `text` 字段的词项向量详细信息。 |
| `term_vectors.text.field_statistics` | Object | 包含整个字段的统计信息。仅当 `field_statistics` 为 `true` 时才存在。 |
| `term_vectors.text.field_statistics.doc_count` | Integer | 包含指定字段中至少一个词项的文档数。 |
| `term_vectors.text.field_statistics.sum_doc_freq` | Integer | 字段中所有词项的文档频率总和。 |
| `term_vectors.text.field_statistics.sum_ttf` | Integer | 字段中所有词项的总词项频率（包括重复）总和。 |
| `term_vectors.text.terms` | Object | 一个映射，其中每个键是一个词项，每个值包含有关该词项的详细信息。 |
| `term_vectors.text.terms.<term>.term_freq` | Integer | 词项在文档中出现的次数。 |
| `term_vectors.text.terms.<term>.doc_freq` | Integer | 包含该词项的文档数。仅当 `term_statistics` 为 `true` 时才存在。 |
| `term_vectors.text.terms.<term>.ttf` | Integer | 所有文档中的总词项频率。仅当 `term_statistics` 为 `true` 时才存在。 |
| `term_vectors.text.terms.<term>.tokens` | Array | 提供有关各个词项实例信息的词元对象列表。 |
| `term_vectors.text.terms.<term>.tokens[].position` | Integer | 词元在文本中的位置。仅当 `positions` 为 `true` 时才存在。 |
| `term_vectors.text.terms.<term>.tokens[].start_offset` | Integer | 词元的起始字符偏移量。仅当 `offsets` 为 `true` 时才存在。 |
| `term_vectors.text.terms.<term>.tokens[].end_offset` | Integer | 词元的结束字符偏移量。仅当 `offsets` 为 `true` 时才存在。 |
| `term_vectors.text.terms.<term>.tokens[].payload` | String (Base64) | 与词元关联的可选有效负载数据。仅当 `payloads` 为 `true` 且可用时才存在。 |

## 所需权限

如果使用安全插件，请确保您具有适当的权限：`indices:data/read/tv`。
