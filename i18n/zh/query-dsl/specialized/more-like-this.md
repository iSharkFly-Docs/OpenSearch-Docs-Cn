---
layout: default
title: More like this
parent: 专用查询
nav_order: 45
has_math: false
---

# More like this

使用 `more_like_this` 查询查找与一个或多个给定文档相似的文档。这对于推荐引擎、内容发现和识别数据集中的相关项目非常有用。

`more_like_this` 查询分析输入文档或文本，并选择最能表征它们的词项。然后它搜索包含这些重要词项的其他文档。

## 先决条件

在使用 `more_like_this` 查询之前，请确保您定位的字段已被索引，并且其数据类型是 [`text`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/text/) 或 [`keyword`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/keyword/)。

如果您在 `like` 部分引用文档，OpenSearch 需要访问其内容。这通常通过默认启用的 `_source` 字段完成。如果禁用了 `_source`，您必须单独存储字段或将其配置为保存 [`term_vector`]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/term-vector/) 数据。

在索引文档时保存 [`term_vector`]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/term-vector/) 信息可以大大加速 `more_like_this` 查询，因为引擎可以直接检索重要词项，而无需在查询时重新分析字段文本。
{: .note}

## 示例：无词项向量优化

使用以下映射创建名为 `articles-basic` 的索引：

```json
PUT /articles-basic
{
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "content": { "type": "text" }
    }
  }
}
```
{% include copy-curl.html %}

添加示例文档：

```json
POST /articles-basic/_bulk
{ "index": { "_id": 1 }}
{ "title": "Exploring the Sahara Desert", "content": "Sand dunes and vast landscapes." }
{ "index": { "_id": 2 }}
{ "title": "Amazon Rainforest Tour", "content": "Dense jungle and exotic wildlife." }
{ "index": { "_id": 3 }}
{ "title": "Mountain Adventures", "content": "Snowy peaks and hiking trails." }
```
{% include copy-curl.html %}

使用以下请求查询：

```json
GET /articles-basic/_search
{
  "query": {
    "more_like_this": {
      "fields": ["content"],
      "like": "jungle wildlife",
      "min_term_freq": 1,
      "min_doc_freq": 1
    }
  }
}
```
{% include copy-curl.html %}

`more_like_this` 查询在 `content` 字段中搜索词项 `jungle` 和 `wildlife`，仅匹配一个文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.9616582,
    "hits": [
      {
        "_index": "articles-basic",
        "_id": "2",
        "_score": 1.9616582,
        "_source": {
          "title": "Amazon Rainforest Tour",
          "content": "Dense jungle and exotic wildlife."
        }
      }
    ]
  }
}
```

## 示例：词项向量优化

使用以下映射创建名为 `articles-optimized` 的索引：

```json
PUT /articles-optimized
{
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "term_vector": "with_positions_offsets"
      },
      "alias": {
        "type": "text",
        "term_vector": "with_positions_offsets"
      },
      "quote": {
        "type": "text",
        "term_vector": "with_positions_offsets"
      }
    }
  }
}
```
{% include copy-curl.html %}

将示例文档插入优化的索引：

```json
POST /articles-optimized/_bulk
{ "index": { "_id": "a1" } }
{ "name": "Diana", "alias": "Wonder Woman", "quote": "Justice will come when it is deserved." }
{ "index": { "_id": "a2" } }
{ "name": "Clark", "alias": "Superman", "quote": "Even in the darkest times, hope cuts through." }
{ "index": { "_id": "a3" } }
{ "name": "Bruce", "alias": "Batman", "quote": "I am vengeance. I am the night. I am Batman!" }
```
{% include copy-curl.html %}

查找 `quote` 字段包含与"dark"和"night"相似词项的文档：

```json
GET /articles-optimized/_search
{
  "query": {
    "more_like_this": {
      "fields": ["quote"],
      "like": "dark night",
      "min_term_freq": 1,
      "min_doc_freq": 1
    }
  }
}
```
{% include copy-curl.html %}

`more_like_this` 查询搜索词项 `dark` 和 `night` 并返回以下命中：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.2363393,
    "hits": [
      {
        "_index": "articles-optimized",
        "_id": "a3",
        "_score": 1.2363393,
        "_source": {
          "name": "Bruce",
          "alias": "Batman",
          "quote": "I am vengeance. I am the night. I am Batman!"
        }
      }
    ]
  }
}
```

## 示例：使用多个文档和文本输入

`more_like_this` 查询允许您在 `like` 参数中提供多个来源。您可以将自由文本与索引中的文档组合。如果您希望搜索结合来自多个示例的相关性信号，这很有用。

在以下示例中，直接提供了一个自定义文档。此外，还包括来自 `heroes` 索引的 ID 为 `5` 的现有文档：

```json
GET /articles-optimized/_search
{
  "query": {
    "more_like_this": {
      "fields": ["name", "alias"],
      "like": [
        {
          "doc": {
            "name": "Diana",
            "alias": "Wonder Woman",
            "quote": "Courage is not the absence of fear, but the triumph over it."
          }
        },
        {
          "_index": "heroes",
          "_id": "5"
        }
      ],
      "min_term_freq": 1,
      "min_doc_freq": 1,
      "max_query_terms": 25
    }
  }
}
```
{% include copy-curl.html %}

返回的结果包含与查询中提供的 `name` 和 `alias` 字段最相似的文章：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 2.140194,
    "hits": [
      {
        "_index": "articles-optimized",
        "_id": "a1",
        "_score": 2.140194,
        "_source": {
          "name": "Diana",
          "alias": "Wonder Woman",
          "quote": "Justice will come when it is deserved."
        }
      },
      {
        "_index": "articles-optimized",
        "_id": "a2",
        "_score": 1.1596459,
        "_source": {
          "name": "Clark",
          "alias": "Superman",
          "quote": "Even in the darkest times, hope cuts through."
        }
      }
    ]
  }
}
```

当您想基于尚未完全索引的新概念提升结果，同时又想结合现有索引文档的知识时，请使用此模式。
{: .note}

# 参数

`more_like_this` 查询唯一必需的参数是 `like`。其余参数有默认值，但允许微调。以下是主要参数类别。

## 文档输入参数

下表指定文档输入参数。

| 参数 | 必需/可选 | 数据类型 | 描述 |
| :--- |  :--- |  :--- |  :--- | 
| `like`| 必需| Array of strings or objects | 定义要查找相似文档的文本或文档。您可以输入自由文本、索引中的真实文档或人工文档。除非被覆盖，否则与字段关联的分析器会处理文本。 |
| `unlike`| 可选| Array of strings or objects | 提供其词项应*排除*在影响查询之外的文本或文档。对于指定负面示例很有用。|
| `fields`| 可选| Array of strings| 列出分析文本时要使用的字段。如果未指定，则使用所有字段。 |

## 词项选择参数

| 参数 | 必需/可选 | 数据类型| 描述|
| :--- |  :--- |  :--- |  :--- | 
| `max_query_terms` | 可选| Integer| 设置从输入中选择的最大词项数。较高的值会增加精度但会减慢执行速度。默认值为 `25`。 |
| `min_term_freq` | 可选| Integer| 在输入中出现次数少于此值的词项将被忽略。默认值为 `2`。|
| `min_doc_freq`| 可选| Integer| 出现在少于此值文档中的词项将被忽略。默认值为 `5`。|
| `max_doc_freq`| 可选| Integer| 出现在超过此限制的文档中的词项将被忽略。对于避免非常常见的单词很有用。默认值为无限制 (2<sup>31</sup> - 1)。 |
| `min_word_length` | 可选| Integer| 忽略短于此值的单词。默认值为 `0`。|
| `max_word_length` | 可选| Integer| 忽略长于此值的单词。默认值为无限制。 |
| `stop_words`| 可选| Array of strings | 定义选择词项时完全忽略的单词列表。|
| `analyzer`| 可选| String | 用于处理输入文本的自定义分析器。默认为 `fields` 中列出的第一个字段的分析器。|

## 查询形成参数

| 参数 | 必需/可选 | 数据类型 | 描述 |
| :--- |  :--- |  :--- |  :--- |
| `minimum_should_match`| 可选 | String | 指定最终查询中必须匹配的最小词项数。该值可以是百分比或固定数字。有助于微调召回率和精确度之间的平衡。默认值为 `30%` |
| `fail_on_unsupported_field` | 可选 | Boolean | 确定如果目标字段之一不是兼容类型（`text` 或 `keyword`）是否抛出错误。设置为 `false` 以静默跳过不支持的字段。默认值为 `true`。 |
| `boost_terms` | 可选 | Float | 根据词频-逆文档频率 (TF-IDF) 权重对选定的词项应用提升。任何大于 `0` 的值都会使用指定的因子激活词项提升。默认值为 `0`。 |
| `include` | 可选 | Boolean | 如果为 `true`，则 `like` 中提供的源文档将包含在结果命中中。默认值为 `false`。 |
| `boost` | 可选 | Float | 乘以整个 `more_like_this` 查询的相关性分数。默认值为 `1.0`。 |
