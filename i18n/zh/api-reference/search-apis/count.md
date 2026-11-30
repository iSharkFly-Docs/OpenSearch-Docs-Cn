---
layout: default
title: Count
parent: Search APIs
nav_order: 35
redirect_from:
 - /opensearch/rest-api/count/
 - /api-reference/count/
---

# Count API
**引入版本 1.0**
{: .label .label-purple }

Count API 返回与查询匹配的文档数量。您可以使用它来检索索引、数据流或集群的文档数量。常见的使用场景包括：

- 在不检索实际文档的情况下检索索引或数据流中的文档总数。
- 通过统计匹配特定条件的文档来验证数据是否已正确索引。
- 通过跟踪不同时间段的文档数量来监控数据增长。
- 在运行昂贵的搜索操作之前，通过首先检索匹配的文档数量来验证查询结果。

当您只需要文档计数时，Count API 比使用 `size: 0` 的 Search API 更高效，因为它专门针对计数操作进行了优化。为了提高性能，OpenSearch 会将计数查询并行分发到所有分片。每个分片使用其一个可用副本处理请求，允许随着副本数量的增加进行水平扩展。

或者，您可以使用 [CAT Indices API]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-indices/) 或 [CAT Count API]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-count/) 来检索每个索引或数据流中的文档数量。
{: .note }

<!-- spec_insert_start
api: count
component: endpoints
-->
## 端点
```json
GET  /_count
POST /_count
GET  /{index}/_count
POST /{index}/_count
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: count
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | 列表或字符串 | 要搜索的数据流、索引和别名的逗号分隔列表。支持通配符 (`*`)。要搜索所有数据流和索引，请省略此参数或使用 `*` 或 `_all`。 |

<!-- spec_insert_end -->

<!-- spec_insert_start
api: count
component: query_parameters
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `allow_no_indices` | Boolean | 如果为 `false`，当任何通配符表达式、索引别名或 `_all` 值仅针对缺失或关闭的索引时，请求会返回错误。即使请求针对其他开放索引，此行为也适用。 | N/A |
| `analyze_wildcard` | Boolean | 如果为 `true`，则分析通配符和前缀查询。此参数只能在指定 `q` 查询字符串参数时使用。 | `false` |
| `analyzer` | String | 用于查询字符串的分析器。此参数只能在指定 `q` 查询字符串参数时使用。 | N/A |
| `default_operator` | String | 查询字符串查询的默认运算符：`AND` 或 `OR`。此参数只能在指定 `q` 查询字符串参数时使用。<br> 有效值为：`and`、`AND`、`or` 和 `OR`。 | N/A |
| `df` | String | 当查询字符串中未给出字段前缀时用作默认字段。此参数只能在指定 `q` 查询字符串参数时使用。 | N/A |
| `expand_wildcards` | 列表或字符串 | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。<br> 有效值为：<br> - `all`：匹配任何索引，包括隐藏索引。<br> - `closed`：匹配关闭的非隐藏索引。<br> - `hidden`：匹配隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> - `open`：匹配开放的非隐藏索引。 | N/A |
| `ignore_throttled` | Boolean | 如果为 `true`，当冻结时忽略具体的、扩展的或别名索引。 | N/A |
| `ignore_unavailable` | Boolean | 如果为 `false`，当请求针对缺失或关闭的索引时返回错误。 | N/A |
| `lenient` | Boolean | 如果为 `true`，查询字符串中基于格式的查询失败（例如向数值字段提供文本）将被忽略。 | N/A |
| `min_score` | Float | 设置文档必须具有的最小 `_score` 值才能包含在结果中。 | N/A |
| `preference` | String | 指定应在其上执行操作的节点或分片。默认为随机。 | `random` |
| `q` | String | Lucene 查询字符串语法中的查询。 | N/A |
| `routing` | 列表或字符串 | 用于将操作路由到特定分片的自定义值。 | N/A |
| `terminate_after` | Integer | 每个分片要收集的最大文档数。如果查询达到此限制，OpenSearch 会提前终止查询。OpenSearch 在排序之前收集文档。 | N/A |

<!-- spec_insert_end -->

## 请求正文字段

请求正文是可选的。您可以使用它通过 Query DSL 定义的查询来限制结果。

字段 | 数据类型 | 描述
:--- | :--- | :---
`query` | Object | 用于过滤文档的查询。如果未指定，将使用 `match_all` 查询来计数目标中的所有文档。有关 OpenSearch 查询的更多信息，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。

## 示例：统计集群中的所有文档

以下示例请求返回整个集群中所有文档的总计数：

<!-- spec_insert_start
component: example_code
rest: GET /_count
-->
{% capture step1_rest %}
GET /_count
{% endcapture %}

{% capture step1_python %}

response = client.count()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：统计多个索引中的所有文档

以下示例请求返回 `movies` 和 `tv_shows` 索引中所有文档的总计数：

<!-- spec_insert_start
component: example_code
rest: GET /movies,tv_shows/_count
-->
{% capture step1_rest %}
GET /movies,tv_shows/_count
{% endcapture %}

{% capture step1_python %}


response = client.count(
  index = "movies,tv_shows"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：统计匹配查询的文档

以下示例请求统计 `movies` 索引中 `genre` 字段为 `drama` 的文档：

<!-- spec_insert_start
component: example_code
rest: POST /movies/_count
body: |
{
  "query": {
    "term": {
      "genre": "drama"
    }
  }
}
-->
{% capture step1_rest %}
POST /movies/_count
{
  "query": {
    "term": {
      "genre": "drama"
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.count(
  index = "movies",
  body =   {
    "query": {
      "term": {
        "genre": "drama"
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：使用查询字符串统计文档

以下示例请求使用 `q` 查询参数来统计 `genre` 字段为 `drama` 的文档：

<!-- spec_insert_start
component: example_code
rest: GET /movies/_count?q=genre:drama
-->
{% capture step1_rest %}
GET /movies/_count?q=genre:drama
{% endcapture %}

{% capture step1_python %}


response = client.count(
  index = "movies",
  params = { "q": "genre:drama" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：提前终止的文档统计

以下示例请求使用 `terminate_after` 参数在找到三个匹配文档后停止计数：

<!-- spec_insert_start
component: example_code
rest: POST /movies/_count?terminate_after=3
body: |
{
  "query": {
    "match_all": {}
  }
}
-->
{% capture step1_rest %}
POST /movies/_count?terminate_after=3
{
  "query": {
    "match_all": {}
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.count(
  index = "movies",
  params = { "terminate_after": "3" },
  body =   {
    "query": {
      "match_all": {}
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下示例响应显示文档计数和分片信息：

```json
{
  "count" : 7,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  }
}
```

使用 `terminate_after` 参数时，响应包含一个 `terminated_early` 字段：

```json
{
  "terminated_early" : true,
  "count" : 7,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  }
}
```

## 响应正文字段

Count API 响应包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`count` | Integer | 匹配查询的文档总数。如果未提供查询，这表示指定目标中的所有文档。
`_shards` | Object | 包含有关计数操作中涉及的分片的信息。
`_shards.total` | Integer | 为计数操作查询的分片总数。
`_shards.successful` | Integer | 成功执行计数操作的分片数量。
`_shards.skipped` | Integer | 计数操作期间跳过的分片数量。如果分片不包含任何匹配查询的文档，则可能会被跳过。
`_shards.failed` | Integer | 未能执行计数操作的分片数量。如果此值大于 0，请检查集群健康状况和分片分配。
`terminated_early` | Boolean | 仅在使用 `terminate_after` 查询参数时出现。当为 `true` 时，表示计数操作在统计所有匹配文档之前被终止。

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`indices:data/read/search`。
