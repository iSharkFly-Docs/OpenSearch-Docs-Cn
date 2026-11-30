---
layout: default
title: Span near
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 50
---

# Span near 查询

`span_near` 查询匹配彼此相近的 span。您可以指定 span 之间可以相距多远以及它们是否需要按特定顺序出现。

例如，您可以使用 `span_near` 查询来：
- 查找在一定距离内出现的词项。
- 匹配单词以特定顺序出现的短语。
- 查找在文本中彼此相近出现的相关概念。

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/#setup)。
{: .tip}

以下查询搜索"sleeve"和"long"的任何形式以任何顺序彼此相邻出现：

```json
GET /clothing/_search
{
  "query": {
    "span_near": {
      "clauses": [
        {
          "span_term": {
            "description.stemmed": "sleev"
          }
        },
        {
          "span_term": {
            "description.stemmed": "long"
          }
        }
      ],
      "slop": 1,
      "in_order": false
    }
  }
}
```
{% include copy-curl.html %}

查询匹配文档 1（"Long-sleeved..."）和 2（"...long fluttered sleeves..."）。在文档 1 中，单词彼此相邻，而在文档 2 中，它们在指定的 slop 距离 `1` 内（它们之间有 1 个单词）。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "took": 3,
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
    "max_score": 0.36496973,
    "hits": [
      {
        "_index": "clothing",
        "_id": "1",
        "_score": 0.36496973,
        "_source": {
          "description": "Long-sleeved dress shirt with a formal collar and button cuffs. "
        }
      },
      {
        "_index": "clothing",
        "_id": "4",
        "_score": 0.25312424,
        "_source": {
          "description": "A set of two midi silk shirt dresses with long fluttered sleeves in black. "
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `span_near` 查询支持的所有顶级参数。

| 参数 | 数据类型 | 描述 | 
|:----------|:-----|:------------|
| `clauses` | 定义要匹配的词项或短语的 span 查询数组。所有指定的词项必须出现在定义的 slop 距离内。必需。 |
| `slop` | Integer | span 之间允许的最大不匹配位置数。必需。 |
| `in_order` | Boolean | span 是否需要按照 `clauses` 数组中的相同顺序出现。可选。默认值为 `false`。 |
