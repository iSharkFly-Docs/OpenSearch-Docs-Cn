---
layout: default
title: Span 查询
has_children: true
has_toc: false
nav_order: 75
redirect_from: 
  - /opensearch/query-dsl/span-query/
  - /query-dsl/query-dsl/span-query/
  - /query-dsl/span-query/
  - /query-dsl/span/
---

# Span 查询

您可以使用 span 查询执行精确的位置搜索。Span 查询是低级的、特定的查询，可以控制指定查询词项的顺序和邻近性。它们主要用于搜索法律文档和专利。

Span 查询包括以下查询类型：

| 查询类型 | 描述 |
| :--- | :--- |
| [Span containing]({{site.url}}{{site.baseurl}}/query-dsl/span/span-containing/) | 返回包含较小 span 的较大 span。与 `span_within` 查询相反。 |
| [Span field masking]({{site.url}}{{site.baseurl}}/query-dsl/span/span-field-masking/) | 通过使一个字段看起来像另一个字段，允许 span 查询跨不同字段工作。当相同的文本使用不同的分析器索引时很有用。 |
| [Span first]({{site.url}}{{site.baseurl}}/query-dsl/span/span-first/) | 匹配出现在字段开头指定位置数内的词项或短语。 |
| [Span multi-term]({{site.url}}{{site.baseurl}}/query-dsl/span/span-multi-term/) | 使多词项查询（如 `prefix`、`wildcard` 或 `fuzzy`）能够在 span 查询中工作。 |
| [Span near]({{site.url}}{{site.baseurl}}/query-dsl/span/span-near/) | 查找在彼此指定距离内出现的词项或短语。支持要求匹配以特定顺序出现。 |
| [Span not]({{site.url}}{{site.baseurl}}/query-dsl/span/span-not/) | 排除与另一个 span 查询重叠的匹配。 |
| [Span or]({{site.url}}{{site.baseurl}}/query-dsl/span/span-or/) | 匹配满足任何提供的 span 查询的文档。 |
| [Span term]({{site.url}}{{site.baseurl}}/query-dsl/span/span-term/) | 匹配单个词项，同时维护位置信息以供其他 span 查询使用。 |
| [Span within]({{site.url}}{{site.baseurl}}/query-dsl/span/span-within/) | 返回被较大 span 包围的较小 span。与 `span_containing` 查询相反。 |

## 设置

要尝试本节中的示例，请使用以下步骤配置示例索引。

### 步骤 1：创建索引

首先，为电子商务服装网站创建一个索引。`description` 字段使用默认的 `standard` 分析器，而 `description.stemmed` 子字段应用 `english` 分析器以启用词干提取：

```json
PUT /clothing
{
  "mappings": {
    "properties": {
      "description": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "stemmed": {
            "type": "text",
            "analyzer": "english"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

### 步骤 2：索引数据

将示例文档索引到索引中：

```json
POST /clothing/_doc/1
{
  "description": "Long-sleeved dress shirt with a formal collar and button cuffs. "
}

```
{% include copy-curl.html %}

```json
POST /clothing/_doc/2
{
  "description": "Beautiful long dress in red silk, perfect for formal events."
}
```
{% include copy-curl.html %}

```json
POST /clothing/_doc/3
{
  "description": "Short-sleeved shirt with a button-down collar, can be dressed up or down."
}
```
{% include copy-curl.html %}

```json
POST /clothing/_doc/4
{
  "description": "A set of two midi silk shirt dresses with long sleeves in black. "
}
```
{% include copy-curl.html %}
