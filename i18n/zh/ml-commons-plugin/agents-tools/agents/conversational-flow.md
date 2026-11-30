---
layout: default
title: 对话流程代理
has_children: false
has_toc: false
nav_order: 20
parent: 代理
grand_parent: 代理和工具
---

# 对话流程代理
**2.13 版本引入**
{: .label .label-purple }

类似于[流程代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/flow/)，对话流程代理配置有一组按顺序运行的工具。它们之间的区别在于，对话流程代理将对话存储在索引中，在以下示例中为 `conversation_index`。以下代理运行 `VectorDBTool`，然后运行 `MLModelTool`：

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
        "model_id": "YOUR_TEXT_EMBEDDING_MODEL_ID",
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
        "model_id": "YOUR_LLM_MODEL_ID",
        "prompt": """You are a professional data analyst. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. 

Context:
${parameters.population_knowledge_base.output:-}

${parameters.chat_history:-}

Question: ${parameters.question}"""
      }
    }
  ]
}
```
{% include copy-curl.html %}

有关 Register Agent API 请求字段的更多信息，请参阅[请求正文字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#request-body-fields)。

有关分步教程，请参阅[代理和工具教程]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents-tools-tutorial/)。

## 使用外部 MCP 工具
**3.8 版本引入**
{: .label .label-purple }

对话流程代理可以在固定管道中与 OpenSearch 工具（如 `MLModelTool`）一起调用外部 MCP 服务器工具。配置 `parameters.mcp_connectors` 并使用 `McpStreamableHttpTool` 或 `McpSseTool` 在 `tools` 数组中显式声明每个 MCP 工具。有关设置步骤和示例，请参阅[在流程代理和对话流程代理中使用 MCP 工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/mcp/mcp-connector/#flow-agents-and-conversational-flow-agents)。

## 后续步骤

- 要了解更多关于注册代理的信息，请参阅 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。
- 有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 有关分步教程，请参阅[代理和工具教程]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents-tools-tutorial/)。
- 有关支持的 API，请参阅[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/)。
- 要使用工作流模板创建代理和工具，请参阅 [AI 搜索工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/index/)。
- 有关使用对话流程代理构建 RAG 聊天机器人的教程，请参阅[使用对话流程代理的 RAG 聊天机器人]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/chatbots/rag-conversational-agent/)。
