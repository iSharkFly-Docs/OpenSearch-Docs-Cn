---
layout: default
title: 创建上下文管理
parent: 上下文管理 API
grand_parent: ML API
nav_order: 10
---

# 创建上下文管理 API
**3.5 版本引入**
{: .label .label-purple }

使用此 API 来配置[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)，该功能定义上下文管理器团队以在特定执行点优化代理上下文。

## 端点

```json
POST /_plugins/_ml/context_management/{context_management_name}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`context_management_name` | String | 必需 | 上下文管理的唯一名称。长度必须为 1--49 个字符，只能包含小写字母、数字、连字符（`-`）和下划线（`_`）。

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`description` | String | 可选 | 此上下文管理功能的人类可读描述。
`hooks` | Object | 必需 | 钩子名称到上下文管理器配置列表的映射。必须至少包含一个钩子。请参阅 [`hooks` 对象](#the-hooks-object)。

### hooks 对象

`hooks` 对象将钩子名称映射到上下文管理器配置数组。钩子名称区分大小写且必须为大写。API 接受其他钩子名称，但在它们下配置的上下文管理器永远不会运行。支持以下钩子。

钩子 | 说明
:--- | :---
`PRE_LLM` | 在向大型语言模型（LLM）发送请求之前执行。
`POST_TOOL` | 在工具执行完成后执行。

每个钩子包含一个上下文管理器配置数组，具有以下字段。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`type` | String | 必需 | 上下文管理器类型。有效值为 `SlidingWindowManager`、`SummarizationManager` 和 `ToolsOutputTruncateManager`。
`config` | Object | 可选 | 特定于上下文管理器类型的配置。如果省略，则使用默认值。请参阅[上下文管理器配置](#context-manager-configurations)。

### 上下文管理器配置

根据上下文管理器类型，支持以下上下文管理器配置。

#### SlidingWindowManager

`SlidingWindowManager` 在 `config` 对象中支持以下参数。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`max_messages` | Integer | 可选 | 要保留的最大消息数。默认值为 `20`。
`activation` | Object | 可选 | 激活规则。默认为始终激活。请参阅[激活规则](#activation-rules)。

#### SummarizationManager

`SummarizationManager` 在 `config` 对象中支持以下参数。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`summary_ratio` | Double | 可选 | 要总结的消息比率（0.1--0.8）。默认值为 `0.3`。
`preserve_recent_messages` | Integer | 可选 | 要保留的最近消息数。默认值为 `10`。
`summarization_model_id` | String | 可选 | 用于总结的模型 ID。如果未指定，则使用代理的模型。
`summarization_system_prompt` | String | 可选 | 用于总结的系统提示。如果未指定，则使用默认系统提示。
`activation` | Object | 可选 | 激活规则。默认为始终激活。请参阅[激活规则](#activation-rules)。

#### ToolsOutputTruncateManager

`ToolsOutputTruncateManager` 在 `config` 对象中支持以下参数。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`max_output_length` | Integer | 可选 | 要保留的工具输出的最大长度。默认值为 `40000`。
`activation` | Object | 可选 | 激活规则。默认为始终激活。请参阅[激活规则](#activation-rules)。

### 激活规则

激活规则确定何时应执行上下文管理器。如果省略，管理器将始终执行。多个规则使用 `AND` 逻辑---必须满足所有规则才能激活。有关更多信息和示例，请参阅[激活规则]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/#activation-rules)。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`message_count_exceed` | Integer | 可选 | 当消息计数超过此阈值时激活。
`tokens_exceed` | Integer | 可选 | 当令牌计数超过此阈值时激活。

## 示例请求：基本滑动窗口上下文管理

```json
POST /_plugins/_ml/context_management/basic-sliding-window
{
  "description": "Basic sliding window context management",
  "hooks": {
    "PRE_LLM": [
      {
        "type": "SlidingWindowManager",
        "config": {
          "max_messages": 6,
          "activation": {
            "message_count_exceed": 12
          }
        }
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "context_management_name": "basic-sliding-window",
  "status": "created"
}
```

## 相关文档

有关更多信息，请参阅[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)。
