---
layout: default
title: AG-UI 代理
has_children: false
has_toc: false
nav_order: 50
parent: 代理
grand_parent: 代理和工具
---

# AG-UI 代理
**3.5 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进度的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/) 上的讨论。
{: .warning}

Agent-User Interaction (AG-UI) 代理遵循 [AG-UI 协议](https://docs.ag-ui.com/introduction)，用于将 AI 代理与前端应用程序集成。此实现通过标准化的流式交互和复杂的工具执行，将实时 AI 代理功能直接带入用户界面。

类似于[对话代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational/)，AG-UI 代理配置有大型语言模型 (LLM) 和可选工具。在处理用户输入时，代理使用 LLM 推理请求，同时考虑对话历史和可用的前端上下文。然后代理确定要使用的工具并执行它们以提供适当的响应。

AG-UI 代理可以使用两种类型的工具：
- **后端工具**：向代理注册（如 `ListIndexTool` 或 `SearchIndexTool`），并查询 OpenSearch 数据和执行服务器端操作。
- **前端工具**：在每个请求中提供，允许代理与 UI 交互，例如刷新仪表板、应用过滤器或在页面之间导航。

## 前提条件

在使用 AG-UI 代理之前，您必须通过更新集群设置来启用该功能。需要 `ag_ui_enabled` 和 `stream_enabled` 设置，而 `mcp_connector_enabled`（用于连接到 Model Context Protocol [MCP] 服务器）和 `unified_agent_api_enabled` 是可选的，但建议启用：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.ag_ui_enabled": true,
    "plugins.ml_commons.stream_enabled": true,
    "plugins.ml_commons.mcp_connector_enabled": true,
    "plugins.ml_commons.unified_agent_api_enabled": true
  }
}
```
{% include copy-curl.html %}

## 创建 AG-UI 代理

AG-UI 代理使用统一注册方法，将代理创建简化为单个 API 调用。要注册 AG-UI 代理，请将 `type` 字段设置为 `AG_UI` 并使用 Unified Agent API 配置您的模型。

有关完整的注册说明、字段定义以及所有支持的模型提供程序（Amazon Bedrock、Google Gemini、OpenAI）的示例，请参阅[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#unified-agent-registration)。

<!-- vale off -->
### 示例请求：Amazon Bedrock Converse
<!-- vale on -->

```json
POST /_plugins/_ml/agents/_register
{
  "name": "AG-UI Agent",
  "type": "AG_UI",
  "description": "An AI agent designed for UI interactions with streaming support",
  "model": {
    "model_id": "<MODEL ID>",
    "model_provider": "bedrock/converse",
        "credential": {
          "access_key": "<AWS ACCESS KEY>",
          "secret_key": "<AWS SECRET KEY>",
          "session_token": "<AWS SESSION TOKEN>"
        },
        "model_parameters": {
          "system_prompt": "You are a helpful assistant and an expert in OpenSearch."
        }
  },
  "parameters": {
    "max_iteration": 5,
    "mcp_connectors": [{
        "mcp_connector_id": "<MCP CONNECTOR ID>" 
    }]
  },
  "tools": [{
    "type": "ListIndexTool"
  }],
  "memory": {
    "type": "conversation_index"  
  }
}
```
{% include copy-curl.html %}

<!-- vale off -->
### 示例请求：OpenAI Chat Completion
<!-- vale on -->

```json
POST /_plugins/_ml/agents/_register
{
  "name": "AG-UI Agent",
  "type": "AG_UI",
  "description": "An AI agent designed for UI interactions with streaming support",
  "model": {
    "model_id": "<MODEL ID>",
    "model_provider": "openai/v1/chat/completions",
    "credential": {
      "openai_api_key": "<OPENAI API KEY>"
    },
    "model_parameters": {
      "system_prompt": "You are a helpful assistant and an expert in OpenSearch."
    }
  },
  "parameters": {
    "max_iteration": 50,
    "mcp_connectors": [{
        "mcp_connector_id": "<MCP CONNECTOR ID>"  
    }]
  },
  "tools": [{
    "type": "ListIndexTool"
  }],
  "memory": {
    "type": "conversation_index"  
  }
}
```
{% include copy-curl.html %}

## 执行代理流

AG-UI 代理使用专为前端应用程序设计的专用执行协议。与使用 `input` 字段的常规代理执行（[Execute Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/)）不同，AG-UI 代理使用 AG-UI 协议格式，包括前端上下文、工具和流式响应。

### AG-UI 协议格式

AG-UI 执行遵循 [AG-UI 协议](https://docs.ag-ui.com/introduction)规范，提供前端应用程序和 AI 代理之间的结构化通信。该协议包括对话线程、前端工具集成和实时流式响应。

有关输入格式规范的更多信息，请参阅 AG-UI 文档中的 [RunAgentInput](https://docs.ag-ui.com/sdk/js/core/types#runagentinput)。

### 请求字段

下表列出了请求字段。

| 字段 | 数据类型 | 必需/可选 | 说明 |
| :--- | :--- | :--- | :--- |
| `threadId` | String | 必需 | 对话线程的唯一标识符，由前端生成。用于在多个请求之间维护对话连续性并启用对话记忆。 |
| `runId` | String | 必需 | 此线程内此特定执行的唯一标识符，由前端生成。每个新请求应该有一个新的 `runId`。 |
| `state` | Object | 必需 | 代理会话的当前内部状态。可以存储工作流状态、用户偏好或在同一运行中跨工具调用持久化的会话特定数据。 |
| `messages` | Array | 必需 | 对话消息数组，包括用户输入和之前的助手响应。每条消息都有一个 `id`、`role`（user/assistant）和 `content`。 |
| `tools` | Array | 必需 | 代理可以调用以与 UI 交互的前端特定工具数组。每个工具包括 `name`、`description` 和 `parameters` 模式，定义代理如何调用 UI 操作。 |
| `context` | Array | 必需 | 向代理提供当前应用程序状态的上下文对象数组。包括活动仪表板、应用的过滤器、时间范围等信息，或帮助代理理解用户当前情况的任何相关 UI 上下文。 |
| `forwardedProps` | Object | 必需 | 从前端应用程序转发的其他属性，例如用户身份验证详细信息、权限、应用程序配置或代理操作所需的其他元数据。 |

#### 示例请求

以下示例展示了如何使用 AG-UI 协议格式执行 AG-UI 代理，包括前端工具、对话上下文和应用程序状态：

```json
POST /_plugins/_ml/agents/{agent_id}/_execute/stream
{
    "threadId": "thread-xxxxx",
    "runId": "run-xxxxx",
    "messages": [
        {
            "id": "msg-xxxxx",
            "role": "user",
            "content": "hello"
        }
    ],
    "tools": [
        {
            "name": "frontend_tool_example",
            "description": "This is a frontend tool",
            "parameters": {
                ...
            }
        }
    ],
    "context": [
        {
            "description": "Page context example",
            "value": "{\"appId\":\"example\",\"timeRange\":{\"from\":\"now-15m\",\"to\":\"now\"},\"query\":{\"query\":\"example\",\"language\":\"PPL\"}}"
        }
    ],
    "state": {},
    "forwardedProps": {}
}
```
{% include copy-curl.html %}

### 示例响应

AG-UI 代理返回服务器发送事件 (SSE)，允许前端在代理处理请求时提供实时反馈：

```json
data: {"type":"RUN_STARTED","timestamp":1234567890,"threadId":"thread-xxxxx","runId":"run-xxxxx"}

data: {"type":"TEXT_MESSAGE_START","timestamp":1234567890,"messageId":"msg-xxxxx","role":"assistant"}

data: {"type":"TEXT_MESSAGE_CONTENT","timestamp":1234567890,"messageId":"msg-xxxxx","delta":"Response text here"}

data: {"type":"TEXT_MESSAGE_END","timestamp":1234567890,"messageId":"msg-xxxxx"}

data: {"type":"TOOL_CALL_START","timestamp":1234567890,"toolCallId":"tool-xxxxx","toolCallName":"frontend_tool_example"}

data: {"type":"TOOL_CALL_ARGS","timestamp":1234567890,"toolCallId":"tool-xxxxx","delta":"{\"param\":\"value\"}"}

data: {"type":"TOOL_CALL_END","timestamp":1234567890,"toolCallId":"tool-xxxxx"}

data: {"type":"RUN_FINISHED","timestamp":1234567890,"threadId":"thread-xxxxx","runId":"run-xxxxx"}
```

### 响应字段

每个 SSE 包含以下字段。

| 字段 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `type` | String | 事件类型。 |
| `timestamp` | Long | Unix 时间戳，以毫秒为单位，表示事件生成的时间。 |
| `threadId` | String | 请求中的对话线程 ID。 |
| `runId` | String | 请求中的运行 ID。 |
| `messageId` | String | 消息的唯一标识符（存在于消息事件中）。 |
| `role` | String | 消息发送者的角色，通常为 "assistant"（存在于消息开始事件中）。 |
| `delta` | String | 流式文本或工具参数的增量内容（存在于内容/参数事件中）。 |
| `toolCallId` | String | 工具调用的唯一标识符（存在于工具调用事件中）。 |
| `toolCallName` | String | 正在调用的工具的名称（存在于工具调用开始事件中）。 |

### 事件类型

AG-UI 代理在 `type` 字段中返回具有以下事件类型的 SSE。

| 事件类型 | 说明 |
| :--- | :--- |
| `RUN_STARTED` | 表示运行的开始 |
| `TEXT_MESSAGE_START` | 标记助手消息的开始 |
| `TEXT_MESSAGE_CONTENT` | 包含增量文本内容（流式） |
| `TEXT_MESSAGE_END` | 标记助手消息的结束 |
| `TOOL_CALL_START` | 表示工具调用的开始 |
| `TOOL_CALL_ARGS` | 包含增量工具调用参数 |
| `TOOL_CALL_END` | 标记工具调用的结束 |
| `RUN_FINISHED` | 表示运行的完成 |

## 跟踪令牌使用情况
**3.6 版本引入**
{: .label .label-purple }

AG-UI 代理支持令牌使用跟踪，它为代理执行期间每次 LLM 调用提供有关令牌消耗的详细指标。令牌使用情况作为流式事件序列的一部分提供。

对于 AG-UI 代理，令牌使用跟踪在代理注册期间通过在 `parameters` 字段中设置 `"include_token_usage": true` 来启用。这适用于统一注册方法（新接口）和常规注册方法（旧接口）。一旦代理注册，此设置在代理执行期间无法更改，它必须在注册时设置。

### 在注册期间启用令牌使用跟踪（统一方法）

要使用统一注册方法为 AG-UI 代理启用令牌使用跟踪，请在注册期间在 `parameters` 字段中包含 `include_token_usage` 参数：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "AG-UI Agent",
  "type": "AG_UI",
  "description": "An AI agent designed for UI interactions with streaming support",
  "model": {
    "model_id": "<MODEL ID>",
    "model_provider": "bedrock/converse",
    "credential": {
      "access_key": "<AWS ACCESS KEY>",
      "secret_key": "<AWS SECRET KEY>",
      "session_token": "<AWS SESSION TOKEN>"
    },
    "model_parameters": {
      "system_prompt": "You are a helpful assistant and an expert in OpenSearch."
    }
  },
  "parameters": {
    "max_iteration": 5,
    "include_token_usage": true
  },
  "tools": [{
    "type": "ListIndexTool"
  }],
  "memory": {
    "type": "conversation_index"  
  }
}
```
{% include copy-curl.html %}

### 在注册期间启用令牌使用跟踪（常规方法）

或者，您可以使用常规注册方法通过在代理的 `parameters` 中包含 `include_token_usage` 来启用令牌使用跟踪：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "AG-UI Agent",
  "type": "AG_UI",
  "llm": {
    "model_id": "<MODEL_ID>",
    "parameters": {
      "max_iteration": 5
    }
  },
  "tools": [{
    "type": "ListIndexTool"
  }],
  "parameters": {
    "include_token_usage": true
  },
  "memory": {
    "type": "conversation_index"
  }
}
```
{% include copy-curl.html %}

### 流式响应中的令牌使用情况

启用令牌使用跟踪后，流式响应在 `RUN_FINISHED` 事件之后包含一个带有令牌使用指标的 `Custom` 事件。指标包括每轮和每模型的令牌消耗：

```json
data: {"type":"RUN_STARTED","timestamp":1775501029508,"threadId":"thread-agui-new-agmem-postman","runId":"run-postman-agui-new-am"}

data: {"type":"TOOL_CALL_START","timestamp":1775501031547,"toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w","toolCallName":"ListIndexTool"}

data: {"type":"TOOL_CALL_ARGS","timestamp":1775501031549,"toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w","delta":""}

data: {"type":"TOOL_CALL_ARGS","timestamp":1775501031814,"toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w","delta":"{\"indi"}

data: {"type":"TOOL_CALL_ARGS","timestamp":1775501031814,"toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w","delta":"ces\": []}"}

data: {"type":"TOOL_CALL_END","timestamp":1775501031893,"toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w"}

data: {"type":"TOOL_CALL_RESULT","timestamp":1775501031911,"messageId":"msg_66642762007875","toolCallId":"tooluse_Z8ov0YNqeAW8B2h1qNH49w","content":"..."}

data: {"type":"TEXT_MESSAGE_START","timestamp":1775501033817,"messageId":"msg_66644668213500","role":"assistant"}

data: {"type":"TEXT_MESSAGE_CONTENT","timestamp":1775501033818,"messageId":"msg_66644668213500","delta":"Here are all the indices..."}

data: {"type":"TEXT_MESSAGE_END","timestamp":1775501041102,"messageId":"msg_66644668213500"}

data: {"type":"Custom","timestamp":1775501041115,"name":"token_usage","value":{"per_turn_usage":[{"model_name":"Auto-generated model for us.anthropic.claude-sonnet-4-5-20250929-v1:0","model_url":"https://bedrock-runtime.us-east-1.amazonaws.com/model/us.anthropic.claude-sonnet-4-5-20250929-v1:0/converse","total_tokens":4806.0,"output_tokens":54.0,"turn":1.0,"model_id":"9RIbZJ0B1Feno22Ak-7G","input_tokens":4752.0},{"model_name":"Auto-generated model for us.anthropic.claude-sonnet-4-5-20250929-v1:0","model_url":"https://bedrock-runtime.us-east-1.amazonaws.com/model/us.anthropic.claude-sonnet-4-5-20250929-v1:0/converse","total_tokens":6262.0,"output_tokens":898.0,"turn":2.0,"model_id":"9RIbZJ0B1Feno22Ak-7G","input_tokens":5364.0}],"per_model_usage":[{"model_name":"Auto-generated model for us.anthropic.claude-sonnet-4-5-20250929-v1:0","model_url":"https://bedrock-runtime.us-east-1.amazonaws.com/model/us.anthropic.claude-sonnet-4-5-20250929-v1:0/converse","call_count":2.0,"total_tokens":11068.0,"output_tokens":952.0,"model_id":"9RIbZJ0B1Feno22Ak-7G","input_tokens":10116.0}]}}

data: {"type":"RUN_FINISHED","timestamp":1775501041116,"threadId":"thread-agui-new-agmem-postman","runId":"run-postman-agui-new-am"}
```

`token_usage` 事件包含：
- **`per_turn_usage`**：代理执行期间每个单独轮次的令牌指标，包括 `turn` 编号、`model_id`、`model_name`、`model_url`、`input_tokens`、`output_tokens` 和 `total_tokens`。
- **`per_model_usage`**：按模型分组的聚合令牌指标，包括 `model_id`、`model_name`、`model_url`、`call_count`、`input_tokens`、`output_tokens` 和 `total_tokens`。

有关令牌使用字段的详细信息以及不同模型提供程序如何计算令牌，请参阅 Execute Agent API 文档中的[跟踪令牌使用情况]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#tracking-token-usage)。

## 后续步骤

- 有关 AG-UI 代理注册，请参阅[统一注册方法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/#unified-registration-method)。
- 有关统一代理执行，请参阅[统一代理执行]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#unified-agent-execution)。
- 了解 [AG-UI 协议规范](https://docs.ag-ui.com/introduction)。
- 探索可用于您的代理的后端[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 查看[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/) 以获取其他功能。
