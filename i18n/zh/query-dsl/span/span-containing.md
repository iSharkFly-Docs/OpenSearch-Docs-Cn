---
layout: default
title: Span containing
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 10
---

# Span containing 查询

`span_containing` 查询查找较大文本模式（如短语或一组单词）在其边界内包含较小文本模式的匹配。可以将其视为查找单词或短语，但仅当它出现在特定较大上下文中时。

例如，您可以使用 `span_containing` 查询执行以下搜索：

- 查找单词"quick"，但仅当它出现在同时提及狐狸和行为的句子中时。
- 确保某些词项出现在其他词项的上下文中---而不是文档中的任何位置。
- 搜索出现在较大有意义短语中的特定单词。

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/#setup)。
{: .tip}

以下查询搜索出现在较大 span 内的单词"red"，该较大 span 包含单词"silk"和"dress"（不一定按该顺序）在彼此 5 个单词内：

```json
GET /clothing/_search
{
  "query": {
    "span_containing": {
      "little": {
        "span_term": {
          "description": "red"
        }
      },
      "big": {
        "span_near": {
          "clauses": [
            {
              "span_term": {
                "description": "silk"
              }
            },
            {
              "span_term": {
                "description": "dress"
              }
            }
          ],
          "slop": 5,
          "in_order": false
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

查询匹配文档 1，因为：

- 它找到一个 span，其中"silk"和"dress"在彼此最多 5 个单词内出现（"...dress in red silk..."）。词项"silk"和"dress"在彼此 2 个单词内（它们之间有 2 个单词）。
- 在这个较大的 span 内，它找到词项"red"。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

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
    "max_score": 1.1577396,
    "hits": [
      {
        "_index": "clothing",
        "_id": "2",
        "_score": 1.1577396,
        "_source": {
          "description": "Beautiful long dress in red silk, perfect for formal events."
        }
      }
    ]
  }
}
```

</details>

`little` 和 `big` 参数都可以包含任何类型的 span 查询，在需要时允许复杂的嵌套 span 查询。

## 参数

下表列出了 `span_containing` 查询支持的所有顶级参数。所有参数都是必需的。

| 参数 |  数据类型 | 描述 |
|:-----------|:------|:-------------|
| `little` | Object | 必须包含在 `big` span 内的 span 查询。这定义了您在较大上下文中搜索的 span。 |
| `big` | Object | 定义 `little` span 必须出现的边界的包含 span 查询。这为您的搜索建立上下文。 |
