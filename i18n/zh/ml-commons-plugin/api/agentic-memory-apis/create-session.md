---
layout: default
title: 创建会话
parent: 代理记忆 API
grand_parent: ML API
nav_order: 40
---

# 创建会话 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 在记忆容器中创建新会话。会话表示用户和代理之间的不同交互上下文。

## 端点

```json
POST /_plugins/_ml/memory_containers/{memory_container_id}/memories/sessions
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `memory_container_id` | 字符串 | 必需 | 将在其中创建会话的记忆容器的 ID。 |

## 请求字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `session_id` | 字符串 | 可选 | 自定义会话 ID。如果提供，则使用此 ID 作为会话。如果未提供，则生成随机 ID。 |
| `summary` | 字符串 | 可选 | 会话摘要或描述。 |
| `metadata` | 对象 | 可选 | 会话的附加元数据，以键值对的形式提供。 |
| `namespace` | 对象 | 可选 | 用于组织会话的命名空间信息。 |
| `agents` | 对象 | 可选 | 有关参与会话的代理的信息，以键值对的形式提供。 |
| `additional_info` | 对象 | 可选 | 有关会话的附加信息，以键值对的形式提供。 |

## 示例请求：创建具有自定义 ID 的会话

```json
POST /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN/memories/sessions
{
  "session_id": "abc123",
  "metadata": {
    "key1": "value1"
  }
}
```
{% include copy-curl.html %}

## 示例响应：自定义会话 ID

```json
{
  "session_id": "abc123",
  "status": "created"
}
```

## 示例请求：创建具有自动生成 ID 的会话

```json
POST /_plugins/_ml/memory_containers/SdjmmpgBOh0h20Y9kWuN/memories/sessions
{
  "summary": "This is a test session",
  "metadata": {
    "key1": "value1"
  },
  "namespace": {
    "user_id": "bob"
  }
}
```
{% include copy-curl.html %}

## 示例响应：自动生成的会话 ID

```json
{
  "session_id": "jTYm35kBt8CyICnjxJl9",
  "status": "created"
}
```

## 响应字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `session_id` | 字符串 | 创建的会话的 ID（提供的或自动生成的）。 |
| `status` | 字符串 | 创建操作的状态。如果创建了新会话，则返回 `created`；如果具有指定 `session_id` 的会话已存在，则返回 `exists`。 |
