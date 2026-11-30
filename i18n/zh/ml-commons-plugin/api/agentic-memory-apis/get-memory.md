---
layout: default
title: 获取代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 51
---

# 获取代理记忆 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 通过类型和 ID 检索特定记忆。此统一 API 支持四种[记忆类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-types)：`sessions`、`working`、`long-term` 和 `history`。

## 端点

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/{id}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要从中检索记忆的记忆容器的 ID。 |
| `type` | 字符串 | 必需 | 记忆类型。有效值为 `sessions`、`working`、`long-term` 和 `history`。 |
| `id` | 字符串 | 必需 | 要检索的记忆的 ID。 |

## 示例请求：获取工作记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/XyEuiJkBeh2gPPwzjYWM
```
{% include copy-curl.html %}

## 示例响应：工作记忆

```json
{
  "memory_container_id": "HudqiJkB1SltqOcZusVU",
  "payload_type": "conversational",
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
    "user_id": "bob",
    "session_id": "S-dqiJkB1SltqOcZ1cYO"
  },
  "namespace_size": 2,
  "infer": true,
  "metadata": {
    "branch": "{\"root_event_id\":\"228nadfs879mtgk\",\"branch_name\":\"high\"}",
    "status": "checkpoint"
  },
  "tags": {
    "topic": "personal info"
  },
  "created_time": 1758930326804,
  "last_updated_time": 1758930326804
}
```

## 示例请求：获取长期记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/DcxjTpkBvwXRq366C1Zz
```
{% include copy-curl.html %}

## 示例响应：长期记忆 

```json
{
  "memory": "Kubernetes RBAC permission issues detected with CloudWatch agents experiencing persistent permission denials",
  "strategy_type": "SUMMARY",
  "tags": {
    "agent_type": "chat_agent",
    "conversation": "true"
  },
  "namespace": {
    "agent_id": "chat-agent"
  },
  "namespace_size": 1,
  "created_time": 1760052801773,
  "last_updated_time": 1760052801773,
  "memory_embedding": [0.018510794, 0.056366503, "..."],
  "owner_id": "admin",
  "strategy_id": "summary_96f04d97"
}
```

## 示例请求：获取会话

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/sessions/CcxjTpkBvwXRq366A1aE
```
{% include copy-curl.html %}

## 示例响应：会话

```json
{
  "memory_container_id": "HudqiJkB1SltqOcZusVU",
  "summary": "This is a test session",
  "created_time": 1757956735881,
  "last_updated_time": 1757956735881,
  "namespace": {
    "user_id": "bob"
  }
}
```

## 示例请求：获取历史记忆

```json
GET /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/history/eMxnTpkBvwXRq366hmAU
```
{% include copy-curl.html %}

## 示例响应：历史 

```json
{
  "owner_id": "admin",
  "memory_container_id": "nrJBy5kByIxXWyhQjmqv",
  "memory_id": "4bJMy5kByIxXWyhQvGr9",
  "action": "ADD",
  "after": {
    "memory": "A comprehensive security investigation was performed across multiple data sources including 55 OpenSearch indices, 50 CloudTrail events, 22 VPC Flow logs, 38 WAF events, 74 CloudWatch log groups, active CloudWatch alarms, and OpenSearch cluster security configuration."
  },
  "namespace": {
    "agent_id": "chat-agent"
  },
  "namespace_size": 1,
  "tags": {
    "agent_type": "chat_agent",
    "conversation": "true"
  },
  "created_time": 1760052428089
}
```

## 响应字段

响应字段因记忆类型而异。

### 工作记忆响应字段

下表列出了所有工作记忆响应体字段。

| 字段                 | 数据类型 | 描述                                             |
|:----------------------| :--- |:--------------------------------------------------------|
| `memory_container_id` | 字符串 | 记忆容器的 ID。                         |
| `payload_type`        | 字符串 | 有效负载类型。有效值为 `conversational` 和 `data`。          |
| `messages`            | 数组 | 对话消息数组（仅适用于 `conversational` 有效负载类型）。 |
| `structured_data`     | 对象 | 结构化数据内容（仅适用于 `data` 有效负载类型）。 |
| `structured_data_blob` | 对象 | 未索引存储的结构化数据。 |
| `binary_data`         | 字符串 | Base64 编码的二进制数据内容。 |
| `message_id`          | 整数 | 对话中消息的序列号。 |
| `checkpoint_id`       | 字符串 | 与记忆一起存储的检查点标识符。 |
| `namespace`           | 对象 | 此记忆的命名空间上下文。                  |
| `namespace_size`      | 整数 | 命名空间字段的数量。 |
| `owner_id`            | 字符串 | 记忆所有者的 ID。仅在启用安全插件时存在。 |
| `metadata`            | 对象 | 与记忆关联的附加元数据。         |
| `tags`                | 对象 | 用于分类的关联标签。                     |
| `infer`               | 布尔值 | 是否为此记忆启用了推理。          |
| `created_time`        | 长整数 | 创建记忆时的时间戳。                  |
| `last_updated_time`   | 长整数 | 上次更新记忆时的时间戳。             |

### 长期记忆响应字段

下表列出了所有长期记忆响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory` | 字符串 | 提取的长期记忆事实。 |
| `strategy_type` | 字符串 | 使用的记忆策略类型（例如，`SEMANTIC`、`SUMMARY` 或 `USER_PREFERENCE`）。 |
| `namespace` | 对象 | 此记忆的命名空间上下文。 |
| `namespace_size` | 整数 | 命名空间的数量。 |
| `tags` | 对象 | 用于分类的关联标签。 |
| `created_time` | 长整数 | 创建记忆时的时间戳。 |
| `last_updated_time` | 长整数 | 上次更新记忆时的时间戳。 |
| `memory_embedding` | 数组 | 记忆内容的向量嵌入（显示时已截断）。 |
| `owner_id` | 字符串 | 记忆所有者的 ID。 |
| `strategy_id` | 字符串 | 策略实例的唯一标识符。 |
| `pinned` | 布尔值 | 记忆是否已固定并免于容器的保留策略。 |

### 会话响应字段

下表列出了所有会话响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 记忆容器的 ID。 |
| `summary` | 字符串 | 会话摘要。 |
| `metadata` | 对象 | 与会话关联的附加元数据。 |
| `agents` | 对象 | 有关参与会话的代理的信息。 |
| `additional_info` | 对象 | 有关会话的附加信息。 |
| `namespace` | 对象 | 此会话的命名空间上下文。 |
| `owner_id` | 字符串 | 会话所有者的 ID。仅在启用安全插件时存在。 |
| `pinned` | 布尔值 | 会话是否已固定并免于容器的保留策略。 |
| `created_time` | 长整数 | 创建会话时的时间戳。 |
| `last_updated_time` | 长整数 | 上次更新会话时的时间戳。 |

### 历史响应字段

下表列出了所有历史响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `owner_id` | 字符串 | 记忆所有者的 ID。 |
| `memory_container_id` | 字符串 | 记忆容器的 ID。 |
| `memory_id` | 字符串 | 受影响记忆的 ID。 |
| `action` | 字符串 | 操作类型：`ADD`、`UPDATE` 或 `DELETE`。 |
| `after` | 对象 | 操作后的记忆内容。 |
| `before` | 对象 | 操作前的记忆内容（适用于 `UPDATE` 操作）。 |
| `namespace` | 对象 | 此记忆的命名空间上下文。 |
| `namespace_size` | 整数 | 命名空间的数量。 |
| `tags` | 对象 | 用于分类的关联标签。 |
| `error` | 字符串 | 如果操作失败则显示错误消息。 |
| `created_time` | 长整数 | 操作发生时的时间戳。 |
