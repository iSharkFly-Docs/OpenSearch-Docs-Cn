---
layout: default
title: 代理
parent: 代理和工具
has_children: true
has_toc: false
nav_order: 10
redirect_from: 
  - /ml-commons-plugin/agents-tools/agents/
---

# 代理
**2.13 版本引入**
{: .label .label-purple }

_代理_是一个协调器，它使用大型语言模型 (LLM) 来解决问题。在 LLM 推理并决定采取什么行动后，代理协调行动的执行。OpenSearch 支持以下代理类型：

- [_流程代理_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/flow/)：按其配置中指定的顺序依次运行工具。流程代理的工作流程是固定的。适用于检索增强生成 (RAG)。
- [_对话流程代理_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational-flow/)：按其配置中指定的顺序依次运行工具。对话流程代理的工作流程是固定的。存储对话历史，以便用户可以提出后续问题。适用于创建聊天机器人。
- [_对话代理_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational/)：根据可用知识进行推理以提供响应，包括 LLM 知识库和提供给 LLM 的一组工具。LLM 迭代推理以决定采取什么行动，直到获得最终答案或达到迭代限制。存储对话历史，以便用户可以提出后续问题。对话代理的工作流程是可变的，基于后续问题。对于特定问题，使用思维链 (CoT) 过程从配置的工具中选择最佳工具来提供问题的响应。适用于创建采用 RAG 的聊天机器人。
- [_对话代理 V2_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational/#the-conversational_v2-agent-with-full-multimodal-support)：对话代理的增强版本，开箱即用提供内置多模态支持，只需最少的配置。使用标准化接口接受文本、图像、文档和多轮消息历史作为输入，无需自定义连接器设置。返回标准化输出格式以及令牌使用指标。需要[统一注册方法](#unified-registration-method)和[代理记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/)。
- [_计划-执行-反思代理_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/plan-execute-reflect/)：动态计划、执行和完善多步骤工作流以解决复杂任务。在内部，计划-执行-反思代理使用对话代理来执行计划中的每个单独步骤。代理根据工具描述和上下文自动为每个步骤选择最合适的工具。非常适合从迭代推理和自适应执行中受益的长时间运行的探索过程。适用于进行研究或执行根本原因分析 (RCA)。
- [_AG-UI 代理_]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/ag-ui/)：遵循 AG-UI 协议，用于将 AI 代理与前端应用程序集成。通过接受前端上下文和工具，实现 OpenSearch 和 UI 之间的无缝通信，允许代理直接与 UI 组件和应用程序状态交互。适用于交互式仪表板。

## 创建代理

您可以使用两种注册方法创建代理：常规注册方法或统一注册方法。

### 常规注册方法

常规注册方法使用 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)，需要多个步骤才能创建代理：

1. **注册连接器**：创建一个具有复杂 JSON 配置的连接器，包括 `request_body` 和 `url` 参数。
2. **注册模型**：创建一个手动引用步骤 1 中的 `connector_id` 的模型。
3. **注册代理**：通过提供 `model_id`、配置 `_llm_interface` 参数以及将 `question` 映射到 `prompt` 来创建代理。
4. **执行代理**：仅使用受限的基于文本的 `question` 参数执行代理。

### 统一注册方法
**3.5 版本引入**
{: .label .label-purple }

Unified Agent API 通过自动化连接器和模型设置来简化代理创建和执行，从而显著降低了在 OpenSearch 中使用代理的复杂性。Unified Agent API 通过根据 `model` 块配置自动处理模型组创建、连接器配置和模型注册，在单个 API 调用中注册代理：

1. **注册代理**（连接器和模型自动创建）。
2. **使用 `input` 字段执行代理**。

统一注册方法与常规注册方法在以下方面不同。

| 方面 | 常规注册方法 | 统一注册方法 |
| :--- | :--- | :--- |
| **工作流步骤** | 1. 注册连接器<br>2. 注册模型<br>3. 注册代理<br>4. 使用 `question` 参数执行 | 1. 注册代理（自动连接器/模型创建）<br>2. 使用灵活的 `input` 字段执行 |
| **配置复杂性** | 手动连接器配置，包括请求正文、URL 和参数映射 | 自动配置，具有内置验证和默认值 |
| **模型设置** | 在创建代理之前需要单独的模型注册 | 在代理注册期间自动创建模型资源 |
| **模型引用** | 使用 `llm.model_id` 引用预注册的模型 | 使用带有提供程序凭证和配置的 `model` 块 |
| **LLM 接口** | 手动 `_llm_interface` 参数配置 | 从 `model_provider` 自动检测 `_llm_interface` |
| **输入能力** | 仅限于基于文本的 `question` 参数 | 通过增强的执行 API 支持多模态输入（文本、图像、消息） |

#### 支持的模型

支持以下模型：

- 带有 Anthropic Claude 模型的 **Amazon Bedrock Converse API**
- **Google Gemini** 模型
- **OpenAI** 模型

#### 前提条件

Unified Agent API 默认启用。如果 API 被禁用，请通过更新以下集群设置来启用它：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.unified_agent_api_enabled": true
  }
}
```
{% include copy-curl.html %}

如果您计划将 Model Context Protocol (MCP) 连接器与统一代理一起使用，还要启用 MCP 连接器支持：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.mcp_connector_enabled": true
  }
}
```
{% include copy-curl.html %}

#### 示例

以下示例演示了统一注册方法。

**步骤 1：注册代理**

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Conversational Agent",
  "type": "conversational",
  "description": "A conversational agent using OpenAI gpt-4o-mini",
  "model": {
    "model_id": "gpt-4o-mini",
    "model_provider": "openai/v1/chat/completions",
    "credential": {
      "openai_api_key": "sk-your-api-key"
    },
    "model_parameters": {
      "max_tokens": 1000,
      "temperature": 0.7
    }
  }
}
```
{% include copy-curl.html %}

有关完整的注册详细信息、字段定义以及所有模型提供程序的示例，请参阅[统一代理注册]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#unified-agent-registration)。

**步骤 2：执行代理**

```json
POST /_plugins/_ml/agents/{agent_id}/_execute
{
  "input": "What tools do you have access to?"
}
```
{% include copy-curl.html %}

有关执行详细信息和输入格式规范，请参阅[统一代理执行]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#unified-agent-execution)。

#### 限制

以下限制适用于统一注册方法：

- **代理类型**：仅支持 `conversational`、`conversational_v2`、`plan_execute_and_reflect` 和 `AG_UI` 代理。
- **多模态输入**：使用统一注册方法时，基于内容块和消息的输入格式需要 `conversational_v2` 代理。所有其他统一代理类型，包括使用 `conversation_index` 或 `agentic_memory` 的 `conversational` 代理，仅接受纯文本输入。使用常规注册方法时，如果连接器配置为将多模态内容传递给 LLM，则可以支持多模态，输入格式由连接器配置确定。

Unified Agent API 与现有代理完全向后兼容。使用常规注册方法创建的代理继续正常运行。您可以在同一个集群中使用两种注册方法。

使用 Unified Agent API 创建的代理不能更新为使用常规注册方法参数。
{: .note}

## 隐藏代理
**2.13 版本引入**
{: .label .label-purple }

要向最终用户（包括集群管理员）隐藏代理详细信息，您可以注册一个_隐藏_代理。如果代理是隐藏的，非超级管理员用户无权在代理上调用任何[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/index/)，除了 [Execute API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/)。

只有超级管理员用户才能注册隐藏代理。要注册隐藏代理，您首先需要使用[管理员证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#configuring-admin-certificates)进行身份验证：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -XGET 'https://localhost:9200/.opendistro_security/_search'
```
{% include copy.html %}

超级管理员用户创建的所有代理都会自动注册为隐藏代理。只有超级管理员用户才能查看隐藏代理详细信息和删除隐藏代理。
要注册隐藏代理，请向 `_register` 端点发送请求：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -X POST 'https://localhost:9200/_plugins/_ml/agents/_register' -H 'Content-Type: application/json' -d '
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
        "prompt": "You are a professional data analyst. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. \n\nContext:\n${parameters.vector_tool.output}\n\nQuestion: ${parameters.question}"
      }
    }
  ]
}'
```
{% include copy.html %}

## 后续步骤

- 要了解更多关于注册代理的信息，请参阅 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。
- 有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 有关分步教程，请参阅[代理和工具教程]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents-tools-tutorial/)。
- 有关使用计划-执行-反思代理的分步教程，请参阅[构建计划-执行-反思代理]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/)。
- 有关支持的 API，请参阅[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/)。
- 要使用工作流模板创建代理和工具，请参阅 [AI 搜索工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/index/)。
