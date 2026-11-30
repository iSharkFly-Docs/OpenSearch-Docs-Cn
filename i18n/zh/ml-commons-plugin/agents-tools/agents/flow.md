---
layout: default
title: 流程代理
has_children: false
has_toc: false
nav_order: 10
parent: 代理
grand_parent: 代理和工具
---

# 流程代理
**2.13 版本引入**
{: .label .label-purple }

流程代理配置有一组按顺序运行的工具。例如，以下代理运行 `VectorDBTool`，然后运行 `MLModelTool`。代理协调工具，使一个工具的输出可以成为另一个工具的输入。在此示例中，`VectorDBTool` 查询 k-NN 索引，代理将其输出 `${parameters.VectorDBTool.output}` 与 `${parameters.question}` 一起作为上下文传递给 `MLModelTool`（请参阅 `prompt` 参数）：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_RAG",
  "type": "flow",
  "description": "this is a test agent",
  "tools": [
    {
      "type": "VectorDBTool",
      "parameters": {
        "model_id": "YOUR_TEXT_EMBEDDING_MODEL_ID",
        "index": "my_test_data",
        "embedding_field": "embedding",
        "source_field": ["text"],
        "input": "${parameters.question}"
      }
    },
    {
      "type": "MLModelTool",
      "description": "A general tool to answer any question",
      "parameters": {
        "model_id": "YOUR_LLM_MODEL_ID",
        "prompt": "You are a professional data analyst. You will always answer a question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say you don't know. \n\nContext:\n${parameters.VectorDBTool.output}\n\nQuestion: ${parameters.question}"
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

流程代理可以在固定管道中与 OpenSearch 工具（如 `MLModelTool`）一起调用外部 MCP 服务器工具。配置 `parameters.mcp_connectors` 并使用 `McpStreamableHttpTool` 或 `McpSseTool` 在 `tools` 数组中显式声明每个 MCP 工具。有关设置步骤和示例，请参阅[在流程代理和对话流程代理中使用 MCP 工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/mcp/mcp-connector/#flow-agents-and-conversational-flow-agents)。

## 后续步骤

- 要了解更多关于注册代理的信息，请参阅 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。
- 有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 有关分步教程，请参阅[代理和工具教程]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents-tools-tutorial/)。
- 有关支持的 API，请参阅[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/)。
- 要使用工作流模板创建代理和工具，请参阅 [AI 搜索工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/index/)。
