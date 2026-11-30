---
layout: default
title: 上下文管理
parent: 记忆和上下文
nav_order: 20
---

# 上下文管理
**3.5 版本引入**
{: .label .label-purple }

上下文管理使 OpenSearch 代理能够在向大型语言模型（LLM）发送请求之前动态优化其上下文。这一灵活功能通过智能管理对话历史、工具交互和其他上下文信息，有助于防止上下文窗口溢出、减少令牌使用并支持长时间运行的代理。

使用上下文管理，您可以构建能够执行以下操作的 AI 代理：

- 在接近令牌限制时自动截断长工具输出。
- 总结冗长的工具交互以保留关键信息。
- 应用滑动窗口方法以维护最近的上下文。
- 基于特定用例实现自定义上下文优化策略。
- 在代理执行的不同阶段挂钩以进行上下文转换。

上下文管理使用基于挂钩的系统，允许可插拔的上下文管理器在特定执行点检查和转换代理上下文。您可以尝试不同的配置和组合，以找到最适合您特定用例的设置。

## 配置上下文管理

上下文管理组织_上下文管理器_团队，这些团队在代理生命周期中的特定执行点协同工作以优化代理上下文。该系统高度可配置，允许您根据特定要求定制其行为。

每个上下文管理可以配置以下组件：

- **名称**：上下文管理的唯一标识符。
- **描述**：上下文管理目的的人类可读描述。
- **挂钩**：上下文管理器运行的不同执行点。
- **上下文管理器**：执行特定上下文转换的单个组件。
- **激活规则**：确定上下文管理器何时应执行的条件。

您可以混合和匹配不同的上下文管理器、调整其参数并尝试各种激活阈值，以实现用例的最佳性能。

例如，要创建一个名为 `token-aware-truncation` 的上下文管理，包含 `ToolsOutputTruncateManager` 和 `SlidingWindowManager`，请发送以下请求：

```json
POST /_plugins/_ml/context_management/token-aware-truncation
{
  "description": "Context management that truncates tool outputs longer than 100,000 characters and applies sliding window to keep last 6 messages when tokens exceed 200,000",
  "hooks": {
    "POST_TOOL": [
      {
        "type": "ToolsOutputTruncateManager",
        "config": {
          "max_output_length": 100000
        }
      }
    ],
    "PRE_LLM": [
      {
        "type": "SlidingWindowManager",
        "config": {
          "max_messages": 6,
          "activation": {
            "tokens_exceed": 200000
          }
        }
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 挂钩系统

上下文管理使用基于挂钩的架构，允许上下文管理器团队在代理执行期间的特定点执行。支持的挂钩包括：

- `PRE_LLM` -- 在向 LLM 发送请求之前运行。
- `POST_TOOL` -- 在工具执行完成后运行。

挂钩名称区分大小写，必须为大写。创建上下文管理 API 接受任何挂钩名称，但在小写名称（例如 `post_tool`）下配置的上下文管理器永远不会运行。代理注册请求中的内联 `context_management` 配置会拒绝小写挂钩名称。
{: .important}

为每个挂钩注册的上下文管理器按照它们在上下文管理配置中定义的顺序执行。

这些挂钩在 OpenSearch [对话代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/conversational/)和[计划执行代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/plan-execute-reflect/)中受支持。

## 激活规则

激活规则确定上下文管理器在代理交互期间何时执行。这些规则通过仅在需要时触发上下文优化来帮助您控制资源使用和优化性能。如果未指定激活规则，上下文管理器将在其配置的挂钩处的每次交互中执行。

上下文管理器支持以下激活规则，可以单独使用或组合使用。

### 消息数量阈值

使用 `message_count_exceed` 在对话历史超过指定消息数量时激活上下文管理器：

```json
{
  "activation": {
    "message_count_exceed": 20
  }
}
```

此规则适用于在对话变长时应用上下文优化策略（如滑动窗口或摘要）。

### 令牌数量阈值

使用 `tokens_exceed` 在整个上下文窗口的估计令牌数超过阈值时激活上下文管理器。上下文窗口包括系统提示、用户提示、聊天历史（记忆）和工具交互：

```json
{
  "activation": {
    "tokens_exceed": 200000
  }
}
```

此规则通过在超过模型限制之前触发优化策略来帮助防止上下文窗口溢出并管理 LLM API 成本。

### 组合多个规则

您可以使用 AND 逻辑组合多个激活规则。上下文管理器仅在满足所有指定条件时执行：

```json
{
  "activation": {
    "message_count_exceed": 15,
    "tokens_exceed": 200000
  }
}
```

此示例仅在消息数超过 15 AND 令牌数超过 200,000 时激活上下文管理器，从而提供对优化发生时机的精细控制。

## 上下文管理器类型

OpenSearch 提供以下上下文管理器类型。有关完整的配置参数详细信息，请参见[上下文管理器配置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#context-manager-configurations)。

### SlidingWindowManager

实现滑动窗口方法，仅保留最近的 N 次交互以防止上下文窗口溢出。此示例显示了一个滑动窗口管理器，它保留最近的 6 条消息，并在对话超过 12 条消息时激活：

```json
{
  "type": "SlidingWindowManager",
  "config": {
    "max_messages": 6,
    "activation": {
      "message_count_exceed": 12
    }
  }
}
```

有关更多信息，请参见 [SlidingWindowManager]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#slidingwindowmanager)。

### SummarizationManager

在接近令牌限制时总结冗长的对话或工具交互。此示例显示了一个总结管理器，它总结 30% 的对话历史，同时保留最近的 10 条消息，在上下文超过 200,000 个令牌时激活：

```json
{
  "type": "SummarizationManager",
  "config": {
    "summary_ratio": 0.3,
    "preserve_recent_messages": 10,
    "summarization_model_id": "<your-summarization-model-id>",
    "activation": {
      "tokens_exceed": 200000
    }
  }
}
```

有关更多信息，请参见 [SummarizationManager]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#summarizationmanager)。

### ToolsOutputTruncateManager

当工具输出超过指定限制时截断它，以防止上下文溢出。为 `POST_TOOL` 挂钩配置此管理器。它处理每个工具调用的输出，无论是使用函数调用（`_llm_interface`）的代理还是不使用的代理。如果输出长度超过 `max_output_length` 个字符，管理器会保留前 `max_output_length` 个字符并附加 `... [Output truncated - original length: <length> characters]`。代理将截断的输出发送到 LLM 并将其存储在代理的跟踪中。此示例显示了一个截断管理器，它将工具输出限制为 40,000 个字符，并在上下文超过 150,000 个令牌时激活：

```json
{
  "type": "ToolsOutputTruncateManager",
  "config": {
    "max_output_length": 40000,
    "activation": {
      "tokens_exceed": 150000
    }
  }
}
```

有关更多信息，请参见 [ToolsOutputTruncateManager]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#toolsoutputtruncatemanager)。

## 代理集成

上下文管理可以在代理注册期间或代理执行期间应用于代理。

### 在代理注册期间

要在代理注册期间将上下文管理应用于代理，请在注册代理时包含现有上下文管理的名称：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "customer-service-agent",
  "type": "conversational",
  "llm": {
    "model_id": "<llm_model_id>"
  },
  "tools": [
    {
      "type": "ListIndexTool"
    }
  ],
  "context_management_name": "token-aware-truncation"
}
```
{% include copy-curl.html %}

### 在代理执行期间

要在代理执行期间将上下文管理应用于代理，请在执行请求的 `parameters` 对象中指定上下文管理名称。如果您在执行请求中指定的上下文管理名称与在代理注册期间配置的名称不同，则执行请求会覆盖已注册的设置：

```json
POST /_plugins/_ml/agents/{agent_id}/_execute
{
  "parameters": {
    "question": "How can I help you today?",
    "context_management_name": "token-aware-truncation"
  }
}
```
{% include copy-curl.html %}

## 示例用例

以下示例演示了如何使用上下文管理。

### 长对话

要支持长对话，请配置上下文管理，以在防止上下文溢出的同时维护最近的对话流：

- 使用 `SlidingWindowManager` 保留最近的 N 条消息。
- 挂钩到 `PRE_LLM` 以在 LLM 调用之前进行优化。

### 工具密集型代理

为使用许多工具的代理配置上下文管理：

- 使用 `ToolsOutputTruncateManager` 限制工具输出大小。
- 为工具交互历史应用 `SlidingWindowManager`。
- 挂钩到 `POST_TOOL` 以在工具执行后进行清理。

### 带摘要的工具密集型代理

为具有广泛工具交互的代理配置上下文管理：

- 使用 `ToolsOutputTruncateManager` 限制工具输出大小。
- 为工具交互历史应用 `SlidingWindowManager`。
- 使用 `SummarizationManager` 总结早期的工具交互。
- 挂钩到 `PRE_LLM` 以在 LLM 调用之前进行优化。

## 入门

要在您的代理中实现上下文管理：

1. **[创建上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/)**，包含适当的管理器和挂钩。
2. **[注册代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)**，并使用上下文管理或在执行期间指定它。
3. **[执行代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/)**并观察上下文优化的实际效果。
4. **[监控和调整]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/update-context-management/)**基于性能的上下文管理配置。

从保守的设置开始，逐步调整阈值、管理器组合和激活规则，以找到最适合您特定工作负载和性能要求的配置。
{: .tip}

## 下一步

- 探索[上下文管理配置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/)选项。
- 查看完整的[上下文管理 API 参考]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/)。
- 了解[代理集成]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)与上下文管理。
