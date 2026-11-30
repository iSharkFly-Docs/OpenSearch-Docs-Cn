---
layout: default
title: 更新记忆容器
parent: 代理记忆 API
grand_parent: ML API
nav_order: 15
---

# 更新记忆容器 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 更新现有记忆容器的属性，例如名称、描述、配置和访问权限。

## 端点

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}
```

## 路径参数

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | String | 必需 | 要更新的记忆容器的 ID。 |

## 请求字段

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `name` | String | 可选 | 记忆容器的更新名称。 |
| `description` | String | 可选 | 记忆容器的更新描述。 |
| `backend_roles` | Array | 可选 | 用于访问控制的后端角色列表。覆盖现有列表。 |
| `configuration` | Object | 可选 | 包含策略和嵌入设置的配置对象。请参阅[配置对象](#the-configuration-object)。 |

### 配置对象

`configuration` 对象支持以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `llm_id` | String | 可选 | 用于提取事实的大型语言模型 (LLM) ID。 |
| `max_infer_size` | Integer | 可选 | 在记忆整合期间检索到的相似现有记忆的最大数量。最大值为 `10`。要更新此值，请在同一请求中包含 `llm_id`。 |
| `strategies` | Array | 可选 | 用于记忆处理的策略对象数组。每个策略支持 `id`、`type`、`namespace`、`enabled` 和 `configuration` 字段。有关字段描述，请参阅[策略数组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/#the-strategies-array)。 |
| `embedding_model_id` | String | 可选 | 嵌入模型 ID。仅在不存在长期记忆索引时才能更新。 |
| `embedding_model_type` | String | 可选 | 嵌入模型类型。仅在不存在长期记忆索引时才能更新。 |
| `embedding_dimension` | Integer | 可选 | 嵌入维度。仅在不存在长期记忆索引时才能更新。 |
| `retention_policy` | Object | 可选 | 每种记忆类型的保留限制。更改将合并到现有策略中。设置为 `null` 以删除策略。有关更多信息，请参阅[代理记忆保留]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory-retention/)。 |

## 更新行为

请注意以下更新行为。

### 策略更新

- 要更新特定策略，请指定策略 `id`。仅更新您提供的字段。您无法更改现有策略的 `type`。
- 要创建新策略，请指定不带 `id` 的策略。
- 要禁用策略而不删除它，请将其 `enabled` 字段设置为 `false`。

### 后端角色更新

- 添加新的 `backend_roles` 会向具有这些角色的新用户授予读取或写入访问权限。
- 新的 `backend_roles` 字段会覆盖现有字段，因此如果要保留原始角色，请包含它们。

### 命名空间更新

- `strategies` 对象中的 `namespace` 字段通过覆盖方式更新。如果要保留原始命名空间，请包含它。

### 嵌入模型限制

- 只有在尚未为此记忆容器创建长期记忆索引时，才能更新 `embedding_model_id`、`embedding_model_type` 和 `embedding_dimension` 字段。一旦使用指定的 `index_prefix` 创建了长期记忆索引，就无法更新这些嵌入字段。

## 示例请求

以下请求更新现有策略的命名空间并添加 `USER_PREFERENCE` 策略。要查找现有策略的 ID，请使用[获取记忆容器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory-container/)：

```json
PUT /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU
{
  "name": "opensearch-agents-memory",
  "description": "Updated memory container for OpenSearch agents",
  "backend_roles": ["admin", "ml_user"],
  "configuration": {
    "strategies": [
      {
        "id": "semantic_53d1751c",
        "namespace": ["user_id", "session_id"]
      },
      {
        "type": "USER_PREFERENCE",
        "namespace": ["user_id"]
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "_index": ".plugins-ml-am-memory-container",
  "_id": "HudqiJkB1SltqOcZusVU",
  "_version": 2,
  "result": "updated",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 5,
  "_primary_term": 1
}
```

## 响应字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_index` | String | 存储记忆容器的索引名称。 |
| `result` | String | 更新操作的结果。 |
| `_id` | String | 更新的记忆容器的 ID。 |
| `_version` | Integer | 更新的记忆容器的版本号。 |
| `_shards` | Object | 有关操作所涉及的分片的信息。 |
| `_seq_no` | Long | 分配给更新操作的序列号。 |
| `_primary_term` | Long | 索引的主分片任期。 |
