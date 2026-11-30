---
layout: default
title: 获取上下文管理
parent: 上下文管理 API
grand_parent: ML API
nav_order: 20
---

# 获取上下文管理 API
**3.5 版本引入**
{: .label .label-purple }

使用此 API 通过名称检索上下文管理配置。

## 端点

```json
GET /_plugins/_ml/context_management/{context_management_name}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`context_management_name` | String | 必需 | 要检索的上下文管理的名称。

## 示例请求

```json
GET /_plugins/_ml/context_management/token-aware-truncation
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "name": "token-aware-truncation",
  "description": "Context management that truncates tool outputs longer than 100,000 characters and applies sliding window to keep last 6 messages when tokens exceed 200,000",
  "hooks": {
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
    ],
    "POST_TOOL": [
      {
        "type": "ToolsOutputTruncateManager",
        "config": {
          "max_output_length": 100000
        }
      }
    ]
  },
  "created_time": 1754943902286,
  "last_modified": 1754943902286,
  "created_by": "admin"
}
```

## 响应体字段

下表列出了所有响应体字段。

字段 | 数据类型 | 说明
:--- | :--- | :---
`name` | String | 上下文管理的名称。
`description` | String | 上下文管理的描述。
`hooks` | Object | 钩子名称到上下文管理器配置列表的映射。有关更多信息，请参阅 [`hooks` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/create-context-management/#the-hooks-object)。
`created_time` | Long | 创建上下文管理的时间，以毫秒为单位的纪元时间。
`last_modified` | Long | 上次更新上下文管理的时间，以毫秒为单位的纪元时间。
`created_by` | String | 创建上下文管理的用户。仅在启用安全插件时显示。

## 相关文档

有关更多信息，请参阅[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)。