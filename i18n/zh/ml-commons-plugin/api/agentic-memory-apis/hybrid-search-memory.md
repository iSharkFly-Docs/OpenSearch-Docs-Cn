---
layout: default
title: 混合搜索代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 70
---

# 混合搜索代理记忆 API
**3.6 版本引入**
{: .label .label-purple }

使用此 API 结合 BM25 关键词匹配和语义搜索来搜索长期记忆。当您的查询同时受益于精确关键词精度和语义理解时，这很有用。

混合搜索在单个查询中结合了两种搜索方法：

1. **BM25 关键词搜索**：在 `memory` 字段上进行 `match` 查询以进行精确关键词匹配。
2. **神经向量搜索**：在 `memory_embedding` 字段上进行 `neural` 查询（或 `SPARSE_ENCODING` 模型的 `neural_sparse`）以进行语义相似性搜索。

使用内联归一化处理器管道结合结果，使用 `min_max` 归一化和 `arithmetic_mean` 组合。`bm25_weight` 和 `neural_weight` 参数控制每种搜索方法的相对重要性。不需要预配置搜索管道。

记忆容器必须配置嵌入模型和至少一个[记忆策略]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-processing-strategies)。
{: .note}

## 端点

```json
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories/long-term/_hybrid_search
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/long-term/_hybrid_search
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 记忆容器的 ID。 |

## 请求字段

下表列出了可用的请求字段。

| 字段 | 数据类型 | 必需/可选 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- | :--- |
| `query` | 字符串 | 必需 | 不适用 | 用于 BM25 关键词匹配和语义搜索的自然语言搜索查询。  |
| `k` | 整数 | 可选 | 10 | 要返回的结果数。有效值为 `1`–`10000`（含）。 |
| `namespace` | 对象 | 可选 | 不适用 | 按命名空间字段过滤结果。例如，`{"user_id": "alice"}`。 |
| `tags` | 对象 | 可选 | 不适用 | 按标签字段过滤结果。例如，`{"topic": "food"}`。 |
| `min_score` | 浮点数 | 可选 | 不适用 | 最小相关性得分阈值。低于此得分的结果将被排除。 |
| `filter` | 对象 | 可选 | 不适用 | 与混合查询一起应用的附加 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 过滤器。 |
| `bm25_weight` | 浮点数 | 可选 | 0.5 | BM25 关键词搜索组件的权重。有效值为 `0.0`–`1.0`。`bm25_weight` 和 `neural_weight` 的总和必须等于 `1.0`。 |
| `neural_weight` | 浮点数 | 可选 | 0.5 | 神经向量搜索组件的权重。有效值为 `0.0`–`1.0`。`bm25_weight` 和 `neural_weight` 的总和必须等于 `1.0`。 |

## 示例请求：基本混合搜索

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_hybrid_search
{
  "query": "retirement timeline five years portfolio rebalancing",
  "k": 10,
  "namespace": {
    "user_id": "bob"
  }
}
```
{% include copy-curl.html %}

## 示例请求：自定义权重

您可以为每个请求调整关键词和语义搜索之间的平衡。增加 `neural_weight` 会优先考虑语义相似性，而增加 `bm25_weight` 会优先考虑精确关键词匹配：

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_hybrid_search
{
  "query": "machine learning outdoor activities",
  "k": 5,
  "namespace": {
    "user_id": "alice"
  },
  "bm25_weight": 0.3,
  "neural_weight": 0.7
}
```
{% include copy-curl.html %}

## 示例请求：最小得分和标签过滤

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_hybrid_search
{
  "query": "LGBTQ workshop therapeutic methods",
  "k": 10,
  "namespace": {
    "user_id": "caroline"
  },
  "tags": {
    "topic": "wellness"
  },
  "min_score": 0.3
}
```
{% include copy-curl.html %}

## 示例响应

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": ".plugins-ml-am-default-memory-long-term",
        "_id": "abc123",
        "_score": 1.0,
        "_source": {
          "created_time": 1700000000000,
          "memory": "Caroline attended an LGBTQ+ counseling workshop focused on therapeutic methods",
          "last_updated_time": 1700000000000,
          "namespace_size": 1,
          "namespace": {
            "user_id": "caroline"
          },
          "strategy_id": "semantic_53d1751c",
          "strategy_type": "SEMANTIC",
          "memory_container_id": "HudqiJkB1SltqOcZusVU",
          "tags": {
            "topic": "wellness"
          }
        }
      },
      {
        "_index": ".plugins-ml-am-default-memory-long-term",
        "_id": "def456",
        "_score": 0.52,
        "_source": {
          "created_time": 1700000000000,
          "memory": "Caroline attended an LGBTQ conference on community building",
          "last_updated_time": 1700000000000,
          "namespace_size": 1,
          "namespace": {
            "user_id": "caroline"
          },
          "strategy_id": "semantic_53d1751c",
          "strategy_type": "SEMANTIC",
          "memory_container_id": "HudqiJkB1SltqOcZusVU",
          "tags": {
            "topic": "wellness"
          }
        }
      }
    ]
  }
}
```

## 响应字段

响应使用标准的 OpenSearch 搜索响应格式。有关字段描述，请参阅[语义搜索记忆响应字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/semantic-search-memory/#response-fields)。

响应中排除了 `memory_embedding` 字段。

## 相关文档

- [混合搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/)
