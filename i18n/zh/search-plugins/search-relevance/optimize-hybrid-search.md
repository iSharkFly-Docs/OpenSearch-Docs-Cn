---
layout: default
title: 优化混合搜索
nav_order: 60
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 优化混合搜索

在 OpenSearch 中使用混合搜索的一个关键挑战是有效地组合词法搜索和基于向量的搜索的结果。OpenSearch 提供了不同的技术和各种参数，您可以通过实验找到最适合您应用程序的设置。然而，什么效果最好在很大程度上取决于您的数据、用户行为和应用领域——没有一刀切的解决方案。

搜索相关性工作台帮助您系统地找到满足您需求的理想参数集。

## 要求

在内部，优化混合搜索涉及运行多个搜索质量评估实验。对于这些实验，您需要查询集、判断和搜索配置。
搜索相关性工作台支持恰好两个查询子句的混合搜索优化。虽然混合搜索通常结合向量和词法查询，但您可以使用两个词法查询子句运行混合搜索优化：

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "hybrid_query_lexical",
  "query": "{\"query\":{\"hybrid\":{\"queries\":[{\"match\":{\"title\":\"%queryText%\"}},{\"match\":{\"category\":\"%queryText%\"}}]}}}",
  "index": "ecommerce"
}
```
{% include copy-curl.html %}

混合搜索优化在结合词法搜索和基于向量的搜索结果时最有价值。为获得最佳结果，请配置具有两个子句的混合搜索查询：一个文本查询子句和一个神经查询子句。您不需要配置搜索管道来组合结果，因为混合搜索优化过程会自动处理此操作。以下是适合混合搜索优化的搜索配置示例：

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "hybrid_query_text",
  "query": "{\"query\":{\"hybrid\":{\"queries\":[{\"multi_match\":{\"query\":\"%queryText%\",\"fields\":[\"id\",\"title\",\"category\",\"bullets\",\"description\",\"attrs.Brand\\\",\"attrs.Color\"]}},{\"neural\":{\"title_embedding\":{\"query_text\":\"%queryText%\",\"k\":100,\"model_id\":\"lRFFb5cBHkapxdNcFFkP\"}}}]}},\"size\":10}",
  "index": "ecommerce"
}
```
{% include copy-curl.html %}

`query` 中指定的模型 ID 必须是在 OpenSearch 中部署的模型的有效模型 ID。目标索引必须包含存储嵌入的字段（在此示例中为 `title_embedding`）。

有关端到端示例，请参阅 [`search-relevance` 仓库](https://github.com/opensearch-project/search-relevance)。

## 运行混合搜索优化实验

您可以通过调用搜索相关性工作台 `experiments` 端点来创建混合搜索优化实验。

### 端点

```json
PUT _plugins/_search_relevance/experiments
```

### 示例请求

```json
PUT _plugins/_search_relevance/experiments
{
  "querySetId": "b16a6a2b-ed6e-49af-bb2b-fc739dcf24e6",
  "searchConfigurationList": ["508a8812-27c9-45fc-999a-05f859f9b210"],
  "judgmentList": ["1b944d40-e95a-43f6-9e92-9ce00f70de79"],
  "size": 10,
  "type": "HYBRID_OPTIMIZER"
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "experiment_id": "0f4eff05-fd14-4e85-ab5e-e8e484cdac73",
  "experiment_result": "CREATED"
}
```

## 实验过程

混合搜索优化实验针对查询集中的每个查询评估以下参数变体的所有组合，并根据判断列表对结果进行评分：

- 基于分数的变体：
  - 归一化技术：`l2`、`min_max` 和 `z_score`。由于[归一化处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/normalization-processor/#request-body-fields)的限制，`z_score` 技术只能与 `arithmetic_mean` 组合。
  - 组合技术：`arithmetic_mean`、`harmonic_mean` 和 `geometric_mean`。
  - 词法和向量搜索权重范围从 `0.0` 到 `1.0`，以 `0.1` 为增量。

- 基于排名的变体：
  - `rrf`（[倒数排名融合（RRF）]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/score-ranker-processor/)）组合技术，使用 `rank_constant` 值 `1`、`5`、`10`、`20` 和 `60` 进行评估。RRF 变体在所有子查询中使用相等权重。

## 评估结果

每次评估的结果都被存储。您可以在 OpenSearch Dashboards 中通过在过去实验概览中选择相应的实验来查看结果，如下图所示。

![比较搜索结果]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_overview_hybrid_search_optimization.png)

显示所有执行的查询及其计算的搜索指标，如下图所示。

![比较搜索结果]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/hybrid_search_optimization_query_overview.png)

要查看查询变体，请选择其中一个查询，如下图所示。

![比较搜索结果]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/hybrid_search_optimization_variant_parameters.png)

您还可以使用以下 SQL 搜索语句检索此信息，并提供您的 `experimentId`：

```json
POST _plugins/_sql
{
  "query": "SELECT ev.parameters.normalization, ev.parameters.combination, ev.parameters.weights, ev.results.evaluationResultId, ev.experimentId, er.id, er.metrics, er.searchText FROM search-relevance-experiment-variant ev JOIN search-relevance-evaluation-result er ON ev.results.evaluationResultId = er.id WHERE ev.experimentId = '814e2378-901c-4273-9873-9b758a33089d'"
}
```
{% include copy-curl.html %}

要直观地查看这些结果，请参阅[探索搜索评估结果]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/explore-experiment-results/)。
