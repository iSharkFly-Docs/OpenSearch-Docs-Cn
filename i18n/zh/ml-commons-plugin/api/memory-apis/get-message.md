---
layout: default
title: 获取消息
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 50
---

# 获取消息
**2.12 版本引入**
{: .label .label-purple }

使用此 API 检索[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)的消息信息。

要检索消息信息，您可以：

- [通过 ID 获取消息](#通过-id-获取消息)。
- [获取记忆中的所有消息](#获取记忆中的所有消息)。

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 通过 ID 获取消息

您可以使用 `message_id` 检索消息信息。

### 路径和 HTTP 方法

```json
GET /_plugins/_ml/memory/message/<message_id>
```

### 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`message_id` | 字符串 | 要检索的消息的 ID。

#### 请求示例

```json
GET /_plugins/_ml/memory/message/0m8ya40BfUsSoeNTj-pU
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "memory_id": "gW8Aa40BfUsSoeNTvOKI",
  "message_id": "0m8ya40BfUsSoeNTj-pU",
  "create_time": "2024-02-02T19:01:32.113621539Z",
  "input": null,
  "prompt_template": null,
  "response": "Hello, this is OpenAI. Here is the answer to your question.",
  "origin": null,
  "additional_info": {
    "suggestion": "api.openai.com"
  }
}
```

有关响应字段的信息，请参阅[创建消息请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/create-message#request-fields)。

## 获取记忆中的所有消息

使用此命令获取某个记忆的消息列表。

### 路径和 HTTP 方法

```json
GET /_plugins/_ml/memory/<memory_id>/messages
```

### 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`memory_id` | 字符串 | 要检索其消息的记忆的 ID。

#### 请求示例

```json
GET /_plugins/_ml/memory/gW8Aa40BfUsSoeNTvOKI/messages
```
{% include copy-curl.html %}

```json
POST /_plugins/_ml/message/_search
{
  "query": {
    "match_all": {}
  },
  "size": 1000
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "messages": [
    {
      "memory_id": "gW8Aa40BfUsSoeNTvOKI",
      "message_id": "BW8ha40BfUsSoeNT8-i3",
      "create_time": "2024-02-02T18:43:23.566994302Z",
      "input": "How do I make an interaction?",
      "prompt_template": "Hello OpenAI, can you answer this question?",
      "response": "Hello, this is OpenAI. Here is the answer to your question.",
      "origin": "MyFirstOpenAIWrapper",
      "additional_info": {
        "suggestion": "api.openai.com"
      }
    },
    {
      "memory_id": "gW8Aa40BfUsSoeNTvOKI",
      "message_id": "0m8ya40BfUsSoeNTj-pU",
      "create_time": "2024-02-02T19:01:32.113621539Z",
      "input": null,
      "prompt_template": null,
      "response": "Hello, this is OpenAI. Here is the answer to your question.",
      "origin": null,
      "additional_info": {
        "suggestion": "api.openai.com"
      }
    }
  ]
}
```

## 响应字段

有关响应字段的信息，请参阅[创建消息请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/memory-apis/create-message#request-fields)。
