---
layout: default
title: 获取记忆容器
parent: 代理记忆 API
grand_parent: ML API
nav_order: 20
---

# 获取记忆容器 API
**3.3 版本引入**
{: .label .label-purple }


使用此 API 通过 ID 检索记忆容器。

## 端点

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要检索的记忆容器的 ID。 |

## 示例请求

```json
GET /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "name": "agentic memory test",
  "description": "Store conversations with semantic search and summarization",
  "created_time": 1792070644500,
  "last_updated_time": 1792070644500,
  "configuration": {
    "index_prefix": "default",
    "llm_id": "aFouy5kBrfmzAZ6R6wo-",
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "uXZAtJkBvHNmcp1JAROh",
    "embedding_dimension": 1024,
    "max_infer_size": 5,
    "strategies": [
      {
        "id": "semantic_53d1751c",
        "enabled": true,
        "type": "SEMANTIC",
        "namespace": [
          "user_id"
        ]
      }
    ],
    "disable_history": false,
    "disable_session": false,
    "use_system_index": true
  }
}
```

## 响应体字段

有关响应字段描述，请参阅[创建记忆容器 API 请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container#request-body-fields)。

响应中的每个[策略]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-processing-strategies)还包含由 OpenSearch 生成的 `id`。要更新策略，请在[更新记忆容器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/update-memory-container/) 请求中提供此 `id`。
