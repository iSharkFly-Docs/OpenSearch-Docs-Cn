---
layout: default
title: 混合分数解释
nav_order: 15
has_children: false
parent: 用户定义的搜索处理器
grand_parent: 搜索管道
---

# 混合分数解释处理器
**2.19 版本引入**
{: .label .label-purple }

`hybrid_score_explanation` 响应处理器将归一化和组合结果添加到返回的搜索响应中。您可以将其用作调试工具来了解分数归一化过程。有关更多信息，请参阅[混合查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/hybrid/)。

要将 `explain` 参数与通过搜索管道运行的混合查询一起使用，您必须在该管道中配置 `hybrid_score_explanation` 响应处理器。
{: .important}

在[融合模式]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/fusion-mode/)下运行的混合查询不需要此处理器。在融合模式下，`explain` 描述归一化和组合，而无需搜索管道，使用与本页显示的相同描述。
{: .note}

## 请求正文字段

下表列出了所有请求字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`tag` | 字符串 | 处理器的标识符。可选。
`description` | 字符串 | 处理器的描述。可选。
`ignore_failure` | 布尔值 | 如果为 `true`，则 OpenSearch [忽略此处理器的任何失败]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/creating-search-pipeline/#ignoring-processor-failures)并继续运行搜索管道中的其余处理器。可选。默认为 `false`。

## 示例

以下示例演示如何使用带有 `hybrid_score_explanation` 处理器的搜索管道。

有关完整示例，请参阅[语义和混合搜索入门]({{site.url}}{{site.baseurl}}/ml-commons-plugin/semantic-search#tutorial)。

### 创建搜索管道

以下请求创建一个包含 `normalization-processor` 和 `hybrid_score_explanation` 处理器的搜索管道：

```json
PUT /_search/pipeline/nlp-search-pipeline
{
  "description": "Post processor for hybrid search",
  "phase_results_processors": [
    {
      "normalization-processor": {
        "normalization": {
          "technique": "min_max"
        },
        "combination": {
          "technique": "arithmetic_mean"
        }
      }
    }
  ],
  "response_processors": [
    {
        "hybrid_score_explanation": {}
    }
  ]
}
```
{% include copy-curl.html %}

### 使用搜索管道

要查看解释信息，请在搜索请求中指定 `explain=true`：

```json
GET /my-nlp-index/_search?search_pipeline=nlp-search-pipeline&explain=true
{
  "_source": {
    "exclude": [
      "passage_embedding"
    ]
  },
  "query": {
    "hybrid": {
      "queries": [
        {
          "match": {
            "text": {
              "query": "horse"
            }
          }
        },
        {
          "neural": {
            "passage_embedding": {
              "query_text": "wild west",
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

#### 示例响应

```json
{
    "took": 54,
    "timed_out": false,
    "_shards": {
        "total": 2,
        "successful": 2,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 5,
            "relation": "eq"
        },
        "max_score": 0.9251075,
        "hits": [
            {
                "_shard": "[my-nlp-index][0]",
                "_node": "IsuzeVYdSqKUfy0qfqil2w",
                "_index": "my-nlp-index",
                "_id": "5",
                "_score": 0.9251075,
                "_source": {
                    "text": "A rodeo cowboy , wearing a cowboy hat , is being thrown off of a wild white horse .",
                    "id": "2691147709.jpg"
                },
                "_explanation": {
                    "value": 0.9251075,
                    "description": "arithmetic_mean combination of:",
                    "details": [
                        {
                            "value": 1.0,
                            "description": "min_max normalization of:",
                            "details": [
                                {
                                    "value": 1.2336599,
                                    "description": "weight(text:horse in 0) [PerFieldSimilarity], result of:",
                                    "details": [
                                        {
                                            "value": 1.2336599,
                                            "description": "score(freq=1.0), computed as boost * idf * tf from:",
                                            "details": [
                                                {
                                                    "value": 2.2,
                                                    "description": "boost",
                                                    "details": []
                                                },
                                                {
                                                    "value": 1.2039728,
                                                    "description": "idf, computed as log(1 + (N - n + 0.5) / (n + 0.5)) from:",
                                                    "details": [
                                                        {
                                                            "value": 1,
                                                            "description": "n, number of documents containing term",
                                                            "details": []
                                                        },
                                                        {
                                                            "value": 4,
                                                            "description": "N, total number of documents with field",
                                                            "details": []
                                                        }
                                                    ]
                                                },
                                                {
                                                    "value": 0.46575344,
                                                    "description": "tf, computed as freq / (freq + k1 * (1 - b + b * dl / avgdl)) from:",
                                                    "details": [
                                                        {
                                                            "value": 1.0,
                                                            "description": "freq, occurrences of term within document",
                                                            "details": []
                                                        },
                                                        {
                                                            "value": 1.2,
                                                            "description": "k1, term saturation parameter",
                                                            "details": []
                                                        },
                                                        {
                                                            "value": 0.75,
                                                            "description": "b, length normalization parameter",
                                                            "details": []
                                                        },
                                                        {
                                                            "value": 16.0,
                                                            "description": "dl, length of field",
                                                            "details": []
                                                        },
                                                        {
                                                            "value": 17.0,
                                                            "description": "avgdl, average length of field",
                                                            "details": []
                                                        }
                                                    ]
                                                }
                                            ]
                                        }
                                    ]
                                }
                            ]
                        },
                        {
                            "value": 0.8503647,
                            "description": "min_max normalization of:",
                            "details": [
                                {
                                    "value": 0.015177966,
                                    "description": "within top 5",
                                    "details": []
                                }
                            ]
                        }
                    ]
                }
...
```

有关设置混合搜索的更多信息，请参阅[混合搜索]({{site.url}}{{site.baseurl}}/search-plugins/hybrid-search/)。
