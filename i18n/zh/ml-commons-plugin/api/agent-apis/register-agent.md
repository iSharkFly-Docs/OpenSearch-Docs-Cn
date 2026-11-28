---
layout: default
title: 注册代理
parent: 代理 API
grand_parent: ML Commons API
nav_order: 10
---

# 注册代理
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/ml-commons/issues/1161)。
{: .warning}

使用此 API 注册代理。

代理可以是以下类型：

- 流程代理
- 对话流程代理
- 对话代理

有关代理的更多信息，请参阅[代理和工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/index/)。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/agents/_register
```
{% include copy-curl.html %}

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 代理类型 | 描述
:---  | :--- | :--- | :--- | :---
`name`| 字符串 | 必需 | 全部 | 代理名称。 |
`type` | 字符串 | 必需 | 全部 | 代理类型。有效值为 `flow`、`conversational_flow` 和 `conversational`。有关更多信息，请参阅[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/index/)。 |
`description` | 字符串 | 可选 | 全部 | 代理的描述。 |
`tools` | 数组 | 可选 | 全部 | 代理要执行的工具列表。
`app_type` | 字符串 | 可选 | 全部 | 指定可选的代理类别。然后您可以对该类别中的所有代理执行操作。例如，您可以删除所有 RAG 代理的消息。
`memory.type` | 字符串 | 可选 | `conversational_flow`、`conversational` | 指定对话记忆的存储位置。目前唯一支持的类型是 `conversation_index`（将记忆存储在对话系统索引中）。
`llm.model_id` | 字符串 | 必需 | `conversational` | 用于发送问题的 LLM 的模型 ID。
`llm.parameters.response_filter` | 字符串 | 必需 | `conversational` | 用于解析 LLM 响应的模式。对于每个 LLM，您需要提供响应所在的字段。例如，对于 Anthropic Claude 模型，响应位于 `completion` 字段中，因此模式为 `$.completion`。对于 OpenAI 模型，模式为 `$.choices[0].message.content`。
`llm.parameters.max_iteration` | 整数 | 可选 | `conversational` | 发送给 LLM 的最大消息数。默认值为 `3`。

`tools` 数组包含代理的工具列表。每个工具包含以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :---
`name`| 字符串 | 可选 | 工具名称。工具名称默认为 `type` 参数值。如果需要在代理中包含多个相同类型的工具，请为这些工具指定不同的名称。 |
`type` | 字符串 | 必需 | 工具类型。有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
`parameters` | 对象 | 可选 | 此工具的参数。参数高度依赖于工具类型。您可以在[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)中找到有关特定工具类型的信息。

#### 请求示例：流程代理

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_RAG",
  "type": "flow",
  "description": "this is a test agent",
  "tools": [
    {
      "name": "vector_tool",
      "type": "VectorDBTool",
      "parameters": {
        "model_id": "zBRyYIsBls05QaITo5ex",
        "index": "my_test_data",
        "embedding_field": "embedding",
        "source_field": [
          "text"
        ],
        "input": "${parameters.question}"
      }
    },
    {
      "type": "MLModelTool",
      "description": "A general tool to answer any question",
      "parameters": {
        "model_id": "NWR9YIsBUysqmzBdifVJ",
        "prompt": "\n\nHuman:You are a professional data analyst. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. \n\n Context:\n${parameters.vector_tool.output}\n\nHuman:${parameters.question}\n\nAssistant:"
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 请求示例：对话流程代理

```json
POST /_plugins/_ml/agents/_register
{
  "name": "population data analysis agent",
  "type": "conversational_flow",
  "description": "This is a demo agent for population data analysis",
  "app_type": "rag",
  "memory": {
    "type": "conversation_index"
  },
  "tools": [
    {
      "type": "VectorDBTool",
      "name": "population_knowledge_base",
      "parameters": {
        "model_id": "your_text_embedding_model_id",
        "index": "test_population_data",
        "embedding_field": "population_description_embedding",
        "source_field": [
          "population_description"
        ],
        "input": "${parameters.question}"
      }
    },
    {
      "type": "MLModelTool",
      "name": "bedrock_claude_model",
      "description": "A general tool to answer any question",
      "parameters": {
        "model_id": "your_LLM_model_id",
        "prompt": """

Human:You are a professional data analysist. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. 

Context:
${parameters.population_knowledge_base.output:-}

${parameters.chat_history:-}

Human:${parameters.question}

Assistant:"""
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 请求示例：对话代理

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_ReAct_ClaudeV2",
  "type": "conversational",
  "description": "this is a test agent",
  "app_type": "my chatbot",
  "llm": {
    "model_id": "<llm_model_id>",
    "parameters": {
      "max_iteration": 5,
      "stop_when_no_tool_found": true,
      "response_filter": "$.completion"
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "tools": [
    {
      "type": "VectorDBTool",
      "name": "VectorDBTool",
      "description": "A tool to search opensearch index with natural language quesiotn. If you don't know answer for some question, you should always try to search data with this tool. Action Input: <natrual language question>",
      "parameters": {
        "model_id": "<embedding_model_id>",
        "index": "<your_knn_index>",
        "embedding_field": "<embedding_filed_name>",
        "source_field": [
          "<source_filed>"
        ],
        "input": "${parameters.question}"
      }
    },
    {
      "type": "CatIndexTool",
      "name": "RetrieveIndexMetaTool",
      "description": "Use this tool to get OpenSearch index information: (health, status, index, uuid, primary count, replica count, docs.count, docs.deleted, store.size, primary.store.size)."
    }
  ]
}
```
{% include copy-curl.html %}

#### 响应示例

OpenSearch 返回一个代理 ID，您可以使用它来引用该代理：

```json
{
  "agent_id": "bpV_Zo0BRhAwb9PZqGja"
}
```