---
layout: default
title: Agentic
parent: AI 和向量搜索查询
nav_order: 2
---

# Agentic 查询
**3.2 版本引入**
{: .label .label-purple }

使用 `agentic` 查询以自然语言提问，让 OpenSearch 自动规划和执行检索。`agentic` 查询与预配置的代理配合使用，代理读取问题、规划搜索并返回相关结果。有关代理搜索的更多信息，请参阅 [Agentic search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)。

## 先决条件

在使用 `agentic` 查询之前，您必须满足以下先决条件：

1. 使用 [`QueryPlanningTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/) 配置代理。`QueryPlanningTool` 是从自然语言问题生成查询领域特定语言 (DSL) 查询所必需的。您还可以选择为代理配置其他工具以增强功能。
1. 使用 [`agentic_query_translator` 搜索请求处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/agentic-query-translator-processor/)创建搜索管道。

有关详细的设置说明，请参阅 [Agentic search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)。

## 请求正文字段

`agentic` 查询接受以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`query_text` | String | 必需 | 代理要回答的自然语言问题。
`query_fields` | Array | 可选 | 代理在生成搜索查询时应考虑的索引字段列表。如果省略，代理将根据索引映射和内容推断适用的字段。
`memory_id` | String | 可选 | 仅适用于 `conversational` 代理。提供来自先前响应的内存 ID 以继续具有先前上下文的对话。请参阅 [Using conversational agents for agentic search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agent-converse/)。 |

## 示例

以下示例使用 `agentic` 查询，在 `iris` 数据集中提出关于花卉的自然语言问题。在此示例中，`query_text` 包含自然语言问题，`query_fields` 指定生成查询时要使用的字段，`search-pipeline` 查询参数指定包含代理查询转换器处理器的搜索管道：

```json
GET /iris-index/_search?search_pipeline=agentic-pipeline
{
  "query": {
    "agentic": {
      "query_text": "List all the flowers present",
      "query_fields": ["species", "petal_length_in_cm"]
    }
  }
}
```
{% include copy-curl.html %}

执行时，代理搜索请求执行以下步骤：

1. 将自然语言问题连同索引映射和默认提示发送到大型语言模型 (LLM)。
2. LLM 根据输入生成查询领域特定语言 (DSL) 查询。
3. 生成的 DSL 查询作为搜索请求在 OpenSearch 中执行。
4. 根据生成的查询返回搜索结果。

有关完整示例，请参阅 [Agentic search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)。

## 后续步骤

- 在 [Agentic search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/) 中了解如何配置代理搜索。
- 在 [Agent types]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/#agent-types) 中了解代理类型。
- 了解 [`QueryPlanningTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/query-planning-tool/)。
- 查看 [`agentic_query_translator` 搜索请求处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/agentic-query-translator-processor/)的参考文档。
