---
layout: default
title: 创建或更新消息
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 40
---

# 创建或更新消息
**2.12 版本引入**
{: .label .label-purple }

使用此 API 在[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)的对话记忆中创建或更新消息。记忆存储当前对话的对话历史。消息表示对话中的一次问答对。

创建消息后，您将向其他 API 提供其 `message_id`。

POST 方法创建新消息。PUT 方法更新现有消息。

您只能更新消息的 `additional_info` 字段。
{: .note}

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/memory/<memory_id>/messages
PUT /_plugins/_ml/memory/message/<message_id>
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`memory_id` | 字符串 | 要向其添加消息的记忆的 ID。POST 方法必需。
`message_id` | 字符串 | 要更新的消息的 ID。PUT 方法必需。

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 可更新 | 描述
:--- | :--- | :--- | :--- | :---
| `input` | 字符串 | 可选 | 否 | 消息中的问题（人类输入）。 |
| `prompt_template` | 字符串 | 可选 | 否 | 用于消息的提示模板。模板可能包含发送给大语言模型的指令或示例。 |
| `response` | 字符串 | 可选 | 否 | 问题的答案（生成式 AI 输出）。 |
| `origin` | 字符串 | 可选 | 否 | 生成响应的 AI 或其他系统的名称。 |
| `additional_info` | 对象 | 可选 | 是 | 发送给 `origin` 的任何其他信息。 |

#### 请求示例：创建消息

```json
POST /_plugins/_ml/memory/SXA2cY0BfUsSoeNTz-8m/messages
{
    "input": "How do I make an interaction?",
    "prompt_template": "Hello OpenAI, can you answer this question?",
    "response": "Hello, this is OpenAI. Here is the answer to your question.",
    "origin": "MyFirstOpenAIWrapper",
    "additional_info": {
      "suggestion": "api.openai.com"
    }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "memory_id": "WnA3cY0BfUsSoeNTI-_J"
}
```

#### 请求示例：向 `additional_info` 添加字段

```json
PUT /_plugins/_ml/memory/message/WnA3cY0BfUsSoeNTI-_J
{
  "additional_info": {
    "feedback": "positive"
  }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "_index": ".plugins-ml-memory-message",
  "_id": "WnA3cY0BfUsSoeNTI-_J",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 45,
  "_primary_term": 1
}
```

更新后的消息包含一个额外的 `feedback` 字段：

```json
{
  "memory_id": "SXA2cY0BfUsSoeNTz-8m",
  "message_id": "WnA3cY0BfUsSoeNTI-_J",
  "create_time": "2024-02-03T23:04:15.554370024Z",
  "input": "How do I make an interaction?",
  "prompt_template": "Hello OpenAI, can you answer this question?",
  "response": "Hello, this is OpenAI. Here is the answer to your question.",
  "origin": "MyFirstOpenAIWrapper",
  "additional_info": {
    "feedback": "positive",
    "suggestion": "api.openai.com"
  }
}
```

#### 请求示例：更改 `additional_info` 中的字段

```json
PUT /_plugins/_ml/memory/message/WnA3cY0BfUsSoeNTI-_J
{
  "additional_info": {
    "feedback": "negative"
  }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "_index": ".plugins-ml-memory-message",
  "_id": "WnA3cY0BfUsSoeNTI-_J",
  "_version": 3,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 46,
  "_primary_term": 1
}
```

更新后的消息包含更新的 `feedback` 字段：

```json
{
  "memory_id": "SXA2cY0BfUsSoeNTz-8m",
  "message_id": "WnA3cY0BfUsSoeNTI-_J",
  "create_time": "2024-02-03T23:04:15.554370024Z",
  "input": "How do I make an interaction?",
  "prompt_template": "Hello OpenAI, can you answer this question?",
  "response": "Hello, this is OpenAI. Here is the answer to your question.",
  "origin": "MyFirstOpenAIWrapper",
  "additional_info": {
    "feedback": "negative",
    "suggestion": "api.openai.com"
  }
}
```
