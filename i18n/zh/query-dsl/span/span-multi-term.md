---
layout: default
title: Span multi-term
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 40
---

# Span multi-term 查询

`span_multi` 查询允许您将多词项查询（如 `wildcard`、`fuzzy`、`prefix`、`range` 或 `regexp`）包装为 span 查询。这使您能够在其他 span 查询中使用这些更灵活的匹配查询。

例如，您可以使用 `span_multi` 查询来：
- 查找具有常见前缀的单词靠近其他词项。
- 在 span 内匹配单词的模糊变体。
- 在 span 查询中使用正则表达式。

>`span_multi` 查询可能匹配许多词项。为避免过度使用内存，您可以：
>- 为多词项查询设置 `rewrite` 参数。
>- 使用 `top_terms_*` 重写方法。
>- 如果您仅对 `prefix` 查询使用 `span_multi`，请考虑为文本字段启用 `index_prefixes` 选项。这会自动将字段上的任何 `prefix` 查询重写为匹配索引前缀的单词项查询。
{: .note}

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/index/#setup)。
{: .tip}

`span_multi` 查询使用以下语法包装 `prefix` 查询：

```json
"span_multi": {
  "match": {
    "prefix": {
      "description": {
        "value": "flutter"
      }
    }
  }
}
```

以下查询搜索以"dress"开头的单词，在彼此最多 5 个单词内靠近任何形式的"sleeve"：

```json
GET /clothing/_search
{
  "query": {
    "span_near": {
      "clauses": [
        {
          "span_multi": {
            "match": {
              "prefix": {
                "description": {
                  "value": "dress"
                }
              }
            }
          }
        },
        {
          "field_masking_span": {
            "query": {
              "span_term": {
                "description.stemmed": "sleev"
              }
            },
            "field": "description"
          }
        }
      ],
      "slop": 5,
      "in_order": false
    }
  }
}
```
{% include copy-curl.html %}

查询匹配文档 1（"Long-sleeved dress..."）和 4（"...dresses with long fluttered sleeves..."），因为"dress"和"long"在两个文档中都在最大距离内出现。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "took": 5,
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
    "max_score": 1.7590723,
    "hits": [
      {
        "_index": "clothing",
        "_id": "1",
        "_score": 1.7590723,
        "_source": {
          "description": "Long-sleeved dress shirt with a formal collar and button cuffs. "
        }
      },
      {
        "_index": "clothing",
        "_id": "4",
        "_score": 0.84792376,
        "_source": {
          "description": "A set of two midi silk shirt dresses with long fluttered sleeves in black. "
        }
      }
    ]
  }
}
```
</details>

## 参数

下表列出了 `span_multi` 查询支持的所有顶级参数。所有参数都是必需的。

| 参数 | 数据类型 | 描述 |
|:----------|:-----|:------------|
| `match` | Object | 要包装的多词项查询（可以是 `prefix`、`wildcard`、`fuzzy`、`range` 或 `regexp`）。 |
