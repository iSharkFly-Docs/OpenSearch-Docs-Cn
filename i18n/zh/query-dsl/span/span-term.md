---
layout: default
title: Span term
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 80
---

# Span term 查询

`span_term` 查询是最基本的 span 查询，用于匹配包含单个词项的 span。它是更复杂 span 查询的构建块。

例如，您可以使用 `span_term` 查询来：
- 查找可在其他 span 查询中使用的精确词项匹配。
- 在维护位置信息的同时匹配特定单词。
- 创建可与其他 span 查询组合的基本 span。

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/#setup)。
{: .tip}

以下查询搜索精确词项"formal"：

```json
GET /clothing/_search
{
  "query": {
    "span_term": {
      "description": "formal"
    }
  }
}
```
{% include copy-curl.html %}

或者，您可以在 `value` 参数中指定搜索词项：

```json
GET /clothing/_search
{
  "query": {
    "span_term": {
      "description": {
        "value": "formal"
      }
    }
  }
}
```
{% include copy-curl.html %}

您还可以指定 `boost` 值以提升文档分数：

```json
GET /clothing/_search
{
  "query": {
    "span_term": {
      "description": {
        "value": "formal",
        "boost": 2
      }
    }
  }
}
```
{% include copy-curl.html %}

查询匹配文档 1 和 2，因为它们包含精确词项"formal"。位置信息被保留以供其他 span 查询使用。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1.498922,
    "hits": [
      {
        "_index": "clothing",
        "_id": "2",
        "_score": 1.498922,
        "_source": {
          "description": "Beautiful long dress in red silk, perfect for formal events."
        }
      },
      {
        "_index": "clothing",
        "_id": "1",
        "_score": 1.4466847,
        "_source": {
          "description": "Long-sleeved dress shirt with a formal collar and button cuffs. "
        }
      }
    ]
  }
}
```
</details>

## 参数

下表列出了 `span_term` 查询支持的所有顶级参数。

| 参数  | 数据类型 | 描述 |
|:----------------|:------------|:--------|
| `<field>` | String 或 object | 要搜索的字段名称。 |
