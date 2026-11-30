---
layout: default
title: 更新上下文管理
parent: 上下文管理 API
grand_parent: ML API
nav_order: 30
---

# 更新上下文管理 API
**3.5 版本引入**
{: .label .label-purple }

使用此 API 更新现有的上下文管理配置。您可以修改描述、钩子配置和上下文管理器设置。

## 端点

```json
PUT /_plugins/_ml/context_management/{context_management_name}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`context_management_name` | String | 必需 | 要更新的上下文管理的名称。

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`description` | String | 可选 | 此上下文管理功能的人类可读描述。
`hooks` | Object | 可选 | 钩子名称到上下文管理器配置列表的映射。请参阅 [`hooks` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#the-hooks-object)。

请求体遵循与[创建上下文管理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/) 相同的结构。您省略的字段保持其现有值。在 `hooks` 对象中，您指定的每个钩子都会替换该钩子的现有配置，而您省略的钩子保持不变。

## 示例请求：更新描述

```json
PUT /_plugins/_ml/context_management/advanced-context-management
{
  "description": "Updated description for advanced context management with multiple strategies"
}
```
{% include copy-curl.html %}

## 示例请求：更新钩子配置

```json
PUT /_plugins/_ml/context_management/sliding_window_max_40000_tokens_managers
{
  "description": "Context management for truncating tool outputs to prevent input length issues",
  "hooks": {
    "PRE_LLM": [
      {
        "type": "SlidingWindowManager",
        "config": {
          "max_messages": 8
        }
      }
    ],
    "POST_TOOL": [
      {
        "type": "ToolsOutputTruncateManager",
        "config": {
          "max_output_length": 40000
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
  "_index": ".plugins-ml-context-management-templates",
  "_id": "sliding_window_max_40000_tokens_managers",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 4,
  "_primary_term": 1
}
```

## 相关文档

有关更多信息，请参阅[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)。