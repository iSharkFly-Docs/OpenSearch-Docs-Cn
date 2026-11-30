---
layout: default
title: k-NN
parent: AI 和向量搜索查询
has_children: true
nav_order: 15
redirect_from:
  - /query-dsl/specialized/k-nn/
---

# k-NN 查询

使用 `knn` 查询对向量字段运行最近邻搜索。

## 传输协议

k-NN 查询可以使用两种传输协议执行：

- **HTTP/REST API**：本节中记录的标准方法。
- **gRPC API**（3.2 版本正式发布）：使用 [k-NN (gRPC) API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/knn/) 的高性能二进制协议。

对于高吞吐量向量搜索应用，考虑使用 gRPC k-NN API，它与基于 HTTP 的查询相比提供更低的延迟和更高的吞吐量。

## 请求正文字段

在 `knn` 查询中提供向量字段，并在向量字段对象中指定其他请求字段：

```json
"knn": {
  "<vector_field>": {
    "vector": [<vector_values>],
    "k": <k_value>,
    ...
  }
}
```

顶级 `vector_field` 指定要对其运行搜索查询的向量字段。下表列出了所有支持的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`vector` | Array of floats or bytes | 必需 | 用于向量搜索的查询向量。向量元素的数据类型必须与搜索的 [`knn_vector` 字段]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-vector/)中索引的向量数据类型匹配。
`k` | Integer | 可选 | 要返回的最近邻数量。有效值在 [1, 10,000] 范围内。如果未指定 `max_distance` 或 `min_score`，则为必需。
`max_distance` | Float | 可选 | 搜索结果的最大距离阈值。只能指定 `k`、`max_distance` 或 `min_score` 中的一个。有关更多信息，请参阅 [Radial search]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/radial-search-knn/)。
`min_score` | Float | 可选 | 搜索结果的最小分数阈值。只能指定 `k`、`max_distance` 或 `min_score` 中的一个。有关更多信息，请参阅 [Radial search]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/radial-search-knn/)。
`filter` | Object | 可选 | 应用于 k-NN 搜索的过滤器。有关更多信息，请参阅 [Vector search with filters]({{site.url}}{{site.baseurl}}/vector-search/filter-search-knn/)。**重要**：过滤器只能与 `faiss` 或 `lucene` 引擎一起使用。
`method_parameters` | Object | 可选 | 用于微调搜索的附加参数：<br>- `ef_search`（Integer）：要检查的向量数量（用于 `hnsw` 方法）<br>- `nprobes`（Integer）：要检查的桶数量（用于 `ivf` 方法）。有关更多信息，请参阅[在查询中指定方法参数](#在查询中指定方法参数)。
`rescore` | Object or Boolean | 可选 | 用于配置重新评分功能的参数：<br>- `oversample_factor`（Float）：控制在重新评分之前检索多少候选向量。有效值在 `[1.0, 100.0]` 范围内。对于 `in_memory` 模式的字段，默认值为 `false`（不重新评分），对于 `on_disk` 模式的字段启用（使用动态值）。在 `on_disk` 模式下，默认的 `oversample_factor` 由 `compression_level` 确定。有关更多信息，请参阅[压缩级别表]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-memory-optimized/#rescoring-quantized-results-to-full-precision)。要显式启用默认 `oversample_factor` 为 `1.0` 的重新评分，请将 `rescore` 设置为 `true`。有关更多信息，请参阅[重新评分结果](#重新评分结果)。
`expand_nested_docs` | Boolean | 可选 | 当为 `true` 时，检索每个父文档中所有嵌套字段文档的分数。与嵌套查询一起使用。有关更多信息，请参阅 [Vector search with nested fields]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/nested-search-knn/)。

## 示例请求

```json
GET /my-vector-index/_search
{
  "query": {
    "knn": {
      "my_vector": {
        "vector": [1.5, 2.5],
        "k": 3
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例请求：嵌套字段

```json
GET /my-vector-index/_search
{
  "_source": false,
  "query": {
    "nested": {
      "path": "nested_field",
      "query": {
        "knn": {
          "nested_field.my_vector": {
            "vector": [1,1,1],
            "k": 2,
            "expand_nested_docs": true
          }
        }
      },
      "inner_hits": {
        "_source": false,
        "fields":["nested_field.color"]
      },
      "score_mode": "max"
    }
  }
}
```
{% include copy-curl.html %}

## 示例请求：使用 max_distance 的径向搜索

以下示例展示了使用 `max_distance` 执行的径向搜索：

```json
GET /my-vector-index/_search
{
    "query": {
        "knn": {
            "my_vector": {
                "vector": [
                    7.1,
                    8.3
                ],
                "max_distance": 2
            }
        }
    }
}
```
{% include copy-curl.html %}


## 示例请求：使用 min_score 的径向搜索

以下示例展示了使用 `min_score` 执行的径向搜索：

```json
GET /my-vector-index/_search
{
  "query": {
    "knn": {
      "my_vector": {
        "vector": [7.1, 8.3],
        "min_score": 0.95
      }
    }
  }
}
```
{% include copy-curl.html %}

## 在查询中指定方法参数

您可以在搜索请求中提供 `method_parameters`：

```json
GET /my-vector-index/_search
{
  "size": 2,
  "query": {
    "knn": {
      "target-field": {
        "vector": [2, 3, 5, 6],
        "k": 2,
        "method_parameters" : {
          "ef_search": 100
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

这些参数取决于用于创建索引的引擎和方法组合。以下部分提供有关支持的 `method_parameters` 的信息。

### ef_search

在搜索使用 `hnsw` 方法创建的索引时，可以提供 `ef_search` 参数。`ef_search` 参数指定要检查的向量数量，以找到前 k 个最近邻。较高的 `ef_search` 值会提高召回率，但会增加搜索延迟。该值必须为正数。

下表提供了支持引擎的 `ef_search` 参数信息。

引擎 | 径向查询支持 | 注释
:--- | :--- | :---
`nmslib`（已弃用） | 否 | 如果查询中存在 `ef_search`，它会覆盖 `index.knn.algo_param.ef_search` 索引设置。
`faiss` | 是 | 如果查询中存在 `ef_search`，它会覆盖 `index.knn.algo_param.ef_search` 索引设置。
`lucene` | 否 | 创建搜索查询时，必须指定 `k`。如果同时提供 `k` 和 `ef_search`，则将较大的值传递给引擎。如果 `ef_search` 大于 `k`，可以提供 `size` 参数将最终结果数量限制为 `k`。

<!-- vale off -->
### nprobes
<!-- vale on -->

在搜索使用 `ivf` 方法创建的索引时，可以提供 `nprobes` 参数。`nprobes` 参数指定要检查的桶数量，以找到前 k 个最近邻。较高的 `nprobes` 值会提高召回率，但会增加搜索延迟。该值必须为正数。

下表提供了支持引擎的 `nprobes` 参数信息。

引擎 | 注释
:--- | :---
`faiss` | 如果查询中存在 `nprobes`，它会覆盖创建索引时提供的值。

## 重新评分结果

您可以通过提供 `ef_search` 和 `oversample_factor` 参数来微调搜索。

`oversample_factor` 参数控制搜索在对候选向量进行排名之前过采样的倍数。使用较高的过采样因子意味着在排名之前会考虑更多候选项，从而提高准确性，但也会增加搜索时间。在选择 `oversample_factor` 值时，请考虑准确性和效率之间的权衡。例如，将 `oversample_factor` 设置为 `2.0` 将使排名阶段考虑的候选项数量加倍，这可能有助于获得更好的结果。

以下请求指定了 `ef_search` 和 `oversample_factor` 参数：

```json
GET /my-vector-index/_search
{
  "size": 2,
  "query": {
    "knn": {
      "my_vector_field": {
        "vector": [1.5, 5.5, 1.5, 5.5, 1.5, 5.5, 1.5, 5.5],
        "k": 10,
        "method_parameters": {
            "ef_search": 10
        },
        "rescore": {
            "oversample_factor": 10.0
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 后续步骤

- [k-NN vector]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-vector/)
- [Rescoring quantized results to full precision]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-memory-optimized/#rescoring-quantized-results-to-full-precision)
