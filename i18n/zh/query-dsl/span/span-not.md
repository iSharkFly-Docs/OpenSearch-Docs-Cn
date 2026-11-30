---
layout: default
title: Span not
parent: Span 查询
grand_parent: 查询 DSL
nav_order: 60
---

# Span not 查询

`span_not` 查询排除与另一个 span 查询重叠的 span。您还可以指定排除的 span 之前或之后的距离，在此距离内不能发生匹配。

例如，您可以使用 `span_not` 查询来：
- 查找词项，但当它们出现在某些短语中时除外。
- 匹配 span，除非它们靠近特定词项。
- 排除在其他模式一定距离内发生的匹配。

## 示例

要尝试本节中的示例，请完成[设置步骤]({{site.url}}{{site.baseurl}}/query-dsl/span/#setup)。
{: .tip}

以下查询搜索单词"dress"，但当它出现在短语"dress shirt"中时除外：

```json
GET /clothing/_search
{
  "query": {
    "span_not": {
      "include": {
        "span_term": {
          "description": "dress"
        }
      },
      "exclude": {
        "span_near": {
          "clauses": [
            {
              "span_term": {
                "description": "dress"
              }
            },
            {
              "span_term": {
                "description": "shirt"
              }
            }
          ],
          "slop": 0,
          "in_order": true
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

查询匹配文档 2，因为它包含单词"dress"（"Beautiful long dress..."）。文档 1 不匹配，因为它包含短语"dress shirt"，该短语被排除。文档 3 和 4 不匹配，因为它们包含单词"dress"的变体（"dressed"和"dresses"），而查询是在原始字段上搜索的。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json

```
</details>

## 参数

下表列出了 `span_not` 查询支持的所有顶级参数。

| 参数 | 数据类型 | 描述 | 
|:----------|:-----|:------------|
| `include` | Object | 您要查找其匹配的 span 查询。必需。 |
| `exclude` | Object | 应排除其匹配的 span 查询。必需。 |
| `pre` | Integer | 指定 `exclude` span 不能出现在 `include` span 之前给定数量的词元位置内。可选。默认值为 `0`。 |
| `post` | Integer | 指定 `exclude` span 不能出现在 `include` span 之后给定数量的词元位置内。可选。默认值为 `0`。 |
| `dist` | Integer | 相当于将 `pre` 和 `post` 设置为相同的值。可选。 |
