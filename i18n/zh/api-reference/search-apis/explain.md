---
layout: default
title: Explain
parent: Search APIs
nav_order: 40
redirect_from:
 - /opensearch/rest-api/explain/
 - /api-reference/explain/
---

# Explain API
**引入版本 1.0**
{: .label .label-purple }

Explain API 返回有关特定文档为何匹配或不匹配查询的详细信息。此 API 帮助您了解 OpenSearch 如何计算每个搜索结果的相关性分数 (`_score`)，使其成为调试搜索相关性问题和优化查询的重要工具。

OpenSearch 使用名为 [Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25) 的概率排名框架来计算相关性分数。Okapi BM25 基于 Apache Lucene 使用的原始[词频/逆文档频率 (TF/IDF)](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/package-summary.html#scoring) 框架。

在资源和时间方面，使用 Explain API 的成本都很高。对于生产集群，我们建议仅将其用于故障排除目的。
{: .warning }

## 限制

Explain API 不支持 `search_pipeline` 参数。发送带有内联或命名搜索管道的请求会导致 `parsing_exception` 错误。这适用于所有查询类型。

要在 `explain` 中使用搜索管道处理器，请向 [Search API]({{site.url}}{{site.baseurl}}/api-reference/search/) 提供 `explain=true` 查询参数。有关在混合查询中使用 `explain` 的更多信息，请参阅[混合搜索解释]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/explain/)。

<!-- spec_insert_start
api: explain
component: endpoints
-->
## 端点
```json
GET  /{index}/_explain/{id}
POST /{index}/_explain/{id}
```
<!-- spec_insert_end -->

## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `id` | **必需** | String | 文档 ID。 |
| `index` | **必需** | String | 要搜索的索引。只能指定单个索引名称。 |

## 查询参数

您必须指定索引和文档 ID。所有其他参数都是可选的。

参数 | 类型 | 描述 | 必需
:--- | :--- | :--- | :---
`analyzer` | String | 用于 `q` 查询字符串的分析器。仅在使用 `q` 时有效。 | 否
`analyze_wildcard` | Boolean | 是否分析 `q` 字符串中的通配符和前缀查询。仅在使用 `q` 时有效。默认值为 `false`。 | 否
`default_operator` | String | `q` 查询字符串的默认布尔运算符（`AND` 或 `OR`）。仅在使用 `q` 时有效。默认值为 `OR`。  | 否
`df` | String | 如果 `q` 字符串中未指定字段，则搜索的默认字段。仅在使用 `q` 时有效。 | 否
`lenient` | Boolean | 指定 OpenSearch 是否应忽略基于格式的查询失败（例如，查询文本字段以查找整数）。默认值为 `false`。 | 否
`preference` | String | 指定从哪个分片检索结果的偏好。可用选项为 `_local`（告诉操作从本地分配的分片副本检索结果）和分配给特定分片副本的自定义字符串值。默认情况下，OpenSearch 在随机分片上执行解释操作。 | 否
`q` | String | [Lucene 语法]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/#query-string-syntax)中的查询字符串。使用时，您可以使用 `analyzer`、`analyze_wildcard`、`default_operator`、`df` 和 `stored_fields` 参数配置查询行为。 | 否
`stored_fields` | String | 要返回的存储字段的逗号分隔列表。如果省略，仅返回 `_source`。 | 否
`routing` | String | 用于将操作路由到特定分片的值。 | 否
`_source` | String | 是否在响应正文中包含 `_source` 字段。有效值为 `true`（包含完整的 `_source`）、`false`（排除 `_source`）或要在查询响应中包含的源字段的逗号分隔列表。默认情况下，当未指定时，Explain API 响应中不返回 `_source` 字段。 | 否
`_source_excludes` | String | 要在查询响应中排除的源字段的逗号分隔列表。 | 否
`_source_includes` | String | 要在查询响应中包含的源字段的逗号分隔列表。 | 否

## 请求正文字段

请求正文包含要针对指定文档解释的查询。下表列出了可用的请求正文字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`query` | Object | 要针对文档执行的查询。使用与 [Search API]({{site.url}}{{site.baseurl}}/api-reference/search/) 相同的查询语法。有关查询类型的更多信息，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。

## 示例：解释匹配查询

以下示例解释了为什么 `products` 索引中的文档 `1` 与 `name` 字段中术语 "computer" 的查询匹配：

<!-- spec_insert_start
component: example_code
rest: POST /products/_explain/1
body: |
{
  "query": {
    "match": {
      "name": "computer"
    }
  }
}
-->
{% capture step1_rest %}
POST /products/_explain/1
{
  "query": {
    "match": {
      "name": "computer"
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.explain(
  id = "1",
  index = "products",
  body =   {
    "query": {
      "match": {
        "name": "computer"
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

Explain API 返回一个响应，其中包括文档是否匹配查询以及分数计算的详细分解。解释包括 BM25 评分公式组成部分：词频 (`tf`)、逆文档频率 (`idf`) 和字段长度归一化：

<details markdown="block">
  <summary>
    解释匹配查询的响应
  </summary>
  {: .text-delta}

```json
{
  "_index": "products",
  "_id": "1",
  "matched": true,
  "explanation": {
    "value": 0.31506687,
    "description": "weight(name:computer in 0) [PerFieldSimilarity], result of:",
    "details": [
      {
        "value": 0.31506687,
        "description": "score(freq=1.0), computed as boost * idf * tf from:",
        "details": [
          {
            "value": 0.6931472,
            "description": "idf, computed as log(1 + (N - n + 0.5) / (n + 0.5)) from:",
            "details": [
              {
                "value": 2,
                "description": "n, number of documents containing term",
                "details": []
              },
              {
                "value": 4,
                "description": "N, total number of documents with field",
                "details": []
              }
            ]
          },
          {
            "value": 0.45454544,
            "description": "tf, computed as freq / (freq + k1 * (1 - b + b * dl / avgdl)) from:",
            "details": [
              {
                "value": 1.0,
                "description": "freq, occurrences of term within document",
                "details": []
              },
              {
                "value": 1.2,
                "description": "k1, term saturation parameter",
                "details": []
              },
              {
                "value": 0.75,
                "description": "b, length normalization parameter",
                "details": []
              },
              {
                "value": 2.0,
                "description": "dl, length of field",
                "details": []
              },
              {
                "value": 2.0,
                "description": "avgdl, average length of field",
                "details": []
              }
            ]
          }
        ]
      }
    ]
  }
}
```

</details>

## 示例：使用查询字符串参数

您可以使用 `q` 参数使用 Lucene 查询字符串语法指定查询，而不是提供请求正文。以下示例解释了为什么文档 `1` 匹配查询字符串 "name:laptop"：

<!-- spec_insert_start
component: example_code
rest: GET /products/_explain/1?q=name:laptop
-->
{% capture step1_rest %}
GET /products/_explain/1?q=name:laptop
{% endcapture %}

{% capture step1_python %}


response = client.explain(
  id = "1",
  index = "products",
  params = { "q": "name:laptop" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 响应正文字段

响应包含有关文档是否匹配查询以及相关性分数如何计算的详细信息。下表列出了响应正文字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`_index` | String | 包含文档的索引名称。
`_id` | String | 文档 ID。
`matched` | Boolean | 文档是否匹配查询。如果为 `true`，则文档匹配并具有相关性分数。如果为 `false`，则文档不匹配查询。
`explanation` | Object | 分数计算的解释。包含以下嵌套字段：`value`（计算的分数或分数组成部分）、`description`（计算的人类可读描述）和 `details`（嵌套计算的子解释数组）。
`explanation.value` | Float | 分数计算的数值结果。对于顶级解释，这是最终相关性分数。对于嵌套解释，这表示中间计算值。
`explanation.description` | String | 正在执行的计算的描述。对于 BM25 评分，这通常描述评分公式组成部分，例如词频 (`tf`)、逆文档频率 (`idf`) 和归一化因子。
`explanation.details` | Array of objects | 将分数计算分解为组成部分的嵌套解释对象数组。每个详细对象具有与解释对象相同的结构（带有 `value`、`description` 和 `details` 字段）。
`get` | Object | 文档元数据和源数据。仅在使用 `_source` 或 `stored_fields` 参数时包含。包含诸如 `_seq_no`、`_primary_term`、`found` 和 `_source` 等字段。
`get._source` | Object | 文档的原始 JSON 内容。仅在指定 `_source` 参数时包含。

## BM25 评分组成部分

解释详细信息包括以下 BM25 评分组成部分。

字段 | 描述
:--- | :---
`idf` | 逆文档频率。衡量术语在索引中所有文档中的稀有程度或常见程度。计算为 `log(1 + (N - n + 0.5) / (n + 0.5))`，其中 `N` 是具有该字段的文档总数，`n` 是包含该术语的文档数量。稀有术语具有较高的 IDF 值，对相关性分数的贡献更大。
`tf` | 词频。衡量术语在文档字段中出现的频率。计算为 `freq / (freq + k1 * (1 - b + b * dl / avgdl))`，其中 `freq` 是术语出现的次数，`k1` 是术语饱和参数（默认为 1.2），`b` 是长度归一化参数（默认为 0.75），`dl` 是字段长度，`avgdl` 是所有文档的平均字段长度。更频繁的术语对相关性分数的贡献更大，但收益递减。
`k1` | 术语饱和参数。控制随着词频增加分数增加的速度。默认值为 1.2。较低的值导致分数更快地饱和，而较高的值允许词频对分数产生更大的影响。
`b` | 长度归一化参数。控制字段长度对分数的影响程度。默认值为 0.75。值为 0 禁用长度归一化，而值为 1 完全按字段长度归一化。具有匹配术语的较短字段通常会获得较高的分数。
`dl` | 文档字段长度。此特定文档的字段中的标记数。
`avgdl` | 平均文档字段长度。索引中所有文档的字段中的平均标记数。
`boost` | 查询提升值。应用于分数的乘数。当在查询中未明确指定时，默认提升为 1.0。

最终相关性分数是通过将这些组成部分相乘计算得出的：`score = boost * idf * tf`。这些值在添加或更新文档时在索引时计算和存储，并且可能基于分片级统计信息具有小的不准确性。

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`indices:data/read/explain`。
