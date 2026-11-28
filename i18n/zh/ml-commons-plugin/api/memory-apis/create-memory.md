---
layout: default
title: 创建或更新记忆
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 10
---

# 创建或更新记忆
**2.12 版本引入**
{: .label .label-purple }

使用此 API 为[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)创建或更新对话记忆。记忆存储当前对话的对话历史。

创建记忆后，您将向其他 API 提供其 `memory_id`。

POST 方法创建新记忆。PUT 方法更新现有记忆。

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/memory/
PUT /_plugins/_ml/memory/<memory_id>
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`memory_id` | 字符串 | 要更新的记忆的 ID。PUT 方法必需。

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`name` | 字符串 | 可选 | 记忆的名称。

#### 请求示例

```json
POST /_plugins/_ml/memory/
{
  "name": "Conversation for a RAG pipeline"
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "memory_id": "gW8Aa40BfUsSoeNTvOKI"
}
```