---
layout: default
title: 语义搜索代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 60
---

# 语义搜索代理记忆 API
**3.6 版本引入**
{: .label .label-purple }

使用此 API 通过自然语言查询搜索长期记忆。OpenSearch 自动从您的查询文本生成嵌入向量，并对存储的记忆嵌入执行向量相似性搜索。这消除了手动构造带有预生成嵌入的 k-NN 查询的需要。

记忆容器必须配置嵌入模型和至少一个[记忆策略]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-processing-strategies)。
{: .note}

## 端点

```json
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories/long-term/_semantic_search
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/long-term/_semantic_search
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | String | 必需 | 记忆容器的 ID。 |

## 请求字段

下表列出了可用的请求字段。

| 字段 | 数据类型 | 必需/可选 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- | :--- |
| `query` | String | 必需 | 不适用 | 自然语言搜索查询。OpenSearch 使用记忆容器配置的嵌入模型自动生成嵌入。 |
| `k` | Integer | 可选 | 10 | 要返回的结果数量。有效值为 1–10,000。 |
| `namespace` | Object | 可选 | 不适用 | 按命名空间字段过滤结果。例如，`{"user_id": "alice"}`。 |
| `tags` | Object | 可选 | 不适用 | 按标签字段过滤结果。例如，`{"topic": "food"}`。 |
| `min_score` | Float | 可选 | 不适用 | 最小相关性分数阈值。低于此分数的结果将被排除。 |
| `filter` | Object | 可选 | 不适用 | 与语义查询一起应用的附加[查询 DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 过滤器。 |

## 示例请求：基本语义搜索

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_semantic_search
{
  "query": "retirement planning portfolio rebalancing",
  "k": 5,
  "namespace": {
    "user_id": "bob"
  }
}
```
{% include copy-curl.html %}

## 示例请求：最小分数和标签过滤器

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_semantic_search
{
  "query": "client risk tolerance and investment preferences",
  "k": 5,
  "namespace": {
    "user_id": "bob"
  },
  "tags": {
    "topic": "finance"
  },
  "min_score": 0.6
}
```
{% include copy-curl.html %}

## 示例请求：查询 DSL 过滤器

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_semantic_search
{
  "query": "programming languages for data science",
  "k": 10,
  "namespace": {
    "user_id": "alice"
  },
  "filter": {
    "range": {
      "created_time": {
        "gte": 1700000000000
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "took": 12,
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
    "max_score": 0.87,
    "hits": [
      {
        "_index": ".plugins-ml-am-default-memory-long-term",
        "_id": "abc123",
        "_score": 0.87,
        "_source": {
          "created_time": 1700000000000,
          "memory": "Client plans to retire in five years with a gradual rebalancing strategy",
          "last_updated_time": 1700000000000,
          "namespace_size": 1,
          "namespace": {
            "user_id": "bob"
          },
          "strategy_id": "semantic_53d1751c",
          "strategy_type": "SEMANTIC",
          "memory_container_id": "HudqiJkB1SltqOcZusVU"
        }
      },
      {
        "_index": ".plugins-ml-am-default-memory-long-term",
        "_id": "def456",
        "_score": 0.82,
        "_source": {
          "created_time": 1700000000000,
          "memory": "Client prefers conservative investments and wants to shift away from equities",
          "last_updated_time": 1700000000000,
          "namespace_size": 1,
          "namespace": {
            "user_id": "bob"
          },
          "strategy_id": "user_preference_0771b88e",
          "strategy_type": "USER_PREFERENCE",
          "memory_container_id": "HudqiJkB1SltqOcZusVU"
        }
      }
    ]
  }
}
```

## 响应字段

响应使用标准的 OpenSearch 搜索响应格式。`hits.hits` 数组中的每个命中在 `_source` 中包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory` | String | 提取的记忆文本。 |
| `strategy_type` | String | 产生此记忆的策略（`SEMANTIC`、`USER_PREFERENCE` 或 `SUMMARY`）。 |
| `namespace` | Object | 与此记忆关联的命名空间字段。 |
| `namespace_size` | Integer | 命名空间字段的数量。 |
| `strategy_id` | String | 产生此记忆的策略的 ID。 |
| `tags` | Object | 与此记忆关联的标签。仅在记忆具有标签时才存在。 |
| `memory_container_id` | String | 记忆容器的 ID。 |
| `created_time` | Long | 记忆创建时的时间戳。 |
| `last_updated_time` | Long | 记忆最后更新时的时间戳。 |

`memory_embedding` 字段从响应中排除。

## 相关文档

- [语义搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/semantic-search/)
