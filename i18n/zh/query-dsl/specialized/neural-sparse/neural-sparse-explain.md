---
layout: default
title: Neural sparse ANN 解释
parent: Neural sparse
grand_parent: AI 和向量搜索查询
nav_order: 10
---

# Neural sparse ANN 查询解释
**3.5 版本引入**
{: .label .label-purple }

您可以提供 `explain` 参数来了解 neural sparse 近似最近邻 (ANN) 查询中分数的计算方式。启用后，它会为每个搜索结果提供有关评分过程的详细信息，包括查询词元剪枝、量化点积计算、量化重新缩放和过滤器应用。这种全面的洞察使理解和优化 neural sparse ANN 查询结果变得更加容易。有关 `explain` 的更多信息，请参阅 [Explain API]({{site.url}}{{site.baseurl}}/api-reference/explain/)。

`explain` 在资源和时间方面都是昂贵的操作。对于生产集群，我们建议仅在故障排除时谨慎使用它。
{: .warning }

本页面上的示例和字段描述描述了 Lucene 引擎的解释输出，这是 `sparse_vector` 字段的默认引擎。原生引擎的解释报告查询词元剪枝和精确点积分数，不包括量化重新缩放组件。两种引擎都使用 `quantization_ceiling_ingest` 和 `quantization_ceiling_search` 映射参数将词元权重量化为 8 位，因此这两个参数对任一引擎都有意义。引擎仅在解释分解方面有所不同。有关引擎的更多信息，请参阅 [Engines]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/#engines)。

解释仅对包含至少 `approximate_threshold` 个文档（默认为 `1000000`）的分段包含本页描述的 neural sparse ANN 组件。对较小分段的查询返回标准的 `rank_features` 解释。有关更多信息，请参阅 [Hybrid indexing]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/#hybrid-indexing)。
{: .note}

在运行 neural sparse ANN 查询时，可以使用以下语法在 URL 中提供 `explain` 参数：

```json
GET {index}/_search?explain=true
POST {index}/_search?explain=true
```

`explain` 参数适用于以下类型的 neural sparse ANN 搜索：

- 基本 neural sparse ANN 搜索
- 带有过滤器的 neural sparse ANN 搜索

您可以将 `explain` 参数作为查询参数提供：

```json
GET my-sparse-index/_search?explain=true
{
  "query": {
    "neural_sparse": {
      "sparse_embedding": {
        "query_tokens": {
          "7001": 6.25,
          "3509": 5.57
        },
        "method_parameters": {
          "k": 5,
          "top_n": 6
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

或者，您可以在请求正文中提供 `explain` 参数：

```json
GET my-sparse-index/_search
{
  "query": {
    "neural_sparse": {
      "sparse_embedding": {
        "query_tokens": {
          "7001": 6.25,
          "3509": 5.57
        },
        "method_parameters": {
          "k": 5,
          "top_n": 3
        }
      }
    }
  },
  "explain": true
}
```
{% include copy-curl.html %}

## 示例：基本 neural sparse ANN 搜索

```json
GET my-sparse-index/_search?explain=true
{
  "query": {
    "neural_sparse": {
      "sparse_embedding": {
        "query_tokens": {
          "13723": 0.75,
          "9266": 0.61,
          "2078": 0.35,
          "2365": 0.41
        },
        "method_parameters": {
          "k": 10,
          "top_n": 6
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

<details markdown="block">
  <summary>
    示例响应
  </summary>
  {: .text-delta}

```json
{
  "took": 15,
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
    "max_score": 16.059792,
    "hits": [
      {
        "_shard": "[my-sparse-index][0]",
        "_node": "iId6ipt-SCWA-7vHLh981Q",
        "_index": "my-sparse-index",
        "_id": "1",
        "_score": 16.059792,
        "_source": {
          "sparse_embedding": {
            "13723": 3.16,
            "9266": 2.85,
            "2078": 1.09,
            "2365": 0.22
          }
        },
        "_explanation": {
          "value": 16.059792,
          "description": "sparse_ann score for doc 94830 in field 'sparse_embedding'",
          "details": [
            {
              "value": 6,
              "description": "query token pruning: kept top 6 of 33 tokens",
              "details": []
            },
            {
              "value": 21756,
              "description": "raw dot product score (quantized): 21756",
              "details": [
                {
                  "value": 9494,
                  "description": "token '13723' contribution: query_weight=47 * doc_weight=202",
                  "details": []
                },
                {
                  "value": 7098,
                  "description": "token '9266' contribution: query_weight=39 * doc_weight=182",
                  "details": []
                },
                {
                  "value": 1540,
                  "description": "token '2078' contribution: query_weight=22 * doc_weight=70",
                  "details": []
                },
                {
                  "value": 364,
                  "description": "token '2365' contribution: query_weight=26 * doc_weight=14",
                  "details": []
                }
              ]
            },
            {
              "value": 0.0007381776,
              "description": "quantization rescaling: 1.0000 * 3.00 * 16.00 / 255 / 255 = 0.000738",
              "details": [
                {
                  "value": 1,
                  "description": "original boost: 1.0000",
                  "details": []
                },
                {
                  "value": 3,
                  "description": "ceiling_ingest (quantization parameter): 3.00",
                  "details": []
                },
                {
                  "value": 16,
                  "description": "ceiling_search (quantization parameter): 16.00",
                  "details": []
                },
                {
                  "value": 255,
                  "description": "MAX_UNSIGNED_BYTE_VALUE: 255",
                  "details": []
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

## 示例：带有过滤器的 neural sparse ANN 搜索

```json
GET hotels-index/_search?explain=true
{
  "query": {
    "neural_sparse": {
      "name_embedding": {
        "query_tokens": {
          "7001": 6.25,
          "3509": 5.57
        },
        "method_parameters": {
          "k": 5,
          "filter": {
            "range": {
              "rating": {
                "gte": 8,
                "lte": 10
              }
            }
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

<details markdown="block">
  <summary>
    示例响应
  </summary>
  {: .text-delta}

```json
{
  "took": 8,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 4,
      "relation": "eq"
    },
    "max_score": 70.55404,
    "hits": [
      {
        "_shard": "[hotels-index][0]",
        "_node": "iId6ipt-SCWA-7vHLh981Q",
        "_index": "hotels-index",
        "_id": "8",
        "_score": 70.55404,
        "_source": {
          "parking": true,
          "name": "Crystal Beach Resort",
          "rating": 9,
          "name_embedding": {
            "3509": 5.5722017,
            "6121": 6.5081306,
            "7001": 6.25483
          }
        },
        "_explanation": {
          "value": 70.55404,
          "description": "sparse_ann score for doc 7 in field 'name_embedding'",
          "details": [
            {
              "value": 2,
              "description": "query token pruning: kept all 2 tokens (no pruning occurred)",
              "details": []
            },
            {
              "value": 17921,
              "description": "raw dot product score (quantized): 17921",
              "details": [
                {
                  "value": 10000,
                  "description": "token '7001' contribution: query_weight=100 * doc_weight=100",
                  "details": []
                },
                {
                  "value": 7921,
                  "description": "token '3509' contribution: query_weight=89 * doc_weight=89",
                  "details": []
                }
              ]
            },
            {
              "value": 0.003936948,
              "description": "quantization rescaling: 1.0000 * 16.00 * 16.00 / 255 / 255 = 0.003937",
              "details": [
                {
                  "value": 1,
                  "description": "original boost: 1.0000",
                  "details": []
                },
                {
                  "value": 16,
                  "description": "ceiling_ingest (quantization parameter): 16.00",
                  "details": []
                },
                {
                  "value": 16,
                  "description": "ceiling_search (quantization parameter): 16.00",
                  "details": []
                },
                {
                  "value": 255,
                  "description": "MAX_UNSIGNED_BYTE_VALUE: 255",
                  "details": []
                }
              ]
            },
            {
              "value": 1,
              "description": "document passed filter with exact search mode (filter matched 4 documents <= k=5, all filtered documents scored exactly)",
              "details": [
                {
                  "value": 1,
                  "description": "filter criteria: +ApproximateScoreQuery(originalQuery=IndexOrDocValuesQuery(indexQuery=rating:[8 TO 10], dvQuery=rating:[8 TO 10]), approximationQuery=Approximate(rating:[8 TO 10]))",
                  "details": []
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

## 响应正文字段

下表描述了解释响应中的字段。

字段 | 描述
:--- | :---
`explanation` | `explanation` 对象包含以下字段：<br> - `value`：包含计算结果。<br> - `description`：解释执行了什么类型的计算。<br> - `details`：显示执行的任何子计算。

### 解释组件

解释中的 `details` 数组根据 neural sparse ANN 评分过程包含以下组件。

组件 | 描述
:--- | :---
查询词元剪枝 | 显示根据 `top_n` 参数剪枝后保留的查询词元数量。如果未发生剪枝，则表示保留了所有词元。
原始点积分数 | 重新缩放前的量化点积分数。包含嵌套详细信息，显示每个词元的贡献为 `query_weight * doc_weight`。
量化重新缩放 |（仅限 Lucene 引擎）解释如何使用公式 `boost * ceiling_ingest * ceiling_search / 255 / 255` 将原始量化分数转换为最终浮点分数。包含计算中使用的每个参数的详细信息。
过滤器解释 |（应用过滤器时）显示过滤条件和搜索模式。指示当过滤文档数量少于或等于 `k` 时是否使用了精确搜索模式。

### 量化参数

Neural sparse ANN 搜索使用无符号字节量化来减少内存使用并提高搜索性能。Lucene 引擎的量化重新缩放部分包含以下参数。原生引擎应用相同的量化但报告精确点积分数，因此此部分不会出现在其解释中。

参数 | 描述
:--- | :---
`original boost` | 应用于查询的提升值。默认值为 1.0。
`ceiling_ingest` | 文档摄取期间使用的量化上限参数。
`ceiling_search` | 搜索期间使用的量化上限参数。
`MAX_UNSIGNED_BYTE_VALUE` | 无符号字节量化的最大值 (255)。

在摄取期间，浮点词元权重通过将每个权重除以 `ceiling_ingest` 并缩放到字节范围来转换为无符号字节 (0-255)。类似地，在搜索期间，查询词元权重使用 `ceiling_search` 进行量化。原始点积使用这些量化字节值计算。为了恢复近似原始分数，使用公式 `final_score = raw_quantized_score * boost * ceiling_ingest * ceiling_search / 255 / 255` 进行重新缩放。上限参数确定可以表示而不会被裁剪的最大权重值——超过上限的权重被限制为 255。

## 后续步骤

- 有关 neural sparse ANN 搜索的更多信息，请参阅 [Neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/)。
- 有关 Explain API 的更多信息，请参阅 [Explain API]({{site.url}}{{site.baseurl}}/api-reference/explain/)。
- 有关 neural sparse ANN 搜索中过滤的信息，请参阅 [Filtering in neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/filter-search-knn/filtering-in-sparse-search/)。
