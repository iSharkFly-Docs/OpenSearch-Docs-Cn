---
layout: default
title: 模糊性
nav_order: 82
---

# 模糊性

`fuzziness` 参数允许查询匹配与搜索词项略有不同的词项，因此即使用户输入错误，搜索仍然会返回结果。例如，启用模糊性后，搜索 `lantren` 将匹配包含 `lantern` 的文档。

模糊性以编辑次数来衡量。编辑是以下单字符更改之一：

- 插入一个字符，例如，`tnt` 变为 `tent`
- 删除一个字符，例如，`tennt` 变为 `tent`
- 用一个字符替换另一个字符，例如，`tant` 变为 `tent`
- 交换两个相邻字符（_转置_），例如，`tnet` 变为 `tent`

将一个词项更改为另一个词项所需的编辑次数称为 [Damerau-Levenshtein 距离](https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance)。如果词项与搜索词项的距离不大于允许的编辑次数，则该词项匹配。

以下查询和功能支持 `fuzziness`：

- [`fuzzy`]({{site.url}}{{site.baseurl}}/query-dsl/term/fuzzy/) 查询，默认启用模糊性 (`AUTO`)
- [`match`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match/)、[`multi_match`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/multi-match/) 和 [`match_bool_prefix`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match-bool-prefix/) 查询，除非您指定，否则模糊性被禁用
- [`intervals`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/intervals/) 查询的 `fuzzy` 规则
- [`query_string`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/) 和 [`simple_query_string`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/simple-query-string/) 查询，它们使用 `~` 运算符，例如 `tnt~` 或 `tnt~1`
- [completion]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/completion/) 建议器

## 模糊性值

下表列出了您可以为 `fuzziness` 指定的值。

值 | 描述
:--- | :---
`0`、`1` 或 `2` | 允许的最大编辑次数。`0` 需要精确匹配。OpenSearch 最多支持 2 次编辑：更大的整数将被视为 `2`。
`AUTO` | 根据搜索词项的长度设置允许的编辑次数。0-2 个字符的词项必须精确匹配，3-5 个字符的词项允许 1 次编辑，6 个或更多字符的词项允许 2 次编辑。推荐用于大多数搜索。
`AUTO:<low>,<high>` | 类似于 `AUTO`，但使用自定义长度阈值。短于 `<low>` 字符的词项必须精确匹配，短于 `<high>` 字符的词项允许 1 次编辑，更长的词项允许 2 次编辑。例如，`AUTO:4,7` 对于 0-3 个字符的词项需要精确匹配，对于 4-6 个字符的词项允许 1 次编辑，对于 7 个或更多字符的词项允许 2 次编辑。`AUTO` 等同于 `AUTO:3,6`。

`AUTO` 取决于搜索词项的长度，而不是索引词项的长度。例如，5 个字符的搜索词项 `lntrn` 仅允许 1 次编辑，因此它不匹配需要 2 次编辑的 `lantern`。要为 5 个字符的词项允许 2 次编辑，请降低高阈值，例如降至 `AUTO:3,5`。

## 相关参数

以下参数控制如何应用模糊匹配。某些查询对同一参数使用不同的名称。下表列出了每个参数的所有名称。

参数 | 描述
:--- | :---
`fuzzy_transpositions`、`transpositions` | 两个相邻字符的交换是否算作一次编辑。如果为 `false`，转置算作两次编辑，距离为 [Levenshtein 距离](https://en.wikipedia.org/wiki/Levenshtein_distance)，不包括转置。默认值为 `true`。
`fuzzy_prefix_length`、`prefix_length` | 必须精确匹配的前导字符数。仅在此前缀之后允许编辑。例如，将 `prefix_length` 设置为 `1` 时，`xent` 不匹配 `tent`。增加 `prefix_length` 会减少候选词项的数量并加快查询速度。默认值为 `0`。
`fuzzy_max_expansions`、`max_expansions` | 查询扩展到的最大候选词项数。默认值为 `50`。较低的值使查询更快，但可能会跳过匹配的词项。
`fuzzy_rewrite`、`rewrite` | 确定 OpenSearch 如何将候选词项转换为查询，这会影响匹配文档的评分方式。接受与其他多词项查询的 `rewrite` 参数相同的值，例如 `constant_score` 或 `top_terms_N`。有关每个值的描述，请参阅 [Rewrite]({{site.url}}{{site.baseurl}}/query-dsl/rewrite-parameter/)。默认情况下，模糊匹配基于匹配词项的频率进行评分（`top_terms_blended_freqs_N`，其中 `N` 是 `max_expansions` 值）。将 `fuzzy_rewrite` 设置为 `constant_score` 会为所有匹配的文档赋予 `1.0` 的分数。

## 示例：匹配拼写错误的词项

将文档索引到 `fuzzy-test` 索引中：

```json
PUT /fuzzy-test/_doc/1?refresh=true
{
  "product": "lantern"
}
```
{% include copy-curl.html %}

使用 `AUTO` 模糊性搜索拼写错误的词项 `lamtrn`。该词项距离 `lantern` 有 2 次编辑：`m` 替换 `n`，并且缺少 `e`。因为该词项包含 6 个字符，`AUTO` 允许 2 次编辑：

```json
GET /fuzzy-test/_search
{
  "query": {
    "match": {
      "product": {
        "query": "lamtrn",
        "fuzziness": "AUTO"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

```json
{
  "took": 4,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.08717638,
    "hits": [
      {
        "_index": "fuzzy-test",
        "_id": "1",
        "_score": 0.08717638,
        "_source": {
          "product": "lantern"
        }
      }
    ]
  }
}
```

将 `fuzziness` 设置为 `1` 时，相同的查询不返回任何结果。

## 示例：匹配交换的字符

默认情况下，交换两个相邻字符算作一次编辑。以下请求搜索 `lantren`，其中 `e` 和 `r` 被交换，并且仅允许 1 次编辑：

```json
GET /fuzzy-test/_search
{
  "query": {
    "match": {
      "product": {
        "query": "lantren",
        "fuzziness": 1
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档，因为转置算作 1 次编辑：

```json
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.11208393,
    "hits": [
      {
        "_index": "fuzzy-test",
        "_id": "1",
        "_score": 0.11208393,
        "_source": {
          "product": "lantern"
        }
      }
    ]
  }
}
```

如果在相同的请求中将 `fuzzy_transpositions` 设置为 `false`，转置算作 2 次编辑，查询不返回任何结果。

## 示例：为短词项允许更多编辑

使用 `AUTO` 时，5 个字符的搜索词项 `lntrn` 仅允许 1 次编辑，并且不匹配需要 2 次编辑的 `lantern`。以下请求将高阈值降低到 5，以便 5 个字符的词项允许 2 次编辑：

```json
GET /fuzzy-test/_search
{
  "query": {
    "match": {
      "product": {
        "query": "lntrn",
        "fuzziness": "AUTO:3,5"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

```json
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.07845875,
    "hits": [
      {
        "_index": "fuzzy-test",
        "_id": "1",
        "_score": 0.07845875,
        "_source": {
          "product": "lantern"
        }
      }
    ]
  }
}
```
