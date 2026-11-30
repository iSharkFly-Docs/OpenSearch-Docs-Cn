---
layout: default
title: 列出上下文管理
parent: 上下文管理 API
grand_parent: ML API
nav_order: 50
---

# 列出上下文管理 API
**3.5 版本引入**
{: .label .label-purple }

使用此 API 检索集群中所有上下文管理配置的列表。

## 端点

```json
GET /_plugins/_ml/context_management
```

## 查询参数

下表列出了可用的查询参数。

参数 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`size` | Integer | 可选 | 要返回的最大结果数。有效值为 1--1000。默认值为 `10`。
`from` | Integer | 可选 | 分页的起始索引。默认值为 `0`。

## 示例请求

```json
GET /_plugins/_ml/context_management
```
{% include copy-curl.html %}

## 带分页的示例请求

```json
GET /_plugins/_ml/context_management?size=20&from=0
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "total": 1,
  "templates": [
    {
      "name": "sliding_window_max_40000_tokens_managers",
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
      },
      "created_time": 1769457277774,
      "last_modified": 1769457277774
    }
  ]
}
```

## 响应体字段

下表列出了所有响应体字段。

字段 | 数据类型 | 说明
:--- | :--- | :---
`total` | Integer | 此响应中返回的上下文管理配置的数量。
`templates` | Array | 上下文管理配置的列表。有关字段描述，请参阅[获取上下文管理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/context-management-apis/get-context-management/#response-body-fields)。

## 相关文档

有关更多信息，请参阅[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)。