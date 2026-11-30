---
layout: default
title: 添加代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 45
---

# 添加代理记忆 API
**3.3 版本引入**
{: .label .label-purple }


使用此 API 将代理记忆添加到[记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container)。您可以指定不同的[有效负载类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#payload-types)，并控制 OpenSearch 如何处理记忆的[推理模式]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#inference-mode)。

创建代理记忆后，将其 `memory_id` 提供给其他 API。

## 端点

```json
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要向其添加记忆的记忆容器的 ID。 |

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`messages` | 数组 | 条件性 | `conversational` 有效负载的消息列表。每条消息必须包含指定为对象数组的 `content` 字段。每个对象必须包含 `type`（例如，`text`）和相应的内容。当 `infer` 设置为 `true` 时，每条消息可能包含 `role`（通常为 `user` 或 `assistant`）。当 `payload_type` 为 `conversational` 时必需。
`structured_data` | 对象 | 条件性 | 数据记忆的结构化数据内容。当 `payload_type` 为 `data` 时必需。
`structured_data_blob` | 对象 | 可选 | 与记忆一起存储但不索引的结构化数据，因此无法搜索。
`binary_data` | 字符串 | 可选 | 编码为 Base64 字符串的二进制数据内容，用于二进制有效负载。
`payload_type` | 字符串 | 可选 | 有效负载类型。有效值为 `conversational` 或 `data`。默认为 `conversational`。请参阅[有效负载类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#payload-types)。
`namespace` | 对象 | 可选 | 用于组织记忆的[命名空间]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#namespaces)上下文（例如，`user_id`、`session_id` 或 `agent_id`）。如果 `namespace` 字段中未指定 `session_id`，`payload_type` 为 `conversational`，记忆容器具有 `llm_id`，且 `disable_session` 为 `false`（默认值），则会创建一个具有新会话 ID 的新会话。LLM 从消息生成会话摘要。
`metadata` | 对象 | 可选 | 记忆的附加元数据（例如，`status`、`branch` 或自定义字段）。
`tags` | 对象 | 可选 | 用于分类和组织记忆的标签。
`message_id` | 整数 | 可选 | 对话中消息的序列号。代理使用此字段对对话消息进行排序。
`checkpoint_id` | 字符串 | 可选 | 要与记忆一起存储的检查点标识符。
`parameters` | 对象 | 可选 | 仅针对此请求覆盖记忆容器的 [`parameters`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/#the-parameters-object) 的参数。
`infer` | 布尔值 | 可选 | 是否使用大型语言模型（LLM）从消息中提取关键信息。默认为 `false`。当为 `true` 时，LLM 从原始文本中提取关键信息并将其存储为记忆。需要记忆容器具有 `llm_id`。请参阅[推理模式]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#inference-mode)。

此 API 创建 `working` 记忆，这些记忆无法固定，因此请求会拒绝 `pinned` 字段。要从保留策略中排除对话，请在添加记忆后固定其会话。有关更多信息，请参阅[固定记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory-retention/#pinning-memories)。
{: .note}

## 示例请求：会话有效负载

```json
POST /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN/memories
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "text": "I'm Bob, I really like swimming.",
          "type": "text"
        }
      ]
    },
    {
      "role": "assistant",
      "content": [
        {
          "text": "Cool, nice. Hope you enjoy your life.",
          "type": "text"
        }
      ]
    }
  ],
  "namespace": {
    "user_id": "bob"
  },
  "metadata": {
    "status": "checkpoint",
    "branch": {
      "branch_name": "high",
      "root_event_id": "228nadfs879mtgk"
    }
  },
  "tags": {
    "topic": "personal info"
  },
  "infer": true,
  "payload_type": "conversational"
}
```
{% include copy-curl.html %}

## 示例响应：会话有效负载

```json
{
  "session_id": "XSEuiJkBeh2gPPwzjYVh",
  "working_memory_id": "XyEuiJkBeh2gPPwzjYWM"
}
```

## 示例请求：数据有效负载

要在工作记忆中存储代理状态，请发送以下请求：

```json
POST /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN/memories
{
  "structured_data": {
    "time_range": {
      "start": "2025-09-11",
      "end": "2025-09-15"
    }
  },
  "namespace": {
    "agent_id": "testAgent1"
  },
  "metadata": {
    "status": "checkpoint",
    "anyobject": "abc"
  },
  "tags": {
    "topic": "agent_state"
  },
  "infer": false,
  "payload_type": "data"
}
```
{% include copy-curl.html %}

## 示例响应：数据有效负载

```json
{
  "working_memory_id": "Z8xeTpkBvwXRq366l0iA"
}
```

## 示例请求：存储工具调用数据

要在工作记忆中存储代理跟踪数据，请发送以下请求：

```json
POST /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN/memories
{
  "structured_data": {
    "tool_invocations": [
      {
        "tool_name": "ListIndexTool",
        "tool_input": {
          "filter": "*,-.plugins*"
        },
        "tool_output": "green  open security-auditlog-2025.09.17..."
      }
    ]
  },
  "namespace": {
    "user_id": "bob",
    "agent_id": "testAgent1",
    "session_id": "123"
  },
  "metadata": {
    "status": "checkpoint",
    "branch": {
      "branch_name": "high",
      "root_event_id": "228nadfs879mtgk"
    },
    "anyobject": "abc"
  },
  "tags": {
    "topic": "personal info",
    "parent_memory_id": "o4-WWJkBFT7urc7Ed9hM",
    "data_type": "trace"
  },
  "infer": false,
  "payload_type": "data"
}
```
{% include copy-curl.html %}

## 示例响应：跟踪数据

```json
{
  "session_id": "123",
  "working_memory_id": "Z8xeTpkBvwXRq366l0iA"
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段           | 数据类型 | 描述                                                                                       |
| :-------------- | :-------- | :------------------------------------------------------------------------------------------------ |
| `session_id`    | 字符串    | 与记忆关联的会话 ID。在创建会话或 `namespace` 包含 `session_id` 时返回。 |
| `working_memory_id` | 字符串 | 创建的工作记忆条目的唯一标识符。 |
