---
layout: default
title: 搜索记忆容器
parent: 代理记忆 API
grand_parent: ML API
nav_order: 25
---

# 搜索记忆容器 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 通过 OpenSearch 查询领域特定语言 (DSL) 搜索记忆容器。

## 端点

```json
GET /_plugins/_ml/memory_containers/_search
POST /_plugins/_ml/memory_containers/_search
```

## 请求字段

请求体支持标准的 OpenSearch 查询 DSL。有关更多信息，请参阅[查询 DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。

## 示例请求

```json
GET /_plugins/_ml/memory_containers/_search
{
  "query": {
    "match_all": {}
  }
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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": ".plugins-ml-am-memory-container",
        "_id": "HudqiJkB1SltqOcZusVU",
        "_version": 1,
        "_seq_no": 0,
        "_primary_term": 1,
        "_score": 1.0,
        "_source": {
          "created_time": 1757956737699,
          "last_updated_time": 1757956737699,
          "configuration": {
            "embedding_model_id": "uXZAtJkBvHNmcp1JAROh",
            "strategies": [
              {
                "namespace": ["user_id"],
                "id": "semantic_53d1751c",
                "type": "SEMANTIC",
                "enabled": true
              }
            ],
            "max_infer_size": 5,
            "embedding_dimension": 1024,
            "index_prefix": "default",
            "use_system_index": true,
            "llm_id": "aFouy5kBrfmzAZ6R6wo-",
            "disable_history": false,
            "embedding_model_type": "TEXT_EMBEDDING",
            "disable_session": false
          },
          "name": "agentic memory test",
          "description": "Store conversations with semantic search and summarization"
        }
      },
      ...
    ]
  }
}
```

## 响应字段

响应使用标准的 OpenSearch 搜索响应格式。下表列出了 `hits` 数组每个元素的 `_source` 对象中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | String | 记忆容器的名称。 |
| `description` | String | 记忆容器的描述。 |
| `configuration` | Object | 记忆容器配置，包括模型和策略。 |
| `created_time` | Long | 容器创建时的时间戳。 |
| `last_updated_time` | Long | 容器最后更新时的时间戳。 |
| `backend_roles` | Array | 有权访问该容器的后端角色。仅在配置了后端角色时才存在。 |
