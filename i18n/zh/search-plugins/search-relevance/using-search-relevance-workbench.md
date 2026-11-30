---
layout: default
title: 搜索相关性工作台
nav_order: 20
parent: 优化搜索质量
has_children: true
---

# 搜索相关性工作台
**3.1 版本引入**
{: .label .label-purple }

在搜索应用程序中，调优相关性是一项持续的迭代工作，旨在为最终用户提供正确的搜索结果。搜索相关性工作台中的工具帮助搜索相关性工程师和业务用户为应用程序用户创建最佳的搜索体验。它通过不隐藏内部信息来实现这一点，使工程师能够根据需要进行实验和调查细节。

搜索相关性工作台由一个[前端组件](https://github.com/opensearch-project/dashboards-search-relevance)组成，简化了评估搜索质量的过程。
前端使用 [OpenSearch 搜索相关性插件](https://github.com/opensearch-project/search-relevance)作为后端来管理所提供的每个工具的资源。例如，大多数用例涉及创建和使用搜索配置、查询集和判断列表。所有这些资源都由搜索相关性插件创建、更新、删除和维护。当您对相关性改进感到满意时，可以获取实验输出并手动将更改部署到您的搜索应用程序中。

您可以在进行更结构化的实验之前，使用[单查询比较界面]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/compare-search-results/)快速分析单个查询。

## 关键相关性概念

搜索相关性工作台依赖于不同的组件来进行它提供的不同类型的实验：

* [查询集]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/query-sets/)：_查询集_是查询的集合。这些查询用于搜索相关性评估的实验中。
* [搜索配置]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/)：_搜索配置_描述了用于运行实验查询的模式。
* [判断列表]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/judgments/)：_判断_是描述给定查询中特定文档相关性的评分。多个判断被组合成判断列表。
* [实验]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/experiments/)：_实验_是设计用于评估算法有效性的受控测试。提供多种类型的实验。

## 可用的搜索结果质量实验

搜索相关性工作台提供三种类型的实验：

* [搜索结果比较]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/comparing-search-results/)：比较两个搜索配置的结果。
* [搜索质量评估]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/evaluate-search-quality/)：通过根据检索结果和判断列表计算搜索质量指标来评估特定搜索配置的检索质量。
* [混合搜索优化]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/optimize-hybrid-search/)：为您的混合搜索查询确定最佳参数集。

## 创建查询集

要比较搜索配置，请创建一组查询来运行搜索。如果您有访问符合用户行为洞察（UBI）规范的搜索行为数据，可以向 `_plugins/search_relevance/query_sets/create` 端点发送请求。

以下示例请求将手动定义的查询集上传到搜索相关性工作台：


```json
PUT _plugins/_search_relevance/query_sets
{
  "name": "TVs",
  "description": "TV queries",
  "sampling": "manual",
  "querySetQueries": [
    {
      "queryText": "tv"
    },
    {
      "queryText": "led tv"
    }
  ]
}
```
{% include copy-curl.html %}


响应包含您将用于实验的查询集的 `query_set_id`：

```json
{
  "query_set_id": "1856093f-9245-449c-b54d-9aae7650551a",
  "query_set_result": "CREATED"
}
```

## 创建搜索配置

搜索配置指定如何运行查询集的每个查询。要创建搜索配置，您可以向 `_plugins/search_relevance/search_configurations` 端点发送搜索请求。
每个搜索配置都包含一个 `search_configuration_name` 和一个 `query_body`。

### 示例：创建两个搜索配置

对于您的第一个实验，您将探索向 `title` 字段添加权重 `10` 如何影响您的搜索配置。首先，将您当前的搜索配置上传到 OpenSearch：

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "my_production_config",
  "query": "{\"query\":{\"multi_match\":{\"query\":\"%queryText%\",\"fields\":[\"id\",\"title\",\"category\",\"bullets\",\"description\",\"attrs.Brand\",\"attrs.Color\"]}}}",
  "index": "ecommerce"
}
```
{% include copy-curl.html %}

响应包含搜索配置 ID：

```json
{
  "search_configuration_id": "122fbde8-d593-4d71-96d4-cbe3b4977468",
  "search_configuration_result": "CREATED"
}
```

接下来，创建另一个搜索配置并对 `title` 字段应用权重 `10`：

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "title_boost",
  "query": "{\"query\":{\"multi_match\":{\"query\":\"%queryText%\",\"fields\":[\"id\",\"title^10\",\"category\",\"bullets\",\"description\",\"attrs.Brand\",\"attrs.Color\"]}}}",
  "index": "ecommerce"
}
```
{% include copy-curl.html %}

响应包含提升后的搜索配置的 ID，并指示是否创建成功：

```json
{
  "search_configuration_id": "0d687614-df5b-4b6b-8110-9d8c6d407963",
  "search_configuration_result": "CREATED"
}
```

## 运行搜索结果列表比较实验

要运行您的第一个实验，您需要一个查询集和两个搜索配置（以及相应的索引）。通过比较搜索结果，您可以衡量修改搜索配置如何影响搜索结果。要创建实验，请向 `_plugins/search_relevance/experiments` 端点发送请求：


```json
PUT _plugins/_search_relevance/experiments
{
 "querySetId": "1856093f-9245-449c-b54d-9aae7650551a",
 "searchConfigurationList": ["122fbde8-d593-4d71-96d4-cbe3b4977468", "0d687614-df5b-4b6b-8110-9d8c6d407963"],
 "size": 10,
 "type": "PAIRWISE_COMPARISON"
}
```
{% include copy-curl.html %}

响应包含实验 ID：

```json
{
  "experiment_id": "dbae9786-6ea0-413d-a500-a14ef69ef7e1",
  "experiment_result": "CREATED"
}
```

要检索实验结果，请使用返回的 `experiment_id`：

```json
GET _plugins/_search_relevance/experiments/dbae9786-6ea0-413d-a500-a14ef69ef7e1
```
{% include copy-curl.html %}

响应提供详细的实验结果：

<details open markdown="block">
  <summary>
    响应
  </summary>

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": ".plugins-search-relevance-experiment",
        "_id": "dbae9786-6ea0-413d-a500-a14ef69ef7e1",
        "_score": 1,
        "_source": {
          "id": "dbae9786-6ea0-413d-a500-a14ef69ef7e1",
          "timestamp": "2025-06-14T14:02:17.347Z",
          "type": "PAIRWISE_COMPARISON",
          "status": "COMPLETED",
          "querySetId": "1856093f-9245-449c-b54d-9aae7650551a",
          "searchConfigurationList": [
            "122fbde8-d593-4d71-96d4-cbe3b4977468",
            "0d687614-df5b-4b6b-8110-9d8c6d407963"
          ],
          "judgmentList": [],
          "size": 10,
          "results": [
            {
              "snapshots": [
                {
                  "searchConfigurationId": "0d687614-df5b-4b6b-8110-9d8c6d407963",
                  "docIds": [
                    "B01M1D0KL1",
                    "B07YSMD3Z9",
                    "B07V4CY9GZ",
                    "B074KFP426",
                    "B07S8XNWWF",
                    "B07XBJR7GY",
                    "B075FDWSHT",
                    "B01N2Z17MS",
                    "B07F1T4JFB",
                    "B07S658ZLH"
                  ]
                },
                {
                  "searchConfigurationId": "122fbde8-d593-4d71-96d4-cbe3b4977468",
                  "docIds": [
                    "B07Q45SP9P",
                    "B074KFP426",
                    "B07JKVKZX8",
                    "B07THVCJK3",
                    "B0874XJYW8",
                    "B08LVPWQQP",
                    "B07V4CY9GZ",
                    "B07X3BS3DF",
                    "B074PDYLCZ",
                    "B08CD9MKLZ"
                  ]
                }
              ],
              "queryText": "led tv",
              "metrics": [
                {
                  "metric": "jaccard",
                  "value": 0.11
                },
                {
                  "metric": "rbo50",
                  "value": 0.03
                },
                {
                  "metric": "rbo90",
                  "value": 0.13
                },
                {
                  "metric": "frequencyWeighted",
                  "value": 0.2
                }
              ]
            },
            {
              "snapshots": [
                {
                  "searchConfigurationId": "0d687614-df5b-4b6b-8110-9d8c6d407963",
                  "docIds": [
                    "B07X3S9RTZ",
                    "B07WVZFKLQ",
                    "B00GXD4NWE",
                    "B07ZKCV5K5",
                    "B07ZKDVHFB",
                    "B086VKT9R8",
                    "B08XLM8YK1",
                    "B07FPP6TB5",
                    "B07N1TMNHB",
                    "B09CDHM8W7"
                  ]
                },
                {
                  "searchConfigurationId": "122fbde8-d593-4d71-96d4-cbe3b4977468",
                  "docIds": [
                    "B07Q7VGW4Q",
                    "B00GXD4NWE",
                    "B07VML1CY1",
                    "B07THVCJK3",
                    "B07RKSV7SW",
                    "B010EAW8UK",
                    "B07FPP6TB5",
                    "B073G9ZD33",
                    "B07VXRXRJX",
                    "B07Q45SP9P"
                  ]
                }
              ],
              "queryText": "tv",
              "metrics": [
                {
                  "metric": "jaccard",
                  "value": 0.11
                },
                {
                  "metric": "rbo50",
                  "value": 0.07
                },
                {
                  "metric": "rbo90",
                  "value": 0.16
                },
                {
                  "metric": "frequencyWeighted",
                  "value": 0.2
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```

</details>

## 在 OpenSearch Dashboards 中使用搜索相关性工作台

您可以在 OpenSearch Dashboards 中创建所有搜索相关性工作台组件并可视化实验结果。
在此示例中，您将创建相同的实验并查看其结果。

在左侧导航窗格中，选择 **OpenSearch Plugins** > **Search Relevance**，然后选择 **Query Set Comparison**，如下图所示。

![选择查询集比较实验]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/select_query_set_comparison.png)

选择您创建的查询集（`TVs`）和搜索配置（`my_production_config`、`title_boost`），然后选择 **Start Evaluation**，如下图所示。

![定义查询集比较实验]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/query_set_comparison_experiment_definition.png)

您将自动跳转到实验概览表，如下图所示。

![实验概览表]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_table_overview.png)

要查看结果，请选择最顶部（最近的）实验。实验视图页面显示三个元素：
1. 实验参数。
2. 实验产生的聚合指标，如下图所示。
![比较实验的聚合指标]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/aggregate_metrics_comparison_experiment.png)
3. 每个查询的单独指标。

要直观评估两个结果集之间的差异，请选择一个查询事件。
