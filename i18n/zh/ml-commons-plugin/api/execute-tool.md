---
layout: default
title: 执行工具
parent: ML API
nav_order: 100
---

# 执行工具 API
**3.3 版本引入**
{: .label .label-purple }

执行工具 API 允许您直接运行单个工具，无需先创建代理。此 API 对于需要快速、单工具操作的应用程序特别有益，这些操作不需要创建和管理代理的开销。

## 用例

执行工具 API 适用于以下场景：

- **直接工具执行**：无需代理设置即可运行特定工具，如搜索、数据分析或检索操作。
- **测试和调试**：在开发过程中快速测试工具功能。
- **轻量级集成**：将特定的 OpenSearch 功能集成到应用程序中，而无需完整的代理工作流。
- **独立操作**：执行不需要对话记忆或复杂编排的单一任务。

## 支持的工具

此 API 支持所有可用的 OpenSearch 工具。每个工具都可以使用其特定参数独立执行。

有关可用工具列表的更多信息，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。

## 端点

```json
POST /_plugins/_ml/tools/_execute/{tool_name}
```

`<tool_name>` 参数指的是预定义的工具类型名称，如 `PPLTool`、`SearchIndexTool` 或 `VectorDBTool`，而不是您定义的自定义工具名称。
{: .note}

执行工具 API 默认启用。要禁用它，请将 `plugins.ml_commons.execute_tools_enabled` 设置为 `false`。

## 请求体字段

下表列出了所有请求体字段。

| 字段 | 数据类型 | 必需 | 说明 |
| :--- | :--- | :--- | :--- |
| `parameters` | Object | 是 | 包含特定于工具的参数，这些参数因正在执行的工具而异。每个工具根据其功能需要不同的参数。 |

### 参数结构

`parameters` 对象结合了工具注册期间使用的参数和工具执行期间使用的参数。具体字段取决于正在执行的工具。

要确定特定工具所需的参数，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)部分中的各个工具文档。

| 组件                | 说明                                    |
|:-------------------------|:-----------------------------------------------|
| 工具注册参数 | 在工具注册期间指定的参数。 |
| 工具执行参数  | 在工具执行期间指定的参数。    |

## 示例请求

以下是简单和复杂工具执行的示例。

### 示例 1：简单工具执行

```json
POST /_plugins/_ml/tools/_execute/ListIndexTool
{
  "parameters": {
    "question": "How many indices do I have?"
  }
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)
1,yellow,open,movies,kKcJKu2aT0C9uwJIPP4hxw,2,1,2,0,7.8kb,7.8kb
2,green,open,.plugins-ml-config,h8ovp_KFTq6_zvcBEn2kvg,1,0,1,0,4kb,4kb
3,green,open,.plugins-ml-agent,1oGlUBCIRAGXLbLv27Qg8w,1,0,1,0,8kb,8kb
"""
        }
      ]
    }
  ]
}
```

### 示例 2：复杂工具执行

```json
POST /_plugins/_ml/tools/_execute/PPLTool
{
  "parameters": {
    "question": "what's the population of Seattle in 2021?",
    "index": "test-population",
    "model_id": "1TuQQ5gBMJhRgCqgSV79"
  }
}

```
{% include copy-curl.html %}

### 示例响应

```json
{
    "inference_results": [
        {
            "output": [
                {
                    "name": "response",
                    "result": "{\"ppl\":\"source=test-population | where QUERY_STRING(['population_description'], 'Seattle') AND QUERY_STRING(['population_description'], '2021')\",\"executionResult\":\"{\\n  \\\"schema\\\": [\\n    {\\n      \\\"name\\\": \\\"population_description\\\",\\n      \\\"type\\\": \\\"string\\\"\\n    }\\n  ],\\n  \\\"datarows\\\": [],\\n  \\\"total\\\": 0,\\n  \\\"size\\\": 0\\n}\"}"
                }
            ]
        }
    ]
}
```