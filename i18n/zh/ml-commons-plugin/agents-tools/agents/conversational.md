---
layout: default
title: 对话代理
has_children: false
has_toc: false
nav_order: 30
parent: 代理
grand_parent: 代理和工具
---

# 对话代理
**2.13 版本引入**
{: .label .label-purple }

对话代理使用大型语言模型 (LLM) 和一组补充工具进行迭代推理并提供响应。代理使用思维链 (CoT) 过程为每个问题选择最佳工具，并存储对话历史，以便用户可以提出后续问题。对话代理使用[函数调用]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#request-body-fields)来调用工具。

OpenSearch 提供两种类型的对话代理：

- **[带有完整多模态支持的 `conversational_v2` 代理](#the-conversational_v2-agent-with-full-multimodal-support)**（OpenSearch 3.6 及更高版本）：通过标准化接口提供内置多模态支持的增强代理。需要[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)和[代理记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/)。

- **[`conversational` 代理（v1）](#the-conversational-agent-v1)**（OpenSearch 2.13 及更高版本）：支持[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)（仅纯文本输入）和[常规注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#regular-registration-method)（依赖连接器的能力）。支持 `conversation_index` 和 `agentic_memory` 两种记忆类型。

## 带有完整多模态支持的 `conversational_v2` 代理
**3.6 版本引入**
{: .label .label-purple }

`conversational_v2` 代理通过[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)提供内置多模态支持，从而扩展了 `conversational` 代理，无需自定义连接器配置。与使用统一注册方法时仅接受纯文本输入的 `conversational` 代理不同，`conversational_v2` 代理支持以下输入格式：

- **纯文本**：简单的字符串输入。
- **内容块**：包含文本、图像和文档的多模态数组。
- **消息**：具有角色和多模态内容块的完整对话历史，用于多轮交互。

代理返回的响应包括停止原因、助手的消息、记忆会话 ID 和令牌使用指标。`conversational_v2` 代理需要 `agentic_memory` 记忆类型。

### 前提条件

`conversational_v2` 代理使用[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)，需要启用统一代理 API。有关设置说明，请参阅[前提条件]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#prerequisites)。

### 注册 `conversational_v2` 代理

要注册 `conversational_v2` 代理，请按照以下步骤操作。

**步骤 1：创建记忆容器**

在注册 `conversational_v2` 代理之前，使用 [Create Memory Container API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/) 创建一个记忆容器：

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "my-agent-memory"
}
```
{% include copy-curl.html %}

这将创建一个具有默认设置的记忆容器。根据您的用例，您可能需要配置其他选项，例如 `disable_session`、`embedding_model_id` 或记忆策略。有关所有可用选项，请参阅 [Create Memory Container API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/)。

响应返回一个 `memory_container_id`，您在注册代理时使用：

```json
{
  "memory_container_id": "SdjmmpgBOh0h20Y9kWuN",
  "status": "created"
}
```

**步骤 2：注册代理**

要注册代理，请发送以下请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Conversational Agent V2",
  "type": "conversational_v2",
  "description": "A multimodal conversational agent",
  "model": {
    "model_id": "us.anthropic.claude-sonnet-4-6",
    "model_provider": "bedrock/converse",
    "credential": {
      "access_key": "<YOUR_AWS_ACCESS_KEY>",
      "secret_key": "<YOUR_AWS_SECRET_KEY>",
      "session_token": "<YOUR_SESSION_TOKEN>"
    }
  },
  "memory": {
    "type": "agentic_memory",
    "memory_container_id": "<YOUR_MEMORY_CONTAINER_ID>"
  },
  "tools": [
    {
      "type": "ListIndexTool"
    }
  ]
}
```
{% include copy-curl.html %}

### 执行 `conversational_v2` 代理

`conversational_v2` 代理使用 `input` 字段并支持以下输入格式：

- **纯文本输入**：

    ```json
    POST /_plugins/_ml/agents/{agent_id}/_execute
    {
      "input": "What indexes are in my cluster?"
    }
    ```
    {% include copy-curl.html %}

- **多模态内容块输入**：

    ```json
    POST /_plugins/_ml/agents/{agent_id}/_execute
    {
      "input": [
        {
          "type": "text",
          "text": "What can you see in this image?"
        },
        {
          "type": "image",
          "source": {
            "type": "base64",
            "format": "png",
            "data": "iVBORw0KGgoAAAANSUhEUgAA..."
          }
        }
      ]
    }
    ```
    {% include copy-curl.html %}

- **消息输入**（多轮对话历史）：

    ```json
    POST /_plugins/_ml/agents/{agent_id}/_execute
    {
      "input": [
        {
          "role": "user",
          "content": [{"type": "text", "text": "I like the color red"}]
        },
        {
          "role": "assistant",
          "content": [{"type": "text", "text": "Thanks for sharing that!"}]
        },
        {
          "role": "user",
          "content": [{"type": "text", "text": "What color do I like?"}]
        }
      ]
    }
    ```
    {% include copy-curl.html %}

### `conversational_v2` 代理响应格式

`conversational_v2` 代理返回标准化响应格式：

```json
{
  "stop_reason": "end_turn",
  "message": {
    "role": "assistant",
    "content": [
      {
        "text": "Based on your cluster, I found the following indexes..."
      }
    ]
  },
  "memory_id": "test_memory_id",
  "metrics": {
    "total_usage": {
      "inputTokens": 1234,
      "outputTokens": 567,
      "totalTokens": 1801
    }
  }
}
```

有关 `conversational_v2` 代理响应字段，请参阅 [`conversational_v2` 代理响应格式]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#the-conversational_v2-agent-response-format)。

### 限制

以下限制适用于 `conversational_v2` 代理：

- **记忆类型**：仅支持 `agentic_memory`。`conversation_index` 记忆类型与 `conversational_v2` 代理不兼容。
- **流式传输**：不支持流式响应。
- **钩子和上下文管理**：不支持代理执行钩子和上下文管理。

## `conversational` 代理（v1）

`conversational` 代理支持两种注册方法，每种方法具有不同的能力：

- **[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)**：仅接受纯文本输入。使用 `model` 字段进行 LLM 配置。
- **[常规注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#regular-registration-method)**：输入能力取决于连接器配置。使用 `llm` 字段进行 LLM 配置。如果您配置连接器将多模态内容传递给 LLM，则支持多模态输入。

要通过标准化接口获得完整的多模态支持，请使用 [`conversational_v2` 代理](#the-conversational_v2-agent-with-full-multimodal-support)。
{: .note}

`conversational` 代理可以配置大型语言模型 (LLM) 和一组执行特定任务的补充工具。例如，您可以设置一个 LLM 和一个 `ListIndexTool`。当您向模型发送问题时，代理将 `ListIndexTool` 作为上下文包含在内。然后 LLM 决定是否需要使用该工具来回答诸如"我的集群中有多少个索引？"之类的问题。这使 LLM 能够回答其知识库之外的问题。

### 使用统一注册方法

以下示例使用统一注册方法注册 `conversational` 代理：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Conversational Agent",
  "type": "conversational",
  "description": "A conversational agent using unified registration",
  "model": {
    "model_id": "us.anthropic.claude-sonnet-4-6",
    "model_provider": "bedrock/converse",
    "credential": {
      "access_key": "<YOUR_AWS_ACCESS_KEY>",
      "secret_key": "<YOUR_AWS_SECRET_KEY>",
      "session_token": "<YOUR_SESSION_TOKEN>"
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "tools": [
    {
      "type": "ListIndexTool"
    }
  ]
}
```
{% include copy-curl.html %}

### 使用常规注册方法

以下示例使用常规注册方法注册 `conversational` 代理：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_ReAct_Claude",
  "type": "conversational",
  "description": "This is a test agent",
  "llm": {
    "model_id": "YOUR_LLM_MODEL_ID",
    "parameters": {
      "max_iteration": 5,
      "stop_when_no_tool_found": true,
      "response_filter": "$.content[0].text"
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "tools": [
    {
      "type": "VectorDBTool",
      "name": "VectorDBTool",
      "description": "A tool to search OpenSearch index with natural language question. If you don't know answer for some question, you should always try to search data with this tool. Action Input: <natural language question>",
      "parameters": {
        "model_id": "YOUR_TEXT_EMBEDDING_MODEL_ID",
        "index": "my_test_data",
        "embedding_field": "embedding",
        "source_field": [ "text" ],
        "input": "${parameters.question}"
      }
    },
    {
      "type": "ListIndexTool",
      "name": "ListIndexTool",
      "description": "Use this tool to get OpenSearch index information: (health, status, index, uuid, primary count, replica count, docs.count, docs.deleted, store.size, primary.store.size)."
    }
  ],
  "app_type": "my app"
}
```
{% include copy-curl.html %}

## 跟踪令牌使用情况
**3.6 版本引入**
{: .label .label-purple }

对话代理支持令牌使用跟踪，它为代理执行期间每次 LLM 调用提供有关令牌消耗的详细指标。这有助于您监控成本、调试性能和比较模型效率。

要启用令牌使用跟踪，请在执行代理时将 `include_token_usage` 参数设置为 `true`。响应将包含一个 `token_usage` 输出，其中包含每轮和每模型聚合指标。有关令牌使用字段的详细信息以及不同模型提供程序如何计算令牌，请参阅 Execute Agent API 文档中的[跟踪令牌使用情况]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#tracking-token-usage)。

## 后续步骤

- 要了解更多关于注册代理的信息，请参阅 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。
- 有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 有关分步教程，请参阅[代理和工具教程]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents-tools-tutorial/)。
- 有关支持的 API，请参阅[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/)。
- 要使用工作流模板创建代理和工具，请参阅 [AI 搜索工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/index/)。
- 有关使用对话代理构建 RAG 聊天机器人的教程，请参阅 [RAG 聊天机器人]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/chatbots/rag-chatbot/)。
- 有关使用对话代理为 OpenSearch Dashboards 构建聊天机器人的教程，请参阅[构建您自己的聊天机器人]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/chatbots/build-chatbot/)。
