---
layout: default
title: 代理上下文
nav_order: 2
has_children: false
parent: 搜索处理器
grand_parent: 搜索管道
---

# 代理上下文处理器
**3.3 版本引入**
{: .label .label-purple }

`agentic_context` 搜索响应处理器将代理执行上下文信息添加到搜索响应扩展中。此处理器与[代理查询翻译器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/agentic-query-translator-processor/)配合使用，以公开代理的查询翻译过程并维护对话连续性：

1. 处理器从管道处理上下文中检索代理上下文信息。
2. 根据处理器配置，它有选择地在响应中包含代理步骤摘要和查询领域特定语言（DSL）查询。
3. 当可用时，始终包含内存 ID 以保持对话连续性。
4. 上下文信息被添加到搜索响应扩展中。
5. 类型验证确保所有上下文属性都是字符串。

此处理器适用于对话代理和流程代理，但可用的上下文信息因代理类型而异。流程代理仅提供 `dsl_query`（生成的 DSL），而对话代理提供 `dsl_query`、`memory_id` 和 `agent_steps_summary`。有关更多信息，请参阅[代理类型]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/#agent-types)。

## 请求正文字段

下表列出了所有可用的请求字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`agent_steps_summary` | 布尔值 | 是否在响应中包含代理的执行步骤摘要。仅适用于对话代理。可选。默认为 `false`。
`dsl_query` | 布尔值 | 是否在响应中包含生成的 DSL 查询。适用于对话代理和流程代理。可选。默认为 `false`。

## 响应字段

启用后，处理器将以下字段添加到搜索响应扩展中。

字段 | 描述
:--- | :---
`agent_steps_summary` | 代理翻译自然语言查询所采取的步骤摘要（当 `agent_steps_summary` 为 `true` 时包含）。仅适用于对话代理。
`memory_id` | 用于跨查询维护上下文的对话内存 ID。仅适用于对话代理。仅当您想继续之前的对话时，才在 `agentic` 查询中提供此参数。
`dsl_query` | 已执行的生成 DSL 查询（当 `dsl_query` 为 `true` 时包含）。适用于对话代理和流程代理。

## 示例

以下示例请求创建一个带有 `agentic_context` 响应处理器的搜索管道：

```json
PUT /_search/pipeline/agentic_pipeline
{
  "request_processors": [
    {
      "agentic_query_translator": {
        "agent_id": "your-agent-id"
      }
    }
  ],
  "response_processors": [
    {
      "agentic_context": {
        "agent_steps_summary": true,
        "dsl_query": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用配置的管道执行搜索：

```json
POST /your-index/_search?search_pipeline=agentic_search_pipeline
{
    "query": {
        "agentic": {
            "query_text": "Show me shoes in white color",
            "memory_id": "your memory id"
        }
    }
}
```
{% include copy-curl.html %}

响应包含代理翻译查询所采取的步骤、内存 ID 和重写的 DSL 查询：

```json
{
  "took": 15,
  "hits": {
    "_shards": {...},
    "hits": [...]
  },
   "ext": {
        "agent_steps_summary": "I have these tools available: [ListIndexTool, IndexMappingTool, query_planner_tool]\\nFirst I used: ListIndexTool — input: \"\"; context gained: \"Discovered products-index which seems relevant for products and pricing context\"\\nSecond I used: IndexMappingTool — input: \"products-index\"; context gained: \"Confirmed presence of category and price fields in products-index\"\\nThird I used: query_planner_tool — qpt.question: \"Show me shoes that cost exactly 100 dollars.\"; index_name_provided: \"products-index\"\\nValidation: qpt output is valid and accurately reflects the request for shoes priced at 100 dollars.",
        "memory_id": "WVhHiJkBnqovov2plcDH",
        "dsl_query": "{\"query\":{\"bool\":{\"filter\":[{\"term\":{\"category\":\"shoes\"}},{\"term\":{\"price\":100.0}}]}}}"
    }
}
```

## 相关文档

- [代理搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)
- [代理查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/agentic/)
- [代理查询翻译器处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/agentic-query-translator-processor/)
