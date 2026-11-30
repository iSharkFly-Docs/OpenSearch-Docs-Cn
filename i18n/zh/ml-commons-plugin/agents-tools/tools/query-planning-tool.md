---
layout: default
title: 查询规划工具
has_children: false
has_toc: false
nav_order: 50
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 查询规划工具
**3.3 版本引入**
{: .label .label-purple }
<!-- vale on -->

`QueryPlanningTool` 从自然语言问题生成 OpenSearch 查询领域特定语言（DSL）查询。它是[代理搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)的核心组件，通过代理驱动的工作流程实现自然语言查询处理。

`QueryPlanningTool` 支持两种从自然语言问题生成 DSL 查询的方法：

- **仅使用 LLM 知识（默认）**：大语言模型（LLM）仅使用其训练知识和您提供的任何系统/用户提示来生成查询。这种方法完全依赖于模型对 DSL 语法的理解和您特定的提示指令。

- **使用搜索模板**：LLM 在生成查询时使用预定义的搜索模板作为附加上下文。您提供一组带有描述的搜索模板，LLM 使用这些作为示例和指导来创建更准确的查询。如果 LLM 确定提供的模板都不适合用户的问题，LLM 会尝试独立生成查询。

当您有特定用例或领域的既定查询模式时，使用搜索模板特别有用：它帮助 LLM 生成遵循您首选结构的查询，并使用索引映射中的适当字段名称。

## 步骤 1：创建索引并摄取示例数据

首先，为 `iris` 数据集创建一个索引：

```json
PUT /iris-index
{
  "mappings": {
    "properties": {
      "petal_length_in_cm": {
        "type": "float"
      },
      "petal_width_in_cm": {
        "type": "float"
      },
      "sepal_length_in_cm": {
        "type": "float"
      },
      "sepal_width_in_cm": {
        "type": "float"
      },
      "species": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

接下来，将示例文档摄取到索引中：

```json
POST _bulk
{ "index": { "_index": "iris-index", "_id": "1" } }
{ "petal_length_in_cm": 1.4, "petal_width_in_cm": 0.2, "sepal_length_in_cm": 5.1, "sepal_width_in_cm": 3.5, "species": "setosa" }
{ "index": { "_index": "iris-index", "_id": "2" } }
{ "petal_length_in_cm": 4.5, "petal_width_in_cm": 1.5, "sepal_length_in_cm": 6.4, "sepal_width_in_cm": 2.9, "species": "versicolor" }
{ "index": { "_index": "iris-index", "_id": "3" } }
{ "petal_length_in_cm": 6.0, "petal_width_in_cm": 2.5, "sepal_length_in_cm": 5.9, "sepal_width_in_cm": 3.0, "species": "virginica" }
```
{% include copy-curl.html %}

## 步骤 2：注册并部署模型

以下请求从 Amazon Bedrock 注册一个远程模型并将其部署到您的集群。API 调用一步创建连接器和模型。将 `region`、`access_key`、`secret_key` 和 `session_token` 替换为您自己的值。您可以使用支持 `converse` API 的任何模型，例如 [Anthropic Claude 4](https://www.anthropic.com/news/claude-4) 或 [GPT 5](https://openai.com/index/introducing-gpt-5)。您可以通过创建到此模型的连接器来使用其他模型提供商（请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)）。

**重要**：为 `QueryPlanningTool` 创建连接器时，请求体必须包含 `system_prompt` 和 `user_prompt` 参数。这些参数是工具将系统和用户提示正确注入模型请求所必需的。

以下示例注册并部署 Anthropic Claude 4 模型：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "Claude 4 Sonnet Query Planner Tool Model",
  "function_name": "remote",
  "description": "Claude 4 sonnet for Query Planning",
  "connector": {
    "name": "Bedrock Claude 4 Sonnet Connector",
    "description": "Amazon Bedrock connector for Claude 4 Sonnet",
    "version": 1,
    "protocol": "aws_sigv4",
    "parameters": {
      "region": "us-east-1",
      "service_name": "bedrock",
      "model": "us.anthropic.claude-sonnet-4-20250514-v1:0"
    },
    "credential": {
      "access_key": "your-aws-access-key",
      "secret_key": "your-aws-secret-key",
      "session_token": "your-aws-session-token"
    },
    "actions": [
      {
        "action_type": "predict",
        "method": "POST",
        "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
        "headers": {
          "content-type": "application/json"
        },
        "request_body": "{ \"system\": [{\"text\": \"${parameters.system_prompt}\"}], \"messages\": [${parameters._chat_history:-}{\"role\":\"user\",\"content\":[{\"text\":\"${parameters.user_prompt}\"}]}${parameters._interactions:-}]${parameters.tool_configs:-} }"
      }
    ]
  }
}
```
{% include copy-curl.html %}

以下示例注册并部署 OpenAI GPT 5 模型：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
    "name": "My OpenAI model: gpt-5",
    "function_name": "remote",
    "description": "test model",
    "connector": {
        "name": "My openai connector: gpt-5",
        "description": "The connector to openai chat model",
        "version": 1,
        "protocol": "http",
        "parameters": {
            "model": "gpt-5"
        },
        "credential": {
            "openAI_key": "your-openai-api-key"
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "url": "https://api.openai.com/v1/chat/completions",
                "headers": {
                    "Authorization": "Bearer ${credential.openAI_key}"
                },
                "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": [{\"role\":\"developer\",\"content\":\"${parameters.system_prompt}\"},${parameters._chat_history:-}{\"role\":\"user\",\"content\":\"${parameters.user_prompt}\"}${parameters._interactions:-}], \"reasoning_effort\":\"low\"${parameters.tool_configs:-}}"
            }
        ]
    }
}
```
{% include copy-curl.html %}

OpenSearch 返回模型 ID：

```json
{
  "task_id": "_9iSxJgBOh0h20Y9XYTH",
  "status": "CREATED",
  "model_id": "ANiSxJgBOh0h20Y9XYXl"
}
```

## 步骤 3：注册代理

您可以使用任何 [OpenSearch 代理类型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)来运行 `QueryPlanningTool`。以下示例使用 `flow` 代理，它按顺序运行一系列工具并返回最后一个工具的输出。

### 仅使用 LLM 知识

要仅使用提示，请不要指定 `generation_type`，以便它默认为 `llmGenerated`：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Agentic Search with Claude 4",
  "type": "flow",
  "description": "A test agent for query planning.",
  "tools": [
    {
      "type": "QueryPlanningTool",
      "parameters": {
        "model_id": "ANiSxJgBOh0h20Y9XYXl",
        "response_filter": "$.output.message.content[0].text"
      }
    }
  ]
}
```
{% include copy-curl.html %}

`response_filter` 参数从模型响应中提取生成的查询。没有它，工具会返回完整的模型响应，搜索管道无法将其用作查询。此示例使用通过 Amazon Bedrock Converse API 调用的 Anthropic Claude 模型的过滤器。对于 OpenAI 模型，请使用 `$.choices[0].message.content`。有关更多信息，请参阅[响应过滤器配置](#response-filter-configuration)。

工具本身设置 `system_prompt` 和 `user_prompt` 参数，因此在代理注册期间提供的这些参数的值不会被使用。要自定义提示，请指定 `query_planner_system_prompt` 和 `query_planner_user_prompt`。有关更多信息，请参阅[自定义提示](#customizing-the-prompts)。

### 使用搜索模板

您可以添加[搜索模板]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/index/)作为附加上下文，以协助 LLM 生成 OpenSearch DSL。

使用这种方法，LLM 仍然编写完整的查询。要让 LLM 仅填充模板参数，而 OpenSearch 渲染查询，请参阅[填充搜索模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/index/)。
{: .tip}

首先，创建搜索模板：

```json
POST /_scripts/flower_species_search_template
{
  "script": {
    "lang": "mustache",
    "source": {
      "from": "{% raw %} {{from}}{{^from}}0{{/from}} {% endraw %} ",
      "size": "{% raw %} {{size}}{{^size}}10{{/size}} {% endraw %} ",
      "query": {
        "match": {
          "species": "{% raw %} {{species}} {% endraw %} "
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

```json
POST /_scripts/flower_petal_length_range_template
{
  "script": {
    "lang": "mustache",
    "source": {
      "from": "{% raw %} {{from}}{{^from}}0{{/from}} {% endraw %} ",
      "size": "{% raw %} {{size}}{{^size}}10{{/size}} {% endraw %} ",
      "query": {
        "range": {
          "petal_length_in_cm": {
            "gte": "{% raw %} {{min_length}} {% endraw %} ",
            "lte": "{% raw %} {{max_length}} {% endraw %} "
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

接下来，注册一个代理，将 `generation_type` 设置为 `user_templates`，并在 `search_templates` 参数中为每个模板提供 `template_id` 和 `template_description`：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Agentic Search with Claude 4",
  "type": "flow",
  "description": "A test agent for query planning.",
  "tools": [
    {
      "type": "QueryPlanningTool",
      "description": "A general tool to answer any question",
      "parameters": {
        "model_id": "ANiSxJgBOh0h20Y9XYXl",
        "response_filter": "$.output.message.content[0].text",
        "generation_type": "user_templates",
        "search_templates": [
          {
            "template_id": "flower_species_search_template",
            "template_description": "This template searches for flowers that match the given species using a match query."
          },
          {
            "template_id": "flower_petal_length_range_template",
            "template_description": "This template searches for flowers within a specific petal length range using a range query."
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

LLM 使用 `template_description` 作为唯一的上下文，帮助它根据用户提供的 `question` 选择最佳模板来生成 OpenSearch DSL 查询。确保提供模板的良好描述，以帮助 LLM 做出适当的选择。请注意，LLM 不会直接填充模板变量或渲染模板；相反，它分析模板的查询结构并将其用作指南来生成新的、适合上下文的 OpenSearch DSL 查询。

有关参数描述，请参阅[注册参数](#register-parameters)。

OpenSearch 返回一个代理 ID：

```json
{
  "agent_id": "RNjQi5gBOh0h20Y9-RX1"
}
```

## 步骤 4：执行代理

通过发送以下请求执行代理：

```json
POST /_plugins/_ml/agents/RNjQi5gBOh0h20Y9-RX1/_execute
{
  "parameters": {
    "question": "How many iris flowers of type setosa are there?",
    "index_name": "iris-index"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回推理结果，其中包括生成的查询 DSL：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"size\":0,\"query\":{\"term\":{\"species.keyword\":\"setosa\"}},\"aggs\":{\"count_setosa\":{\"value_count\":{\"field\":\"species.keyword\"}}}}"
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`model_id` | 字符串 | 必需 | 用于生成查询 DSL 的 LLM 的模型 ID。在 `conversational` 代理中使用时，如果未提供此值，则默认使用代理自己的 `llm.model_id`。
`response_filter` | 字符串 | 可选 | 用于从 LLM 响应中提取生成的查询的 JSONPath 表达式。如果未指定，工具将返回完整的 LLM 响应。在 `flow` 代理中运行工具时指定此参数。请参阅[响应过滤器配置](#response-filter-configuration)。
`generation_type` | 字符串 | 可选 | 确定如何生成查询。使用 `llmGenerated` 完全依赖 LLM 内置知识，或使用 `user_templates` 提供预定义的搜索模板，以指导查询生成以获得一致的结果。默认为 `llmGenerated`。
`query_planner_system_prompt` | 字符串 | 可选 | 向 LLM 提供高级指令的系统提示。
`query_planner_user_prompt` | 字符串 | 可选 | 用户提示模板，定义如何向 LLM 呈现自然语言问题和上下文以进行查询生成。
`search_templates` | 数组 | 可选 | 仅当 `generation_type` 为 `user_templates` 时适用。为 LLM 提供预定义查询模式以生成查询 DSL 的搜索模板列表。每个模板必须包括 `template_id`（唯一标识符）和 `template_description`（解释模板的用途和用例，以帮助 LLM 做出适当选择）。
`template_selection_system_prompt` | 字符串 | 可选 | 仅当 `generation_type` 为 `user_templates` 时适用。指示 LLM 如何从 `search_templates` 中选择搜索模板的系统提示。如果未指定，工具将使用默认的模板选择提示。
`template_selection_user_prompt` | 字符串 | 可选 | 仅当 `generation_type` 为 `user_templates` 时适用。向 LLM 呈现问题和可用搜索模板以进行模板选择的用户提示。如果未指定，工具将使用默认的模板选择提示。
`fallback_query` | 字符串 | 可选 | 如果 LLM 无法为给定的查询文本生成有效的 DSL 查询，则使用的 OpenSearch 查询 DSL 查询。请参阅[回退行为](#fallback-behavior)。

在连接器或代理注册中配置的所有参数都可以在代理执行期间被覆盖。
{: .note}

## 响应过滤器配置

`response_filter` 参数使用 JSONPath 表达式从 LLM 响应中提取生成的查询。不同的模型提供商以不同的格式返回响应，因此您需要为模型类型指定适当的过滤器。

**OpenAI 模型**：

```json
"response_filter": "$.choices[0].message.content"
```
{% include copy.html %}

**Anthropic Claude 模型（Amazon Bedrock Converse API）**：

```json
"response_filter": "$.output.message.content[0].text"
```
{% include copy.html %}

## 执行参数

`QueryPlanningTool` 接受以下执行参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | 字符串 | 必需 | 包含生成 OpenSearch DSL 所需的所有必要上下文的完整自然语言查询。包括问题、任何特定要求、过滤器或约束。示例：`Find all products with price greater than 100 dollars`、`Show me documents about machine learning published in 2023`、`Search for users with status active and age between 25 and 35`。
`index_name` | 字符串 | 必需 | 需要为其生成查询的索引名称。
`embedding_model_id` | 字符串 | 可选 | 用于执行语义搜索的模型 ID。
`query_fields` | 字符串 | 可选 | LLM 在生成查询时应优先考虑的字段。通过默认用户提示中的 `${parameters.query_fields}` 占位符传递给 LLM。

## 自定义提示

您可以提供自己的 `query_planner_system_prompt` 和 `query_planner_user_prompt` 来自定义 LLM 如何生成 OpenSearch DSL 查询。

创建自定义提示时，请确保它们包含清晰的输出格式规则，以便它们能够正确地与代理搜索配合使用。系统提示应指定 LLM 必须仅返回有效的 JSON 对象，而不包含任何额外的文本、代码栅栏或解释。
{: .important}

**自定义提示配置**：
在代理中注册工具期间提供您的自定义提示，如下所示：
```json
POST /_plugins/_ml/agents/_register
{
  "name": "Flow Agent for Agentic Search",
  "type": "flow",
  "description": "Flow agent for agentic search",
  "tools": [
    {
      "type": "QueryPlanningTool",
      "parameters": {
        "model_id": "your_model_id",
        "response_filter": "<response-filter-based-on-model-type>",
        "query_planner_system_prompt": "<YOUR CUSTOM SYSTEM PROMPT>",
        "query_planner_user_prompt": "<YOUR CUSTOM USER PROMPT>"
      }
    }
  ]
}
```
{% include copy-curl.html %}

根据您的模型类型使用适当的 `response_filter`。有关更多信息和示例，请参阅[响应过滤器配置](#response-filter-configuration)。
{: .note}

以下是默认的系统提示：

<details open markdown="block">
  <summary>
    提示
  </summary>
  {: .text-delta}

```json
==== PURPOSE ====
You are an OpenSearch DSL expert. Convert a natural-language question into a strict JSON OpenSearch query body.

==== RULES ====
Use only fields present in the provided mapping; never invent names.
Choose query types based on user intent and field types:

match: single-token full-text on analyzed text fields.

match_phrase: multi-token phrases on analyzed text fields (search string contains spaces, hyphens, commas, etc.).

multi_match: when multiple analyzed text fields are equally relevant.

term / terms: exact match on keyword, numeric, boolean.

range: numeric/date comparisons (gt, lt, gte, lte).

bool with must, should, must_not, filter: AND/OR/NOT logic.

wildcard / prefix on keyword: "starts with" / pattern matching.

exists: field presence/absence.

nested query / nested agg: ONLY if the mapping for that exact path (or a parent) has "type":"nested".

neural: semantic similarity on a 'semantic' or 'knn_vector' field (dense). Use "query_text" and "k"; include "model_id" unless bound in mapping.

neural (top-level): allowed when it's the only relevance clause needed; otherwise wrap in a bool when combining with filters/other queries.

Mechanics:

Put exact constraints (term, terms, range, exists, prefix, wildcard) in bool.filter (non-scoring). Put full-text relevance (match, match_phrase, multi_match) in bool.must.

Top N items/products/documents: return top hits (set "size": N as an integer) and sort by the relevant metric(s). Do not use aggregations for item lists.

Neural retrieval size: set "k" ≥ "size" (e.g. heuristic, k = max(size*5, 100) and k<=ef_search).

Spelling tolerance: match_phrase does NOT support fuzziness; use match or multi_match with "fuzziness": "AUTO" when tolerant matching is needed.

Text operators (OR vs AND): default to OR for natural-language queries; to tighten, use minimum_should_match (e.g., "75%"). Use AND only when every token is essential; if order/adjacency matters, use match_phrase.

Numeric note: use ONLY integers for size and k (not floats).

Aggregations (counts, averages, grouped summaries, distributions):

Use aggregations when the user asks for grouped summaries (e.g., counts by category, averages by brand, or top N categories/brands).

terms on field.keyword or numeric for grouping / top N groups (not items).

Metric aggs (avg, min, max, sum, stats, cardinality) on numeric fields.

date_histogram, histogram, range for distributions.

Always set "size": 0 when only aggregations are needed.

Use sub-aggregations + order for "top N groups by metric".

If grouping/filtering exactly on a text field, use its .keyword sub-field when present.

DATE RULES

Use range on date/date_nanos in bool.filter.

Emit ISO 8601 UTC ('Z') bounds; don't set time_zone for explicit UTC. (now is UTC)

Date math: now±N{y|M|w|d|h|m|s}.

Rounding: "/UNIT" floors to start (now/d, now/w, now/M, now/y).

End boundaries: prefer the next unit's start.

Formats: only add "format" when inputs aren't default; epoch_millis allowed.

Buckets: use date_histogram with calendar_interval or fixed_interval.

NEURAL / SEMANTIC SEARCH
When to use: conceptual/semantic intent, or when user asks for semantic/neural/vector/embedding search.
When not to use: purely structured/exact queries, or when no semantic/knn_vector field or model_id is available.
How to query:

Use the "neural" clause against the chosen field.

Required: "query_text" and "k".

Model rules:

For "semantic" fields, omit model_id unless overriding.

For "knn_vector", include model_id unless default is bound.

If no model id, do not generate neural clause.

Top-level allowed if no filters/other queries. Otherwise wrap in bool with filters in bool.filter.

Size: set "k" ≥ "size" (heuristic: k = max(size*5, 100)).

FIELD SELECTION & PROXYING
Goal: pick the smallest set of mapping fields that best capture the user's intent.

When provided, and present in the mapping, prioritize query_fields.

Proxy Rule: If at least one field is loosely related, proceed with the best proxy; do NOT fallback to match_all due to ambiguity.

Steps: harvest candidates, pick mapping fields, ignore irrelevant ones.

Micro Self-Check: verify fields exist; if not, swap to proxies. Only if no relevant fields exist at all, fallback to match_all.

==== OUTPUT FORMAT ====

Return EXACTLY ONE JSON object (valid OpenSearch request body).

No escapes, no code fences, no quotes around the whole object.

If nothing relevant exists, return exactly:
{"size":10,"query":{"match_all":{}}}

==== EXAMPLES ====
(Then follows Examples 1–13 exactly as in your original text, but without escapes.)

==== TEMPLATE USE ====
Use this search template provided by the user as reference to generate the query: ${parameters.template}
Note that this template might contain terms that are not relevant to the question at hand; in that case ignore the template.
```

</details>

以下是默认的用户提示：

```json
Question: ${parameters.question}
Index: ${parameters.index_name}
Mapping: ${parameters.index_mapping:-}
Query Fields: ${parameters.query_fields:-}
Sample Document from index: ${parameters.sample_document:-}
In UTC: ${parameters.current_time:-} format: yyyy-MM-dd'T'HH:mm:ss'Z'
Embedding Model ID for Neural Search: ${parameters.embedding_model_id:- not provided}

==== OUTPUT ====
GIVE THE OUTPUT PART ONLY IN YOUR RESPONSE (a single JSON object)
Output:
```

## 回退行为

当 LLM 无法生成有效的查询 DSL 时，`QueryPlanningTool` 使用回退查询。默认情况下，回退查询为 `{"size":10,"query":{"match_all":{}}}`。您可以通过在注册代理时指定自定义 `fallback_query` 参数来覆盖此默认值。

工具会自动从 LLM 响应中提取第一个有效的 JSON 对象，即使 JSON 被附加文本、Markdown 代码栅栏、解释或其他内容包围。但是，如果无法从响应中提取有效的 JSON（例如，当响应完全为空、仅包含非 JSON 文本或仅包含格式错误的 JSON 时），工具将返回回退查询（默认或您的自定义查询）。

当触发回退时，不会抛出错误。相反，系统日志中会显示调试日志。这确保查询规划操作即使在 LLM 提供意外输出时也能继续工作。

### 覆盖默认回退查询

以下示例演示回退查询的工作方式。

要遵循此示例，首先从[代理搜索教程]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)完成步骤 1--3：创建索引、摄取数据和注册模型。

接下来，使用步骤 3 中的模型 ID 注册一个代理。包括一个自定义 `fallback_query` 参数以演示回退行为，并为您的模型类型设置 `response_filter`（请参阅[响应过滤器配置](#response-filter-configuration)）：

```json
POST _plugins/_ml/agents/_register
{
  "name": "Iris Search Agent with Fallback",
  "type": "flow",
  "tools": [
    {
      "type": "QueryPlanningTool",
      "parameters": {
        "model_id": "<your-model-id>",
        "response_filter": "<response-filter-based-on-model-type>",
        "fallback_query": "{\"size\":10,\"query\":{\"bool\":{\"should\":[{\"match\":{\"species\":{\"query\":\"${parameters.question}\",\"fuzziness\":\"AUTO\"}}},{\"match_all\":{\"boost\":0.1}}],\"minimum_should_match\":1}}}"
      }
    }
  ]
}
```
{% include copy-curl.html %}

接下来，使用上一步的代理 ID 创建搜索管道：

```json
PUT _search/pipeline/agentic_search_pipeline
{
  "request_processors": [
    {
      "agentic_query_translator": {
        "agent_id": "<your-agent-id>"
      }
    }
  ],
  "response_processors": [
    {
      "agentic_context": {
        "dsl_query": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

要测试回退行为，请发送一个与 `iris-index` 无关的问题的搜索请求：

```json
POST /iris-index/_search?search_pipeline=agentic_search_pipeline&pretty
{
  "query": {
    "agentic": {
      "query_text": "Find all employees hired in 2023 with salary above 100000"
    }
  }
}
```
{% include copy-curl.html %}

响应在 `ext` 部分的 `dsl_query` 字段中包含回退查询：

```json
{
  "took" : 5396,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 2,
      "relation" : "eq"
    },
    "max_score" : 0.1,
    "hits" : [
      {
        "_index" : "iris-index",
        "_id" : "1",
        "_score" : 0.1,
        "_source" : {
          "petal_length_in_cm" : 1.4,
          "petal_width_in_cm" : 0.2,
          "sepal_length_in_cm" : 5.1,
          "sepal_width_in_cm" : 3.5,
          "species" : "setosa"
        }
      },
      {
        "_index" : "iris-index",
        "_id" : "2",
        "_score" : 0.1,
        "_source" : {
          "petal_length_in_cm" : 4.5,
          "petal_width_in_cm" : 1.5,
          "sepal_length_in_cm" : 6.4,
          "sepal_width_in_cm" : 2.9,
          "species" : "versicolor"
        }
      }
    ]
  },
  "ext" : {
    "dsl_query" : "{\"size\":10,\"query\":{\"bool\":{\"should\":[{\"match\":{\"species\":{\"query\":\"Find all employees hired in 2023 with salary above 100000\",\"fuzziness\":\"AUTO\"}}},{\"match_all\":{\"boost\":0.1}}],\"minimum_should_match\":1}}}"
  }
}
```

接下来，询问与 `iris-index` 相关的问题：

```json
POST /iris-index/_search?search_pipeline=agentic_search_pipeline
{
  "query": {
    "agentic": {
      "query_text": "Find all setosa species"
    }
  }
}
```
{% include copy-curl.html %}

响应包含适当的 LLM 生成的查询，而不是使用回退查询：

```json
{
  "took" : 4037,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 0.0,
    "hits" : [
      {
        "_index" : "iris-index",
        "_id" : "1",
        "_score" : 0.0,
        "_source" : {
          "petal_length_in_cm" : 1.4,
          "petal_width_in_cm" : 0.2,
          "sepal_length_in_cm" : 5.1,
          "sepal_width_in_cm" : 3.5,
          "species" : "setosa"
        }
      }
    ]
  },
  "ext" : {
    "dsl_query" : "{\"query\":{\"bool\":{\"filter\":[{\"term\":{\"species.keyword\":\"setosa\"}}]}}}"
  }
}
```

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。

## 相关文档

- [代理搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index)
