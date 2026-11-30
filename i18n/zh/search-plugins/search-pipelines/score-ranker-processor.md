---
layout: default
title: 分数排名器
has_children: false
parent: 用户定义的搜索处理器
grand_parent: 搜索管道
nav_order: 117
---

# 分数排名器处理器
**2.19 版本引入**
{: .label .label-purple }

`score-ranker-processor` 是一个基于排名的搜索阶段结果处理器，在搜索执行的查询阶段和获取阶段之间运行。它拦截查询阶段结果，然后使用倒数排名融合（RRF）算法将 [`hybrid` 查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/hybrid/)的查询子句组合成最终排名的搜索结果列表。RRF 根据每个文档在每个查询子句结果中的排名的倒数对其进行评分，然后将这些分数相加，因此各个查询子句的相关性分数永远不需要在可比较的尺度上。有关更多信息，请参阅[倒数排名融合]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/rrf/)。

您还可以通过在[融合模式]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/fusion-mode/)下运行 `hybrid` 查询并将归一化和组合技术都设置为 `rrf` 来使用 RRF 组合查询子句，而无需搜索管道。

## 请求正文字段

下表列出了所有可用的请求字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`combination.technique` | 字符串 | 用于组合分数的技术。有效值为 `rrf`。可选。默认为 `rrf`。
`combination.rank_constant` | 整数 | 在计算倒数分数之前添加到每个文档排名的常量。有效值在 [1, 10000] 范围内。较大的排名常量使分数更均匀，减少了排名靠前结果的影响。较小的排名常量在排名之间创建更大的分数差异，给予排名靠前的项目更多权重。可选。默认为 `60`。
`combination.parameters.weights` | 浮点值数组 | 指定用于每个查询子句的权重。有效值在 [0.0, 1.0] 范围内，表示小数百分比。权重越接近 1.0，给予查询子句的权重就越大。`weights` 数组中的值数量必须等于查询子句的数量。数组中的值之和必须等于 1.0。可选。如果未提供，则所有查询子句给予相同的权重。要为单个请求覆盖这些权重，请在 [`hybrid` 查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/hybrid/#weighting-subqueries)中指定 `weights` 参数。

## 示例

以下请求创建一个包含 `score-ranker-processor` 的搜索管道，该处理器使用 `rrf` 组合技术和默认排名常量 `60`：

```json
PUT /_search/pipeline/rrf-pipeline
{
  "description": "Post processor for hybrid RRF search",
  "phase_results_processors": [
    {
      "score-ranker-processor": {
        "combination": {
          "technique": "rrf"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下请求将 `rank_constant` 设置为 `40` 并对每个查询子句应用自定义权重。查询子句 1 的权重为 0.7，查询子句 2 的权重为 0.3：

```json
PUT /_search/pipeline/rrf-pipeline
{
  "description": "Post processor for hybrid RRF search",
  "phase_results_processors": [
    {
      "score-ranker-processor": {
        "combination": {
          "technique": "rrf",
          "rank_constant": 40,
          "parameters": {
            "weights": [
              0.7,
              0.3
            ]
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

要使用管道，请在包含 `hybrid` 查询的搜索请求中指定它：

```json
GET /my-nlp-index/_search?search_pipeline=rrf-pipeline
{
  "query": {
    "hybrid": {
      "queries": [
        {
          "match": {
            "passage_text": "running shoes"
          }
        },
        {
          "neural": {
            "passage_embedding": {
              "query_text": "running shoes",
              "model_id": "aVeif4oB5Vm0Tdw8zYO2",
              "k": 5
            }
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

## 相关文档

- [倒数排名融合]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/rrf/)
- [混合搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/)
- [归一化处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/normalization-processor/)
