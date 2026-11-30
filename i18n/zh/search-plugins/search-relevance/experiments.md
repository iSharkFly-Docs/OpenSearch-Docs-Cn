---
layout: default
title: 实验
nav_order: 9
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
has_toc: false
---

# 实验

_实验_是一种受控测试，旨在评估搜索引擎或其算法的有效性、相关性或性能。这些实验通常用于评估搜索系统为特定查询提供有用结果的能力。

搜索相关性工作台提供多种类型的实验。有关更多信息，请参阅[可用的搜索结果质量实验]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/using-search-relevance-workbench/#available-search-result-quality-experiments)。

## 创建实验

您可以使用以下 API 创建实验来测试搜索配置。

### 端点

```json
POST _plugins/_search_relevance/experiment
```

### 请求正文字段

下表列出了可用的请求正文字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`name` | 字符串 | 实验的名称。
`description` | 字符串 | 实验的描述。
`type` | 字符串 | 实验类型。有效值为 `PAIRWISE_COMPARISON`、`POINTWISE_EVALUATION` 和 `HYBRID_OPTIMIZER`。
`querySetId` | 字符串 | 要在实验中使用的查询集的 ID。
`searchConfigurationList` | 数组 | 要在实验中使用的搜索配置 ID 列表。
`judgmentList` | 数组 | 用于评估的判断 ID 列表。可选。
`size` | 整数 | 每个查询要检索的结果数量。默认为 `10`。
`isScheduled` | 布尔值 | 实验是否计划定期运行。默认为 `false`。

### 示例请求

```json
POST _plugins/_search_relevance/experiment
{
  "type": "PAIRWISE_COMPARISON",
  "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1",
  "searchConfigurationList": [
    "85f31a87-2833-4d4a-89d2-cc83248f410e",
    "050b8c98-ba63-4c75-89cb-75f379b0d66e"
  ],
  "size": 10
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "experiment_id": "1777a6e8-1dcc-4e23-be4a-9ee27586c0fd",
  "experiment_result": "CREATED"
}
```

## 管理实验

您可以使用以下 API 检索或删除实验。

### 查看实验

您可以使用实验 ID 检索实验。

#### 端点

```json
GET _plugins/_search_relevance/experiments/{experiment_id}
```

### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `experiment_id` | 字符串 | 要检索的实验的 ID。 |

#### 示例请求

```json
GET _plugins/_search_relevance/experiments/b54f791a-3b02-49cb-a06c-46ab650b2ade
```
{% include copy-curl.html %}

#### 示例响应

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
  "took": 1,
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
        "_id": "47cc3861-c37b-43cc-99c4-c1e7c90b4674",
        "_score": 1,
        "_source": {
          "id": "47cc3861-c37b-43cc-99c4-c1e7c90b4674",
          "timestamp": "2026-01-28T18:16:44.548Z",
          "type": "PAIRWISE_COMPARISON",
          "status": "COMPLETED",
          "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1",
          "searchConfigurationList": [
            "85f31a87-2833-4d4a-89d2-cc83248f410e",
            "050b8c98-ba63-4c75-89cb-75f379b0d66e"
          ],
          "judgmentList": [],
          "size": 10,
          "isScheduled": false,
          "scheduledExperimentJobId": null,
          "results": [
            {
              "snapshots": [
                {
                  "searchConfigurationId": "85f31a87-2833-4d4a-89d2-cc83248f410e",
                  "docIds": [
                    "B07K1H1G3M",
                    "B07THVCJK3",
                    "B07FPP6TB5",
                    "B07Q7Z9DJ3",
                    "B07PYPCX21",
                    "B07WLRKCNW",
                    "B01HE1IVNA",
                    "B07ZKDVHFB",
                    "B071D41YC3",
                    "B07B6L2QCF"
                  ]
                },
                {
                  "searchConfigurationId": "050b8c98-ba63-4c75-89cb-75f379b0d66e",
                  "docIds": [
                    "B07ZKDVHFB",
                    "B07FPP6TB5",
                    "B07THVCJK3",
                    "B071D41YC3",
                    "B07JD5RT4D",
                    "B079QHML21",
                    "B07ZZVX1F2",
                    "B07YNLBS7R",
                    "B01N1SSOUC",
                    "B07WLRKCNW"
                  ]
                }
              ],
              "metrics": [
                {
                  "metric": "jaccard",
                  "value": 0.33
                },
                {
                  "metric": "rbo50",
                  "value": 0.14
                },
                {
                  "metric": "rbo90",
                  "value": 0.32
                },
                {
                  "metric": "frequencyWeighted",
                  "value": 0.5
                }
              ],
              "query_text": "tv"
            },
            {
              "snapshots": [
                {
                  "searchConfigurationId": "85f31a87-2833-4d4a-89d2-cc83248f410e",
                  "docIds": [
                    "B07THVCJK3",
                    "B07FPP6TB5",
                    "B07PP4882Q",
                    "B07K1H1G3M",
                    "B091KB3W63",
                    "B07JN28KP3",
                    "B07Q7SGS6Z",
                    "B07SJZ9X6J",
                    "B07VNG9ZLM",
                    "B00DTOAWZ2"
                  ]
                },
                {
                  "searchConfigurationId": "050b8c98-ba63-4c75-89cb-75f379b0d66e",
                  "docIds": [
                    "B07THVCJK3",
                    "B091KB3W63",
                    "B07PP4882Q",
                    "B07RFFJ7YL",
                    "B08HGQ7H8F",
                    "B083BNQYBP",
                    "B07ZKDVHFB",
                    "B07N1CMGQQ",
                    "B07FPP6TB5",
                    "B071D41YC3"
                  ]
                }
              ],
              "metrics": [
                {
                  "metric": "jaccard",
                  "value": 0.25
                },
                {
                  "metric": "rbo50",
                  "value": 0.77
                },
                {
                  "metric": "rbo90",
                  "value": 0.58
                },
                {
                  "metric": "frequencyWeighted",
                  "value": 0.4
                }
              ],
              "query_text": "led tv"
            }
          ]
        }
      }
    ]
  }
}
```

</details>

### 删除实验

您可以使用实验 ID 删除实验。

#### 端点

```json
DELETE _plugins/_search_relevance/experiments/{experiment_id}
```

#### 示例请求

```json
DELETE _plugins/_search_relevance/experiments/47cc3861-c37b-43cc-99c4
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": ".plugins-search-relevance-experiment",
  "_id": "47cc3861-c37b-43cc-99c4-c1e7c90b4674",
  "_version": 3,
  "result": "deleted",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 6,
  "_primary_term": 1
}
```

### 搜索实验

您可以使用查询领域特定语言（DSL）搜索可用的实验。默认情况下，响应中不返回 `results` 数据。要包含 `results` 数据，请在查询中指定 `_source` 字段。

#### 端点

```json
GET _plugins/_search_relevance/experiments/_search
POST _plugins/_search_relevance/experiments/_search
```

#### 示例请求

搜索使用特定查询集的实验以衡量搜索相关性性能：

```json
GET _plugins/_search_relevance/experiments/_search
{
  "query": {
    "term": { "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1" }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": ".plugins-search-relevance-experiment",
        "_id": "47cc3861-c37b-43cc-99c4-c1e7c90b4674",
        "_score": 1,
        "_source": {
          "judgmentList": [],
          "size": 10,
          "scheduledExperimentJobId": null,
          "searchConfigurationList": [
            "85f31a87-2833-4d4a-89d2-cc83248f410e",
            "050b8c98-ba63-4c75-89cb-75f379b0d66e"
          ],
          "isScheduled": false,
          "id": "47cc3861-c37b-43cc-99c4-c1e7c90b4674",
          "type": "PAIRWISE_COMPARISON",
          "timestamp": "2026-01-28T18:16:44.548Z",
          "status": "COMPLETED",
          "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1"
        }
      },
      {
        "_index": ".plugins-search-relevance-experiment",
        "_id": "90e4a31b-3b4a-4b2e-b492-0399358961cc",
        "_score": 1,
        "_source": {
          "judgmentList": [
            "505d00cf-2fce-422b-bb97-2e3a95ce9446"
          ],
          "size": 8,
          "scheduledExperimentJobId": null,
          "searchConfigurationList": [
            "85f31a87-2833-4d4a-89d2-cc83248f410e"
          ],
          "isScheduled": false,
          "id": "90e4a31b-3b4a-4b2e-b492-0399358961cc",
          "type": "POINTWISE_EVALUATION",
          "timestamp": "2026-01-28T18:16:45.696Z",
          "status": "COMPLETED",
          "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1"
        }
      },
      {
        "_index": ".plugins-search-relevance-experiment",
        "_id": "71608f58-4827-4cd3-b6a6-61a527975a23",
        "_score": 1,
        "_source": {
          "judgmentList": [
            "505d00cf-2fce-422b-bb97-2e3a95ce9446"
          ],
          "size": 10,
          "scheduledExperimentJobId": null,
          "searchConfigurationList": [
            "97f5b450-9571-469d-9dbb-347f94d164ba"
          ],
          "isScheduled": false,
          "id": "71608f58-4827-4cd3-b6a6-61a527975a23",
          "type": "HYBRID_OPTIMIZER",
          "timestamp": "2026-01-28T18:17:00.811Z",
          "status": "COMPLETED",
          "querySetId": "f4c35381-407c-45c7-89ec-094b8a4cd5b1"
        }
      }
    ]
  }
}
```
