---
layout: default
title: 删除记忆容器
parent: 代理记忆 API
grand_parent: ML API
nav_order: 30
---

# 删除记忆容器 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 通过 ID 删除记忆容器。

## 端点

```json
DELETE /_plugins/_ml/memory_containers/{memory_container_id}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 要删除的记忆容器的 ID。 |

## 查询参数

下表列出了可用的查询参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `delete_all_memories` | 布尔值 | 可选 | 控制在删除容器时是否删除所有记忆索引。默认为 `false`。当为 `false` 时，记忆索引（会话、工作、长期、历史）将被保留。 |
| `delete_memories` | 数组 | 可选 | 删除容器时要删除的记忆类型数组。默认为空数组。接受的值：`sessions`、`working`、`long-term`、`history`。示例：`delete_memories=sessions,working`。 |

您还可以在请求体中提供 `delete_all_memories` 和 `delete_memories`。如果在两个位置都指定了参数，则查询参数优先。

## 示例请求：基本删除（保留记忆索引）

```json
DELETE /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN
```
{% include copy-curl.html %}

## 示例请求：删除容器和所有记忆索引

```json
DELETE /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN?delete_all_memories=true
```
{% include copy-curl.html %}

## 示例请求：删除容器和特定记忆类型

```json
DELETE /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN?delete_memories=sessions,working
```
{% include copy-curl.html %}

## 示例响应

```json
{
    "_index": ".plugins-ml-am-memory-container",
    "_id": "SdjmmpgBOh0h20Y9kWuN",
    "_version": 2,
    "result": "deleted",
    "forced_refresh": true,
    "_shards": {
        "total": 1,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 6,
    "_primary_term": 1
}
```

## 错误响应

如果您尝试删除不存在的记忆容器，OpenSearch 将返回 404 未找到错误：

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

只有当没有其他记忆容器使用相同的 `index_prefix` 时，才能删除记忆索引。如果另一个容器共享该前缀，指定 `delete_all_memories` 或 `delete_memories` 的请求将失败并返回 409 冲突错误，且不会删除容器。要删除容器，请在不使用这些参数的情况下发送请求。
{: .note}

## 响应字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_index` | 字符串 | 存储记忆容器的索引名称。 |
| `result` | 字符串 | 删除操作的结果。 |
| `_id` | 字符串 | 已删除记忆容器的 ID。 |
| `_version` | 整数 | 删除后的版本号。 |
| `forced_refresh` | 布尔值 | 操作后是否强制刷新。 |
| `_shards` | 对象 | 有关参与操作的分片的信息。 |
| `_seq_no` | 长整数 | 分配给删除操作的序列号。 |
| `_primary_term` | 长整数 | 索引的主术语。 |
