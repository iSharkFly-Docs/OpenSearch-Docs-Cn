---
layout: default
title: 解释
nav_order: 30
redirect_from: 
 - /opensearch/rest-api/explain/
---

# 解释
**1.0 版本引入**
{: .label .label-purple }

想知道为什么某个特定文档在查询中排名更高（或更低）？你可以使用解释 API 来获取每个结果的相关性分数（`_score`）是如何计算的说明。

OpenSearch 使用名为 [Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25) 的概率排名框架来计算相关性分数。Okapi BM25 基于 Apache Lucene 使用的原始 [TF/IDF](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/package-summary.html#scoring) 框架。

解释 API 在资源和时间方面都是昂贵的操作。在生产集群上，我们建议仅在故障排除时谨慎使用它。
{: .warning }


## 示例

要查看所有结果的解释输出，请在 URL 或请求正文中将 `explain` 标志设置为 `true`：

```json
POST opensearch_dashboards_sample_data_ecommerce/_search?explain=true
{
  "query": {
    "match": {
      "customer_first_name": "Mary"
    }
  }
}
```
{% include copy-curl.html %}

更常见的情况是，你想要单个文档的输出。在这种情况下，请在 URL 中指定文档 ID：

```json
POST opensearch_dashboards_sample_data_ecommerce/_explain/EVz1Q3sBgg5eWQP6RSte
{
  "query": {
    "match": {
      "customer_first_name": "Mary"
    }
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET <target>/_explain/<id>
POST <target>/_explain/<id>
```

## URL 参数

你必须指定索引和文档 ID。所有其他 URL 参数都是可选的。

参数 | 类型 | 描述 | 是否必需
:--- | :--- | :--- | :---
`<index>` | 字符串 | 索引的名称。你只能指定单个索引。 | 是
`<_id>` | 字符串 | 附加到文档的唯一标识符。 | 是
`analyzer` | 字符串 | 在查询字符串中使用的分析器。 | 否
`analyze_wildcard` | 布尔值 | 指定是否分析通配符和前缀查询。默认为 false。 | 否
`default_operator` | 字符串 | 指示字符串查询的默认运算符应该是 AND 还是 OR。默认为 OR。 | 否
`df` | 字符串 | 在查询字符串中未提供字段前缀时的默认字段。 | 否
`lenient` | 布尔值 | 指定 OpenSearch 是否应忽略格式化查询失败（例如，查询文本字段的整数）。默认为 false。 | 否
`preference` | 字符串 | 指定从哪个分片检索结果的首选项。可用选项有 `_local`，它告诉操作从本地分配的分片副本检索结果，以及分配给特定分片副本的自定义字符串值。默认情况下，OpenSearch 在随机分片上执行解释操作。 | 否
`q` | 字符串 | Lucene 查询字符串语法中的查询。 | 否
`stored_fields` | 布尔值 | 如果为 true，操作将检索存储在索引中的文档字段，而不是文档的 `_source`。默认为 false。 | 否
`routing` | 字符串 | 用于将操作路由到特定分片的值。 | 否
`_source` | 字符串 | 是否在响应正文中包含 `_source` 字段。默认为 true。 | 否
`_source_excludes` | 字符串 | 在查询响应中排除的源字段的逗号分隔列表。 | 否
`_source_includes` | 字符串 | 在查询响应中包含的源字段的逗号分隔列表。 | 否

## 响应

```json
{
  "_index" : "kibana_sample_data_ecommerce",
  "_id" : "EVz1Q3sBgg5eWQP6RSte",
  "matched" : true,
  "explanation" : {
    "value" : 3.5671005,
    "description" : "weight(customer_first_name:mary in 1) [PerFieldSimilarity], result of:",
    "details" : [
      {
        "value" : 3.5671005,
        "description" : "score(freq=1.0), computed as boost * idf * tf from:",
        "details" : [
          {
            "value" : 2.2,
            "description" : "boost",
            "details" : [ ]
          },
          {
            "value" : 3.4100041,
            "description" : "idf, computed as log(1 + (N - n + 0.5) / (n + 0.5)) from:",
            "details" : [
              {
                "value" : 154,
                "description" : "n, number of documents containing term",
                "details" : [ ]
              },
              {
                "value" : 4675,
                "description" : "N, total number of documents with field",
                "details" : [ ]
              }
            ]
          },
          {
            "value" : 0.47548598,
            "description" : "tf, computed as freq / (freq + k1 * (1 - b + b * dl / avgdl)) from:",
            "details" : [
              {
                "value" : 1.0,
                "description" : "freq, occurrences of term within document",
                "details" : [ ]
              },
              {
                "value" : 1.2,
                "description" : "k1, term saturation parameter",
                "details" : [ ]
              },
              {
                "value" : 0.75,
                "description" : "b, length normalization parameter",
                "details" : [ ]
              },
              {
                "value" : 1.0,
                "description" : "dl, length of field",
                "details" : [ ]
              },
              {
                "value" : 1.1206417,
                "description" : "avgdl, average length of field",
                "details" : [ ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

## 响应正文字段

字段 | 描述
:--- | :---
`matched` | 指示文档是否与查询匹配。
`explanation` | `explanation` 对象有三个属性：`value`、`description` 和 `details`。`value` 显示计算结果，`description` 解释执行了什么类型的计算，`details` 显示执行的任何子计算。
词频 (`tf`) | 术语在给定文档的字段中出现的次数。术语出现次数越多，相关性分数越高。
逆文档频率 (`idf`) | 术语在索引中出现的频率（跨所有文档）。术语出现越频繁，相关性分数越低。
字段规范化因子 (`fieldNorm`) | 字段的长度。OpenSearch 为出现在相对较短字段中的术语分配更高的相关性分数。

`tf`、`idf` 和 `fieldNorm` 值在添加或更新文档时在索引时计算和存储。这些值可能有一些（通常很小的）不准确，因为它们基于从每个分片返回的样本的总和。

各个查询包括计算相关性分数的其他因素，例如术语接近度、模糊度等。
