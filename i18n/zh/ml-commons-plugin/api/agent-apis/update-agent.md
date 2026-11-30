---
layout: default
title: 更新代理
parent: 代理 API
grand_parent: ML API
nav_order: 15
---

# 更新代理 API
**3.1 版本引入**
{: .label .label-purple }

使用此 API 更新现有代理的配置。

## 端点

```json
PUT /_plugins/_ml/agents/{agent_id}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `agent_id` | 字符串 | 要更新的代理的代理 ID。 |

## 请求体字段

下表列出了可用的请求字段。所有请求体字段都是可选的。

字段 | 数据类型 | 代理类型 | 描述
:---  | :--- | :--- | :--- 
`name`| 字符串 | 全部 | 代理名称。 
`description` | 字符串 | 全部 | 代理的描述。 
`tools` | 数组 | 全部 | 代理要执行的工具列表。 
`app_type` | 字符串 | 全部 | 指定可选的代理类别。
`memory.type` | 字符串 | `conversational_flow`、`conversational` | 指定存储会话记忆的位置。唯一支持的类型是 `conversation_index`（将记忆存储在会话系统索引中）。
`llm.model_id` | 字符串 | `conversational` | 要向其发送问题的大型语言模型（LLM）的模型 ID。
`llm.parameters.response_filter` | 字符串 | `conversational` | 用于解析 LLM 响应的模式。
`llm.parameters.max_iteration` | 整数 | `conversational` | 要发送到 LLM 的最大消息数。
`parameters` | 对象 | 全部 | 代理参数。您提供的参数与现有代理参数合并，覆盖具有相同名称的参数。

## 示例请求：更新工具提示

```json
PUT /_plugins/_ml/agents/N8AE1osB0jLkkocYjz7D
{
  "name": "Updated_Test_Agent_For_RAG",
  "description": "Updated description for test agent",
  "tools": [
    {
      "type": "MLModelTool",
      "description": "Updated general tool to answer any question",
      "parameters": {
        "model_id": "NWR9YIsBUysqmzBdifVJ",
        "prompt": "This is an updated prompt"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
    "_index": ".plugins-ml-agent",
    "_id": "ryN5jpcBfY4uTYhorKvh",
    "_version": 2,
    "result": "updated",
    "forced_refresh": true,
    "_shards": {
        "total": 1,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 1,
    "_primary_term": 1
}
```
