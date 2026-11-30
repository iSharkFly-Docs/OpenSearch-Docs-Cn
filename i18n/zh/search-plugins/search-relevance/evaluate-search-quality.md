---
layout: default
title: 评估搜索质量
nav_order: 50
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 评估搜索质量

搜索相关性工作台可以运行逐点实验，使用提供的查询和相关性判断来评估搜索配置质量。

有关创建查询集的更多信息，请参阅[查询集]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/query-sets/)。

有关创建搜索配置的更多信息，请参阅[搜索配置]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/)。

有关创建判断的更多信息，请参阅[判断]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/judgments/)。

## 创建逐点实验

逐点实验将您的搜索配置结果与提供的相关性判断进行比较，以评估搜索质量。

### 示例请求

```json
PUT _plugins/_search_relevance/experiments
{
   	"querySetId": "a02cedc2-249d-41de-be3e-662f6f221689",
   	"searchConfigurationList": ["4f90e474-0806-4dd2-a8dd-0fb8a5f836eb"],
    "judgmentList": ["d3d93bb3-2cf4-4da0-8d31-c298427c2756"],
   	"size": 8,
   	"type": "POINTWISE_EVALUATION"
}
```

### 请求正文字段

下表列出了可用的输入参数。

字段 | 数据类型 | 描述
:---  | :--- | :---
`querySetId` | 字符串 | 查询集的 ID。
`searchConfigurationList` | 列表 | 用于比较的搜索配置 ID 列表。
`judgmentList` | 数组[字符串] | 用于评估搜索准确性的判断 ID 列表。
`size` | 整数 | 要在结果中返回的文档数量。
`type` | 字符串 | 要运行的实验类型。有效值为 `PAIRWISE_COMPARISON`、`HYBRID_OPTIMIZER` 或 `POINTWISE_EVALUATION`。根据实验类型，您必须在请求中提供不同的正文字段。`PAIRWISE_COMPARISON` 用于比较两个搜索配置与查询集，在[这里]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/compare-query-sets/)使用。`HYBRID_OPTIMIZER` 用于组合结果，在[这里]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/optimize-hybrid-search/)使用。`POINTWISE_EVALUATION` 用于根据判断评估搜索配置，在[这里]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/evaluate-search-quality/)使用。

### 示例响应

```json
{
  "experiment_id": "d707fa0f-3901-4c8b-8645-9a17e690722b",
  "experiment_result": "CREATED"
}
```

## 管理结果

要检索实验结果，请按照成对实验中[比较查询集]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/compare-query-sets/)使用的相同流程操作。

以下是已完成响应的示例：

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
    "took": 140,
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
        "max_score": 1.0,
        "hits": [
            {
                "_index": ".plugins-search-relevance-experiment",
                "_id": "bb609dc9-e357-42ec-a956-92b43be0a3ab",
                "_score": 1.0,
                "_source": {
                    "id": "bb609dc9-e357-42ec-a956-92b43be0a3ab",
                    "timestamp": "2025-06-13T08:06:46.046Z",
                    "type": "POINTWISE_EVALUATION",
                    "status": "COMPLETED",
                    "querySetId": "a02cedc2-249d-41de-be3e-662f6f221689",
                    "searchConfigurationList": [
                        "4f90e474-0806-4dd2-a8dd-0fb8a5f836eb"
                    ],
                    "judgmentList": [
                        "d3d93bb3-2cf4-4da0-8d31-c298427c2756"
                    ],
                    "size": 8,
                    "results": [
                        {
                            "evaluationId": "10c60fee-11ca-49b0-9e8a-82cb7b2c044b",
                            "searchConfigurationId": "4f90e474-0806-4dd2-a8dd-0fb8a5f836eb",
                            "queryText": "tv"
                        },
                        {
                            "evaluationId": "c03a5feb-8dc2-4f7f-9d31-d99bfb392116",
                            "searchConfigurationId": "4f90e474-0806-4dd2-a8dd-0fb8a5f836eb",
                            "queryText": "led tv"
                        }
                    ]
                }
            }
        ]
    }
}
```

</details>

结果包括每个搜索配置的评估结果 ID。要查看详细结果，请使用此 ID 查询 `search-relevance-evaluation-result` 索引。

以下是详细结果的示例：

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
    "took": 59,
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
        "max_score": 1.0,
        "hits": [
            {
                "_index": "search-relevance-evaluation-result",
                "_id": "10c60fee-11ca-49b0-9e8a-82cb7b2c044b",
                "_score": 1.0,
                "_source": {
                    "id": "10c60fee-11ca-49b0-9e8a-82cb7b2c044b",
                    "timestamp": "2025-06-13T08:06:40.869Z",
                    "searchConfigurationId": "4f90e474-0806-4dd2-a8dd-0fb8a5f836eb",
                    "searchText": "tv",
                    "judgmentIds": [
                        "d3d93bb3-2cf4-4da0-8d31-c298427c2756"
                    ],
                    "documentIds": [
                        "B07Q7VGW4Q",
                        "B00GXD4NWE",
                        "B07VML1CY1",
                        "B07THVCJK3",
                        "B07RKSV7SW",
                        "B010EAW8UK",
                        "B07FPP6TB5",
                        "B073G9ZD33"
                    ],
                    "metrics": [
                        {
                            "metric": "Coverage@8",
                            "value": 0.0
                        },
                        {
                            "metric": "Precision@8",
                            "value": 0.0
                        },
                        {
                            "metric": "MAP@8",
                            "value": 0.0
                        },
                        {
                            "metric": "NDCG@8",
                            "value": 0.0
                        }
                    ]
                }
            }
        ]
    }
}
```

</details>

结果包括原始请求参数以及以下指标值：

- `Coverage@k`：来自判断集的评分文档的比例，计算为有分数的文档数除以文档总数。


- `Precision@k`：在 k 个文档中（或返回文档总数，如果较低）具有非零判断分数的文档比例。

- `MAP@k`：平均精确度均值，计算所有文档的平均精确度。有关更多信息，请参阅[平均精确度](https://en.wikipedia.org/wiki/Evaluation_measures_(information_retrieval)#Average_precision)。

- `NDCG@k`：归一化折扣累积增益，将结果的实际排名与完美排名进行比较，对顶部结果给予更高的权重。这衡量结果排序的质量。

要直观地查看这些结果，请参阅[探索搜索评估结果]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/explore-experiment-results/)。

要计划自动评估，请参阅[监控搜索质量]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/regularly-scheduled-experiments/)。
