---
layout: default
title: 更新代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 52
---

# 更新代理记忆 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 按类型和 ID 更新特定记忆。此统一 API 支持更新 `sessions`、`working` 和 `long-term` [记忆类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-types)。`history` 记忆不支持更新。

## 端点

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/{id}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | String | 必需 | 记忆容器的 ID。 |
| `type` | String | 必需 | 记忆类型。有效值为 `sessions`、`working` 和 `long-term`。请注意，`history` 记忆无法更新。 |
| `id` | String | 必需 | 要更新的记忆的 ID。 |

## 请求字段

请求字段因要更新的记忆类型而异。所有请求字段都是可选的，但请求体必须至少包含一个字段。您提供的每个字段都会替换该字段的现有值。例如，提供 `tags` 会替换所有现有标签。

### 会话记忆请求字段

下表列出了所有会话记忆请求体字段。

| 字段      | 数据类型             | 描述 |
|:-----------|:----------------------| :--- |
| `summary`  | String                | 会话的摘要。
| `metadata` | Object   | 记忆的附加元数据（例如，`status`、`branch` 或自定义字段）。 |
| `agents`   | Object   | 有关代理的附加信息。 |
| `additional_info` | Object | 要与会话关联的附加元数据。 |
| `pinned` | Boolean | 是否固定会话，使其免受容器保留策略的影响。需要将 `plugins.ml_commons.memory.retention_enabled` 设置为 `true`。有关更多信息，请参阅[代理记忆保留]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory-retention/)。 |

### 工作记忆请求字段

下表列出了所有工作记忆请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `messages` | Array | 更新的对话消息（用于对话类型）。可选。 |
| `structured_data` | Object | 更新的结构化数据内容（用于 `data` 记忆负载）。 |
| `structured_data_blob` | Object | 存储但不索引的更新结构化数据。 |
| `binary_data` | String | 更新的 Base64 编码的二进制数据内容（用于 `data` 记忆负载）。可选。 |
| `tags` | Object | 用于分类的更新标签。                       |
| `metadata` | Object  | 记忆的附加元数据（例如，`status`、`branch` 或自定义字段）。

### 长期记忆请求字段

下表列出了所有长期记忆请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory` | String | 更新的记忆内容。可选。 |
| `tags` | Object | 用于分类的更新标签。可选。 |
| `pinned` | Boolean | 是否固定记忆，使其免受容器保留策略的影响。需要将 `plugins.ml_commons.memory.retention_enabled` 设置为 `true`。可选。 |

当您更新 `memory` 字段时，OpenSearch 会重新生成记忆嵌入。

## 示例请求：更新会话

```json
PUT /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/sessions/N2CDipkB2Mtr6INFFcX8
{
  "additional_info": {
    "key1": "value1",
    "last_activity": "2025-09-15T17:30:00Z"
  }
}
```
{% include copy-curl.html %}

## 示例请求：更新工作记忆

```json
PUT /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/XyEuiJkBeh2gPPwzjYWM
{
  "tags": {
    "topic": "updated_topic",
    "priority": "high"
  }
}
```
{% include copy-curl.html %}

## 示例请求：更新长期记忆

```json
PUT /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/DcxjTpkBvwXRq366C1Zz
{
  "memory": "User's name is Bob Smith",
  "tags": {
    "topic": "personal info",
    "updated": "true"
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "_index": ".plugins-ml-am-default-memory-sessions",
  "_id": "N2CDipkB2Mtr6INFFcX8",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 11,
  "_primary_term": 1
}
```

## 响应字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_index` | String | 存储记忆的索引名称。 |
| `result` | String | 更新操作的结果。 |
| `_id` | String | 更新的记忆的 ID。 |
| `_version` | Integer | 更新的记忆的版本号。 |
| `forced_refresh` | Boolean | 操作后是否强制刷新。 |
| `_shards` | Object | 有关操作所涉及的分片的信息。 |
| `_seq_no` | Long | 分配给更新操作的序列号。 |
| `_primary_term` | Long | 索引的主分片任期。 |
