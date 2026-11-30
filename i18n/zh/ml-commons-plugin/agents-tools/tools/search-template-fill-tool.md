---
layout: default
title: 搜索模板填充工具
has_children: false
has_toc: false
nav_order: 105
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 搜索模板填充工具
**3.10 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

`SearchTemplateFillTool` 通过填充注册的代理搜索模板的参数，从自然语言问题生成 OpenSearch 查询领域特定语言（DSL）查询。大语言模型（LLM）仅返回参数值，OpenSearch 将它们渲染到存储的 Mustache 模板中。在以下情况下，工具会回退到 [`QueryPlanningTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/)，后者编写完整的查询：

- `template_ids` 中没有可用于该索引的模板，例如，因为没有为该索引注册模板，或者每个模板的参数架构都为空。
- LLM 设置 `cannot_express` 以指示没有模板可以表达该问题，或者不选择任何模板。
- LLM 响应不包含工具调用、与参数架构不匹配的值或不是候选的模板。
- 渲染的模板不是单个 JSON 对象。

如果读取注册的模板或 LLM 调用失败，工具将返回错误而不回退。

有关完整示例，包括如何存储和注册模板，请参阅[填充搜索模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/index/)。

## 前提条件

在使用工具之前，请完成以下步骤：

1. 将 `plugins.ml_commons.agentic_search_template_enabled` 设置为 `true`。启用多租户时，该工具不可用。
1. 存储一个或多个搜索模板，并使用注册代理搜索模板 API 注册每个模板。有关更多信息，请参阅[注册代理搜索模板 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/register-agentic-search-template/)。
1. 注册一个外部托管的模型，其连接器 `request_body` 包括 `${parameters.tool_configs:-}`、`${parameters.system_prompt}` 以及 `${parameters.user_prompt}` 或 `${parameters.prompt}`。

## 步骤 1：注册流式代理

以下示例注册一个运行 `SearchTemplateFillTool` 的 `flow` 代理：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "template-fill-agent",
  "type": "flow",
  "tools": [
    {
      "type": "SearchTemplateFillTool",
      "parameters": {
        "model_id": "<model_id>",
        "_llm_interface": "bedrock/converse/claude",
        "response_filter": "$.output.message.content[0].text"
      },
      "config": {
        "template_ids": "[\"product_search\",\"similar_search\"]"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 步骤 2：执行代理

通过发送以下请求执行代理：

```json
POST /_plugins/_ml/agents/<agent_id>/_execute
{
  "parameters": {
    "question": "the 2 most expensive footwear shoes",
    "index_name": "products"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回渲染的查询：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"query\":{\"bool\":{\"must\":[{\"match\":{\"title\":\"shoes\"}}],\"filter\":[{\"term\":{\"category\":\"footwear\"}}]}},\"sort\":[{\"price\":\"desc\"}],\"size\":2}"
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可以在工具的 `parameters` 中设置的参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`model_id` | 字符串 | 必需 | 填充模板的 LLM 的模型 ID。回退的 `QueryPlanningTool` 使用相同的模型。
`_llm_interface` | 字符串 | 必需 | 模型的函数调用接口。有效值为 `bedrock/converse/claude`、`openai/v1/chat/completions` 和 `gemini/v1beta/generatecontent`。
`response_filter` | 字符串 | 可选 | 从 LLM 响应中提取生成的查询的 JSONPath 表达式。仅由回退的 `QueryPlanningTool` 使用。请参阅[响应过滤器配置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/#response-filter-configuration)。

所有其他参数都传递给回退的 `QueryPlanningTool`。例如，`fallback_query` 和 `query_planner_system_prompt` 自定义回退。有关更多信息，请参阅[查询规划工具注册参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/#register-parameters)。

下表列出了可以在工具的 `config` 中设置的字段。执行请求无法覆盖这些字段，因此在 `parameters` 中注册带有任一字段的代理会返回错误。

字段 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`template_ids` | 字符串 | 必需 | 代理可以填充的代理搜索模板，作为模板 ID 的 JSON 数组，例如 `"[\"product_search\"]"`，或作为单个模板 ID。模板按列出的顺序提供。仅使用为搜索的索引注册的、具有非空参数架构且用户可以读取其存储脚本的模板，并且最多提供八个模板。
`fallback_enabled` | 字符串 | 可选 | 当工具无法填充模板时，是否回退到 `QueryPlanningTool`。有效值为 `true` 和 `false`。如果为 `false`，工具会返回错误。默认为 `true`。

## 执行参数

下表列出了执行代理时可以提供的参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | 字符串 | 必需 | 自然语言问题。
`index_name` | 字符串 | 必需 | 要搜索的索引名称。为其他索引注册的模板将被跳过。

## 权限

当启用安全插件时，工具以运行搜索的用户身份读取和渲染每个存储的脚本，因此该用户需要 `cluster:admin/script/get` 权限。如果用户无法读取模板的存储脚本，工具不会将该模板提供给 LLM。

## 相关文档

- [填充搜索模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/index/)
- [代理搜索模板 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/index/)
- [查询规划工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/)
- [代理搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)
