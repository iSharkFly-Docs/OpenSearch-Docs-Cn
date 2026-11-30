---
layout: default
title: 删除代理记忆
parent: 代理记忆 API
grand_parent: ML API
nav_order: 53
---

# 删除代理记忆 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 通过类型和 ID 删除特定记忆，或删除与查询匹配的记忆。此统一 API 支持删除任何[记忆类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-types)的记忆：`sessions`、`working`、`long-term` 或 `history`。

## 通过类型和 ID 删除记忆

使用此 API 通过类型和 ID 删除记忆。

### 端点

```json
DELETE /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/{id}
```

### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要从中删除记忆的记忆容器的 ID。 |
| `type` | 字符串 | 必需 | 要删除的记忆类型。有效值为 `sessions`、`working`、`long-term` 和 `history`。 |
| `id` | 字符串 | 必需 | 要删除的特定记忆的 ID。 |

### 示例请求：删除工作记忆

```json
DELETE /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/XyEuiJkBeh2gPPwzjYWM
```
{% include copy-curl.html %}

### 示例请求：删除长期记忆

```json
DELETE /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/long-term/DcxjTpkBvwXRq366C1Zz
```
{% include copy-curl.html %}

### 示例请求：删除会话记忆

```json
DELETE /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/sessions/CcxjTpkBvwXRq366A1aE
```
{% include copy-curl.html %}

### 示例请求：删除历史记忆

```json
DELETE /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/history/eMxnTpkBvwXRq366hmAU
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "_index": ".plugins-ml-am-default-memory-working",
  "_id": "XyEuiJkBeh2gPPwzjYWM",
  "_version": 2,
  "result": "deleted",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 6,
  "_primary_term": 1
}
```

### 错误响应

如果您尝试从不存在的容器中删除记忆，OpenSearch 将返回 404 未找到错误。如果记忆不存在，OpenSearch 也会返回 404 错误。对于不存在的容器，将返回以下响应：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "status_exception",
        "reason": "Memory container not found"
      }
    ],
    "type": "status_exception",
    "reason": "Memory container not found"
  },
  "status": 404
}
```

### 响应字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_index` | 字符串 | 从中删除记忆的索引名称。 |
| `result` | 字符串 | 删除操作的结果。 |
| `_id` | 字符串 | 已删除记忆的 ID。 |
| `_version` | 整数 | 删除后的版本号。 |
| `_shards` | 对象 | 有关参与操作的分片的信息。 |
| `_seq_no` | 长整数 | 分配给删除操作的序列号。 |
| `_primary_term` | 长整数 | 索引的主术语。 |

## 通过查询删除记忆

使用此 API 使用查询删除多个匹配特定条件的记忆。

### 端点

```json
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories/{type}/_delete_by_query
```

### 路径参数

| 字段                 | 数据类型 | 必需/可选 | 描述 |
|:----------------------| :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要从中删除记忆的记忆容器的 ID。 |
| `type` | 字符串 | 必需 | 要删除的记忆类型。有效值为 `sessions`、`working`、`long-term` 和 `history`。 |

### 请求体字段

请求体必须包含用于匹配要删除的记忆的查询。

### 示例请求

```json
POST /_plugins/_ml/memory_containers/HudqiJkB1SltqOcZusVU/memories/working/_delete_by_query
{
  "query": {
    "match": {
      "owner_id": "admin"
    }
  }
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
    "took": 159,
    "timed_out": false,
    "total": 6,
    "updated": 0,
    "created": 0,
    "deleted": 6,
    "batches": 1,
    "version_conflicts": 0,
    "noops": 0,
    "retries": {
        "bulk": 0,
        "search": 0
    },
    "throttled_millis": 0,
    "requests_per_second": -1.0,
    "throttled_until_millis": 0,
    "failures": []
}
```

### 响应字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `took` | 整数 | 执行请求所花费的时间（以毫秒为单位）。 |
| `timed_out` | 布尔值 | 请求是否超时。 |
| `total` | 整数 | 处理的文档总数。 |
| `deleted` | 整数 | 删除的文档数。 |
| `batches` | 整数 | 处理的批次数。 |
| `version_conflicts` | 整数 | 遇到的版本冲突数。 |
| `noops` | 整数 | 无操作更新的数量。 |
| `retries` | 对象 | 有关批量和搜索重试的信息。 |
| `throttled_millis` | 整数 | 请求被节流的时间（以毫秒为单位）。 |
| `requests_per_second` | 浮点数 | 每秒处理的请求数。 |
| `throttled_until_millis` | 整数 | 节流解除前的时间（以毫秒为单位）。 |
| `failures` | 数组 | 操作期间发生的任何故障。 |

