---
layout: default
title: Visualization 工具
has_children: false
has_toc: false
nav_order: 120
parent: 工具
grand_parent: 代理和工具
---

# Visualization 工具
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

使用 `VisualizationTool` 查找与问题相关的可视化。

## 步骤 1：注册将运行 VisualizationTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程���理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Visualization_tool",
  "type": "flow",
  "description": "this is a test agent for the VisuailizationTool",
  "tools": [
      {
      "type": "VisualizationTool",
      "name": "DemoVisualizationTool",
      "parameters": {
        "index": ".kibana",
        "input": "${parameters.question}",
        "size": 3
      }
    }
  ]
}
```
{% include copy-curl.html %} 

有关参数描述，请参阅[注册参数](#注册参数)。

OpenSearch 返回代理 ID：

```json
{
  "agent_id": "9X7xWI0Bpc3sThaJdY9i"
}
```

## 步骤 2：运行代理

在运行代理之前，请确保添加示例 OpenSearch Dashboards `Sample eCommerce orders` 数据集。要了解更多信息，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/quickstart#adding-sample-data)。

然后，通过发送以下请求来运行代理：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question": "what's the revenue for today?"
  }
}
```
{% include copy-curl.html %} 

默认情况下，OpenSearch 返回前三个匹配的可视化。您可以使用 `size` 参数指定返回的结果数量。输出以 CSV 格式返回。输出包含两列：`Title`（OpenSearch Dashboards 中显示的可视化标题）和 `Id`（此可视化的唯一 ID）：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """Title,Id
[eCommerce] Total Revenue,10f1a240-b891-11e8-a6d9-e546fe2bba5f
"""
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
`input` | String | 必需 | 用于匹配可视化的用户输入。
`index` | String | 可选 | 要搜索的索引。默认为 `.kibana`（OpenSearch Dashboards 数据的系统索引）。
`size` | Integer | 可选 | 要返回的可视化数量。默认为 `3`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
