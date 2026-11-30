---
layout: default
title: 搜索代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 54
---

# 搜索代理记忆 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 在记忆容器中搜索特定类型的记忆。此统一 API 支持搜索 `sessions`、`working`、`long-term` 和 `history` [记忆类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-types)。

## 端点

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/_search
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/_search
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | String | 必需 | 记忆容器的 ID。 |
| `type` | String | 必需 | 记忆类型。有效值为 `sessions`、`working`、`long-term` 和 `history`。 |

## 请求字段

请求体支持标准的 OpenSearch 查询领域特定语言 (DSL)。有关更多信息，请参阅[查询 DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。

## 示例请求：搜索会话

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/sessions/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    {
      "created_time": {
        "order": "desc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例请求：搜索长期记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "namespace.user_id": "bob"
          }
        }
      ]
    }
  },
  "sort": [
    {
      "created_time": {
        "order": "desc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例请求：搜索历史记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/history/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    {
      "created_time": {
        "order": "desc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例请求：使用命名空间过滤搜索工作记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "namespace.user_id": "bob"
          }
        }
      ],
      "must_not": [
        {
          "exists": {
            "field": "tags.parent_memory_id"
          }
        }
      ]
    }
  },
  "sort": [
    {
      "created_time": {
        "order": "desc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例请求：按会话搜索跟踪数据

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/_search
{
  "query": {
    "term": {
      "namespace.session_id": "123"
    }
  },
  "sort": [
    {
      "created_time": {
        "order": "desc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "took": 5,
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
    "max_score": null,
    "hits": [
      {
        "_index": ".plugins-ml-am-default-memory-sessions",
        "_id": "CcxjTpkBvwXRq366A1aE",
        "_version": 1,
        "_seq_no": 10,
        "_primary_term": 1,
        "_score": null,
        "_source": {
          "summary": "This is a test session",
          "created_time": 1757956735881,
          "last_updated_time": 1757956735881,
          "namespace": {
            "user_id": "bob"
          },
          "memory_container_id": "HudqiJkB1SltqOcZusVU"
        },
        "sort": [
          1757956735881
        ]
      }
    ]
  }
}
```

## 响应字段

响应字段因搜索的记忆类型而异。有关字段描述，请参阅[获取记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory/#response-fields)。
