---
layout: default
title: Span field masking
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 20
---

# Span field masking 查询

`field_masking_span` 查询通过"掩码"查询的真实字段，允许 span 查询跨不同字段匹配。当处理多字段（使用不同分析器索引的相同内容）或需要跨不同字段运行 span 查询（如 `span_near` 或 `span_or`，这通常是不允许的）时，这特别有用。

例如，您可以使用 `field_masking_span` 查询来：
- 跨原始字段及其词干版本匹配词项。
- 在单个 span 操作中组合不同字段上的 span 查询。
- 使用不同分析器处理索引的相同内容。

使用字段掩码时，相关性分数是使用掩码字段的特征（规范）而不是正在搜索的实际字段计算的。这意味着如果掩码字段具有与正在搜索的字段不同的属性（如长度或提升值），您可能会收到意外的评分结果。
{: .note}

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/#setup)。
{: .tip}

以下查询在词干字段中搜索单词"long"靠近单词"sleeve"的变体：

```json
GET /clothing/_search
{
  "query": {
    "span_near": {
      "clauses": [
        {
          "span_term": {
            "description": "long"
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
      "slop": 1,
      "in_order": true
    }
  }
}

```
{% include copy-curl.html %}

查询匹配文档 1 和 4：
- 词项"long"在两个文档的 `description` 字段中出现。
- 文档 1 包含单词"sleeved"，文档 4 包含单词"sleeves"。
- `field_masking_span` 使词干字段匹配看起来好像它在原始字段中。
- 词项在指定顺序中彼此 1 个位置内出现（"long"必须出现在"sleeve"之前）。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "took": 7,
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
    "max_score": 0.7444251,
    "hits": [
      {
        "_index": "clothing",
        "_id": "1",
        "_score": 0.7444251,
        "_source": {
          "description": "Long-sleeved dress shirt with a formal collar and button cuffs. "
        }
      },
      {
        "_index": "clothing",
        "_id": "4",
        "_score": 0.4291246,
        "_source": {
          "description": "A set of two midi silk shirt dresses with long fluttered sleeves in black. "
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `field_masking_span` 查询支持的所有顶级参数。所有参数都是必需的。

| 参数 | 数据类型 | 描述 |
|:----------|:-----|:------------|
| `query` | Object | 要在实际字段上执行的 span 查询。 |
| `field` | String | 用于掩码查询的字段名称。其他 span 查询将把此查询视为在此字段上执行。 |
