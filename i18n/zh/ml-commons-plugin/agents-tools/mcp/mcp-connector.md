---
layout: default
title: 连接到外部 MCP 服务器
parent: 使用 MCP 工具
grand_parent: 代理和工具
nav_order: 10
---

# 连接到外部 MCP 服务器
**3.0 版本引入**
{: .label .label-purple }

OpenSearch 支持使用[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)的代理工作流。虽然 OpenSearch 提供了用于运行复杂查询的内置工具，但[模型上下文协议（MCP）](https://modelcontextprotocol.io/introduction)能够与外部工具和数据源集成。MCP 是一个开放协议标准，为 AI 模型连接到外部数据源和工具提供了标准化的方式，作为远程 MCP 服务器工具的"通用适配器"。

OpenSearch 支持使用服务器发送事件（SSE）协议或可流式 HTTP 协议的 MCP 服务器。不支持标准输入/输出（`stdio`）协议。
{: .note}

以下示例演示了在代理工作流中使用 MCP 工具。

## 前提条件

在使用 MCP 工具之前，您必须完成以下前提条件。

### 启用 MCP 并配置受信任的连接器端点

- 通过配置 `plugins.ml_commons.mcp_connector_enabled` 设置来启用 MCP 协议。
- 在 `plugins.ml_commons.trusted_connector_endpoints_regex` 设置中配置受信任的连接器端点。出于安全目的，此设置使用正则表达式模式来定义允许哪些 MCP 服务器 URL。您提供的值将替换默认的受信任端点列表，因此还要包括您使用的任何其他连接器的端点，例如[步骤 2](#step-2-register-a-model) 中使用的 OpenAI 端点。

要配置这两个设置，请发送以下请求：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.trusted_connector_endpoints_regex": [
      "<mcp server url>",
      "^https://api\\.openai\\.com/.*$"
    ],
    "plugins.ml_commons.mcp_connector_enabled": "true"
  }
}
```
{% include copy-curl.html %}

### 设置 MCP 服务器

确保您有一个正在运行的 MCP 服务器，该服务器可从您的 OpenSearch 集群访问。

## 步骤 1：创建 MCP 连接器

MCP 连接器存储 MCP 服务器的连接详细信息和凭证。您可以使用 SSE 或可流式 HTTP 进行连接。

要使用 SSE 创建 MCP 连接器，请发送以下请求：

```json
POST /_plugins/_ml/connectors/_create
{
  "name":        "My MCP Connector",
  "description": "Connects to the external MCP server for weather tools",
  "version":     1,
  "protocol":    "mcp_sse",
  "url":         "https://my-mcp-server.domain.com",
  "credential": {
    "mcp_server_key": "THE_MCP_SERVER_API_KEY"
  },
  "parameters":{
    "sse_endpoint": "/sse" 
  },
  "headers": {
    "Authorization": "Bearer ${credential.mcp_server_key}"
  }
}
```
{% include copy-curl.html %}

要使用可流式 HTTP 创建 MCP 连接器，将 `protocol` 设置为 `mcp_streamable_http`。可选地，设置 `parameters.endpoint` 来覆盖默认端点（`/mcp/`）。例如，要连接到 OpenSearch MCP 服务器，将 `parameters.endpoint` 设置为 `/_plugins/_ml/mcp`。不需要 SSE 特定的端点：

```json
POST /_plugins/_ml/connectors/_create
{
  "name":        "My MCP Connector (Streamable HTTP)",
  "description": "Connects to the external MCP server using Streamable HTTP",
  "version":     1,
  "protocol":    "mcp_streamable_http",
  "url":         "https://my-mcp-server.domain.com",
  "credential": {
    "mcp_server_key": "THE_MCP_SERVER_API_KEY"
  },
  "parameters": {
    "endpoint": "/_plugins/_ml/mcp"
  },
  "headers": {
    "Authorization": "Bearer ${credential.mcp_server_key}"
  }
}
```
{% include copy-curl.html %}

下表描述了连接器参数。有关标准连接器参数的更多信息，请参阅[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#request-body-fields)。

| 参数 | 数据类型 | 必需 | 描述 |
|:----------|:---------|:---|:------------|
| `protocol` | String | 是 | 对于 SSE 指定 `mcp_sse`，对于可流式 HTTP 指定 `mcp_streamable_http`。 |
| `url` | String | 是 | MCP 服务器的完整基础 URL，包括协议、主机名和端口（如果不使用默认端口）（例如，`https://my-mcp-server.com:8443`）。 |
| `credential` | Object | 是 | 包含敏感身份验证信息，例如 API 密钥或令牌。存储在此对象中的值可以使用 `${credential.*}` 语法在 `headers` 部分中安全引用。 |
| `parameters` | Object | 否 | 包含 MCP 连接器的配置参数。 |
| `parameters.sse_endpoint` | String | 否 | 仅适用于 SSE。MCP 服务器的 SSE 端点路径。默认为 `/sse`。 |
| `parameters.endpoint` | String | 否 | 仅适用于可流式 HTTP。MCP 服务器端点路径。默认为 `/mcp/`。 |
| `headers` | Object | 否 | 要包含在对 MCP 服务器的请求中的 HTTP 头。对于身份验证头，使用 `${credential.*}` 语法引用 `credential` 对象中的值（例如，`"Authorization": "Bearer ${credential.mcp_server_key}"`）。 |

响应包含连接器 ID：

```json
{
  "connector_id": "NZ2W2ZUBZ_3SyqdOvh2n"
}
```

## 步骤 2：注册模型

使用连接器注册任何外部托管的大型语言模型（LLM）。有关支持的模型列表，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)。

例如，要注册 OpenAI 聊天模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
  "name": "My OpenAI model: gpt-4o-mini",
  "function_name": "remote",
  "description": "Test model registration (this example uses OpenAI, but you can register any model)",
  "connector": {
    "name": "My OpenAI Connector: gpt-4o-mini",
    "description": "Connector for the OpenAI chat model",
    "version": 1,
    "protocol": "http",
    "parameters": {
      "model": "gpt-4o"
    },
    "credential": {
      "openAI_key": "<YOUR_API_KEY>"
    },
    "actions": [
      {
        "action_type": "predict",
        "method": "POST",
        "url": "https://api.openai.com/v1/chat/completions",
        "headers": {
          "Authorization": "Bearer ${credential.openAI_key}"
        },
        "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": [{\"role\":\"developer\",\"content\":\"${parameters.system_instruction}\"},${parameters._chat_history:-}{\"role\":\"user\",\"content\":\"${parameters.prompt}\"}${parameters._interactions:-}], \"tools\": [${parameters._tools:-}],\"parallel_tool_calls\":${parameters.parallel_tool_calls},\"tool_choice\": \"${parameters.tool_choice}\" }"
      }
    ]
  }
}
```
{% include copy-curl.html %}

响应包含模型 ID：

```json
{
  "task_id": "K_iQfpYBjoQOEoSHN3wU",
  "status": "CREATED",
  "model_id": "LPiQfpYBjoQOEoSHN3zH"
}
```

要检查操作的状态，将任务 ID 提供给 [Get ML Task API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/)。一旦注册完成，任务 `state` 将变为 `COMPLETED`。

## 步骤 3：注册用于访问 MCP 工具的代理

下表列出了支持 MCP 工具的代理类型。

| 代理类型 | MCP 集成 |
|:---|:---|
| [`conversational`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational/) | LLM 在运行时选择 MCP 工具。 |
| [`plan_execute_and_reflect`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/plan-execute-reflect/) | LLM 在运行时选择 MCP 工具。 |
| [`flow`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/flow/) | MCP 工具以固定的管道顺序运行。 |
| [`conversational_flow`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational-flow/) | MCP 工具以固定的管道顺序运行，并带有对话记忆。 |

对于所有支持的代理类型，在 `parameters.mcp_connectors` 中包含一个或多个 MCP 连接器。如何配置 `tools` 数组取决于代理类型。

每个连接器必须在 `parameters.mcp_connectors` 数组中指定以下参数。

| 参数 | 数据类型 | 必需 | 描述 | 
|:--- |:--- |:--- |:--- |
| `mcp_connector_id` | String | 是 | MCP 连接器的连接器 ID。 | 
| `tool_filters` | Array | 否 | Java 样式正则表达式数组，指定从 MCP 服务器中哪些工具可供代理使用。如果工具与数组中的至少一个正则表达式匹配，则包含该工具。如果省略或设置为空数组，则连接器暴露的所有工具都可用。使用 `^` 或 `$` 锚点或文字字符串来精确匹配工具名称。例如，`^get_forecast` 匹配任何以"get_forecast"开头的工具，而 `search_indices` 仅匹配"search_indices"。|
| `tool_descriptions` | Array | 否 | 覆盖发送给 LLM 的工具描述的对象数组。每个对象将工具名称（键）映射到替换描述（字符串值）。只有通过 `tool_filters` 评估的工具才能被覆盖。如果工具不存在于连接器上、被 `tool_filters` 排除或具有空白、空或非字符串值，则忽略条目。如果同一工具名称出现在多个对象中，则最后一个值获胜。 |

对于 `conversational` 和 `plan_execute_and_reflect` 代理，MCP 工具从配置的连接器中发现并呈现给 LLM。LLM 在执行期间决定调用哪个 MCP 工具。您不需要在 `tools` 数组中显式列出 MCP 工具，但可以在 MCP 工具旁边包含 OpenSearch 内置工具。

以下示例使用步骤 1 中创建的连接器 ID 注册对话代理。MCP 服务器有两个可用工具（`get_alerts` 和 `get_forecasts`），但只有 `get_alerts` 工具包含在代理的配置中，因为它与指定的正则表达式模式 `^get_alerts$` 匹配：

```json
POST /_plugins/_ml/agents/_register
{
  "name":        "Weather & Search Bot",
  "type":        "conversational",
  "description": "Uses MCP to fetch forecasts and OpenSearch indices",
  "llm": {
    "model_id": "<MODEL_ID_FROM_STEP_2>",
    "parameters": {
      "max_iteration": 5,
      "system_instruction": "You are a helpful assistant.",
      "prompt": "${parameters.question}"
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "openai/v1/chat/completions",
    "mcp_connectors": [
      {
        "mcp_connector_id": "<MCP_CONNECTOR_ID_FROM_STEP_1>",
        "tool_filters": [
          "^get_alerts$"
        ]
      }
    ]
  },
  "tools": [
    { "type": "ListIndexTool" },
    { "type": "SearchIndexTool" }
  ],
  "app_type": "os_chat"
}
```
{% include copy-curl.html %}

响应包含代理 ID：

```json
{
  "agent_id": "LfiXfpYBjoQOEoSH93w7"
}
```

### 覆盖 MCP 工具描述
**3.8 版本引入**
{: .label .label-purple }

每个 MCP 工具都包含一个描述，帮助 LLM 决定何时调用它。要在不修改 MCP 服务器的情况下替换工具的描述，请使用 `tool_descriptions` 参数。当服务器提供的描述太通用、使用内部命名或不匹配代理的域词汇表时，这很有用。

`tool_descriptions` 中的每个条目必须是具有单个键值对的 JSON 对象：MCP 工具名称和覆盖描述字符串。您可以通过向数组添加多个对象来指定多个覆盖。

以下示例注册一个代理，该代理仅暴露 `get_alerts` 工具（使用 `tool_filters`）并用代理特定的指导替换其描述：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Weather & Search Bot",
  "type": "conversational",
  "description": "Uses MCP to fetch forecasts and OpenSearch indices",
  "llm": {
    "model_id": "<MODEL_ID_FROM_STEP_2>",
    "parameters": {
      "max_iteration": 5
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "openai/v1/chat/completions",
    "mcp_connectors": [
      {
        "mcp_connector_id": "<MCP_CONNECTOR_ID_FROM_STEP_1>",
        "tool_filters": [
          "^get_alerts$"
        ],
        "tool_descriptions": [
          {
            "get_alerts": "Fetch active weather alerts for a US state. Use when the user asks about warnings or advisories."
          }
        ]
      }
    ]
  },
  "tools": [
    { "type": "ListIndexTool" }
  ],
  "app_type": "os_chat"
}
```
{% include copy-curl.html %}

要在不应用 `tool_filters` 的情况下覆盖多个工具的描述，请省略 `tool_filters` 参数或将其设置为空数组，以便所有连接器工具保持可用：

```json
"mcp_connectors": [
  {
    "mcp_connector_id": "<MCP_CONNECTOR_ID_FROM_STEP_1>",
    "tool_descriptions": [
      { "get_alerts": "Fetch active weather alerts for a US state." },
      { "get_forecast": "Fetch a multi-day weather forecast for a city." }
    ]
  }
]
```

连接器未暴露或 `tool_filters` 排除的工具名称的覆盖无效。对于没有有效覆盖的任何工具，代理继续使用 MCP 服务器的原始描述。

### 流代理和对话流代理
**3.8 版本引入**
{: .label .label-purple }

对于 [`flow`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/flow/) 和 [`conversational_flow`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational-flow/) 代理，MCP 工具以 `tools` 数组中定义的固定顺序运行。您必须显式声明每个 MCP 工具，并将工具 `type` 与连接器协议匹配。

| 连接器协议 | MCP 工具 `type` |
|:---|:---|
| `mcp_streamable_http` | `McpStreamableHttpTool` |
| `mcp_sse` | `McpSseTool` |

`tools` 数组中的每个 MCP 工具条目支持以下字段。

| 字段 | 数据类型 | 必需 | 描述 |
|:---|:---|:---|:---|
| `name` | String | 是 | MCP 服务器工具名称。必须与配置的连接器暴露的工具匹配。用于输出链接（例如，`${parameters.get_simple_price.output}`）。 |
| `type` | String | 是 | `McpStreamableHttpTool` 或 `McpSseTool`，与连接器协议匹配。 |
| `description` | String | 否 | 工具的描述。如果省略，OpenSearch 在可用时使用 MCP 服务器的描述。 |
| `parameters.input` | String | 是 | 工具输入负载，通常是传递给 MCP 服务器工具的 JSON 字符串。 |

您可以在同一管道中混合 MCP 工具与 OpenSearch 工具（例如 `MLModelTool`）。可以使用 `${parameters.<tool_name>.output}` 将一个步骤的输出传递给下一个步骤。

如果 MCP 工具在 `tools` 中列出，但配置的连接器无法使用，则代理执行失败，并显示指示该工具不可用的错误。如果多个 MCP 连接器暴露同名的工具，OpenSearch 使用 `mcp_connectors` 数组中第一个匹配连接器的工具。

在注册流或对话流代理之前，使用 [List Connector MCP Tools API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/mcp-client-apis/list-connector-mcp-tools/) 从您的 MCP 连接器发现工具名称、类型、描述和输入模式。在代理中配置 MCP 工具时，使用响应中的 `name` 和 `type` 值，并从每个工具的 `input_schema` 构建 `parameters.input` JSON 字符串。

以下示例注册一个 `flow` 代理，该代理依次调用 `search_documents` 和 `get_weather`，然后使用 `MLModelTool` 总结结果：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Research and weather flow agent",
  "type": "flow",
  "description": "Flow agent using MCP tools in a fixed order",
  "parameters": {
    "mcp_connectors": [
      {
        "mcp_connector_id": "<MCP_CONNECTOR_ID_FROM_STEP_1>"
      }
    ]
  },
  "tools": [
    {
      "name": "search_documents",
      "type": "McpStreamableHttpTool",
      "description": "Search a document repository for relevant content.",
      "parameters": {
        "input": "{\"query\":\"OpenSearch agentic search\",\"limit\":5}"
      }
    },
    {
      "name": "get_weather",
      "type": "McpStreamableHttpTool",
      "description": "Retrieve current weather conditions for a specified location.",
      "parameters": {
        "input": "{\"location\":\"Seattle\",\"units\":\"celsius\"}"
      }
    },
    {
      "name": "summarize_results",
      "type": "MLModelTool",
      "description": "Summarize MCP tool outputs",
      "parameters": {
        "model_id": "<MODEL_ID_FROM_STEP_2>",
        "prompt": "You are a research assistant.\n\nDocument search results:\n${parameters.search_documents.output}\n\nWeather:\n${parameters.get_weather.output}\n\nProvide a brief summary of the findings."
      }
    }
  ]
}
```
{% include copy-curl.html %}

要使用带有对话记忆的相同 MCP 管道，将 `type` 设置为 `conversational_flow` 并在与 `parameters` 和 `tools` 相同级别添加 `memory` 块：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Research and weather conversational flow agent",
  "type": "conversational_flow",
  "description": "Conversational flow agent using MCP tools in a fixed order",
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "mcp_connectors": [
      {
        "mcp_connector_id": "<MCP_CONNECTOR_ID_FROM_STEP_1>"
      }
    ]
  },
  "tools": [
    {
      "name": "search_documents",
      "type": "McpStreamableHttpTool",
      "description": "Search a document repository for relevant content.",
      "parameters": {
        "input": "{\"query\":\"OpenSearch agentic search\",\"limit\":5}"
      }
    },
    {
      "name": "get_weather",
      "type": "McpStreamableHttpTool",
      "description": "Retrieve current weather conditions for a specified location.",
      "parameters": {
        "input": "{\"location\":\"Seattle\",\"units\":\"celsius\"}"
      }
    },
    {
      "name": "summarize_results",
      "type": "MLModelTool",
      "description": "Summarize MCP tool outputs",
      "parameters": {
        "model_id": "<MODEL_ID_FROM_STEP_2>",
        "prompt": "You are a research assistant.\n\nDocument search results:\n${parameters.search_documents.output}\n\nWeather:\n${parameters.get_weather.output}\n\nProvide a brief summary of the findings."
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 步骤 4：运行代理

通过调用 Execute Agent API 并提供用户问题来调用已注册的代理：

```json
POST /_plugins/_ml/agents/{Agent_ID}/_execute
{
  "parameters": {
    "question": "Any weather alerts in Washington",
    "verbose": true
  }
}
```
{% include copy-curl.html %}

代理使用 `tools` 数组中指定的 OpenSearch 工具和从 MCP 服务器选择的工具（基于您的工具过滤器）返回答案：

```json
{
    "inference_results": [
        {
            "output": [
                {
                    "name": "memory_id",
                    "result": "MfiZfpYBjoQOEoSH13wj"
                },
                {
                    "name": "parent_interaction_id",
                    "result": "MviZfpYBjoQOEoSH13xC"
                },
                {
                    "name": "response",
                    "result": "{\"id\":\"chatcmpl-BRRcdxVjkrKG7HjkVWZVwueJSEjgd\",\"object\":\"chat.completion\",\"created\":1.745880735E9,\"model\":\"gpt-4o-2024-08-06\",\"choices\":[{\"index\":0.0,\"message\":{\"role\":\"assistant\",\"tool_calls\":[{\"id\":\"call_yWg0wk4mfE2v8ARebupfbJ87\",\"type\":\"function\",\"function\":{\"name\":\"get_alerts\",\"arguments\":\"{\\\"state\\\":\\\"WA\\\"}\"}}],\"annotations\":[]},\"finish_reason\":\"tool_calls\"}],\"usage\":{\"prompt_tokens\":201.0,\"completion_tokens\":16.0,\"total_tokens\":217.0,\"prompt_tokens_details\":{\"cached_tokens\":0.0,\"audio_tokens\":0.0},\"completion_tokens_details\":{\"reasoning_tokens\":0.0,\"audio_tokens\":0.0,\"accepted_prediction_tokens\":0.0,\"rejected_prediction_tokens\":0.0}},\"service_tier\":\"default\",\"system_fingerprint\":\"fp_f5bdcc3276\"}"
                },
                {
                    "name": "response",
                    "result": "[{\"text\":\"\\nEvent: Wind Advisory\\nArea: Kittitas Valley\\nSeverity: Moderate\\nDescription: * WHAT...Northwest winds 25 to 35 mph with gusts up to 45 mph\\nexpected.\\n\\n* WHERE...Kittitas Valley.\\n\\n* WHEN...From 2 PM to 8 PM PDT Tuesday.\\n\\n* IMPACTS...Gusty winds will blow around unsecured objects. Tree\\nlimbs could be blown down and a few power outages may result.\\nInstructions: Winds this strong can make driving difficult, especially for high\\nprofile vehicles. Use extra caution.\\n\"}]"
                },
                {
                    "name": "response",
                    "result": "There is a Wind Advisory for the Kittitas Valley in Washington. Here are the details:\n\n- **Event:** Wind Advisory\n- **Area:** Kittitas Valley\n- **Severity:** Moderate\n- **Description:** Northwest winds 25 to 35 mph with gusts up to 45 mph expected.\n- **When:** From 2 PM to 8 PM PDT Tuesday.\n- **Impacts:** Gusty winds may blow around unsecured objects, potentially causing tree limbs to fall, and resulting in a few power outages.\n\n**Instructions:** These strong winds can make driving difficult, especially for high-profile vehicles. Use extra caution if you are traveling in the area."
                }
            ]
        }
    ]
}
```

## 其他资源

* 有关 MCP 协议的更多信息，请参阅 [MCP 协议文档](https://modelcontextprotocol.io/introduction)。
* 有关在 Java 中使用 MCP 的信息，请参阅 [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk)。
