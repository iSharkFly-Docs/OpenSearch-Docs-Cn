---
layout: default
title: 创建异常检测器工具
has_children: false
has_toc: false
nav_order: 22
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 创建异常检测器工具
**2.16 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/skills/issues/337)。
{: .warning}

`CreateAnomalyDetectorTool` 帮助根据您提供的索引创建异常检测器。此工具检索索引映射，并使大语言模型（LLM）能够推荐类别字段、聚合字段及其相应的聚合方法，这些都是创建异常检测器 API 所需的。

有关异常检测器的全面信息，请参阅[异常检测]({{site.url}}{{site.baseurl}}/observing-your-data/ad/index/)。
{: .tip}

## 步骤 1：注册将运行 CreateAnomalyDetectorTool 的流式代理

流式代理按顺序运行一系列工具，返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Create_Anomaly_Detector_Tool",
  "type": "flow",
  "description": "this is a test agent for the CreateAnomalyDetectorTool",
  "tools": [
      {
      "type": "CreateAnomalyDetectorTool",
      "name": "DemoCreateAnomalyDetectorTool",
      "parameters": {
        "model_id": "<the model id of LLM>"
      }
    }
  ]
}
```
{% include copy-curl.html %} 

OpenSearch 返回一个代理 ID，例如：

```json
{
  "agent_id": "EuJYYo0B9RaBCvhuy1q8"
}
```

## 步骤 2：运行代理

通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/EuJYYo0B9RaBCvhuy1q8/_execute
{
  "parameters": {
    "index": "sample_weblogs_test"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回一个 JSON 字符串，其中包含创建异常检测器的所有推荐参数，例如以下示例响应中所示的字符串：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result":"""{"index":"sample_weblogs_test","categoryField":"ip.keyword","aggregationField":"bytes,response,responseLatency","aggregationMethod":"sum,avg,avg","dateFields":"utc_time,timestamp"}"""
        }
      ]
    }
  ]
}
```

然后，您可以通过发送类似以下的请求来创建包含推荐参数的异常检测器：

```json
POST _plugins/_anomaly_detection/detectors
{
  "name": "test-detector",
  "description": "Test detector",
  "time_field": "timestamp",
  "indices": [
    "sample_weblogs_test"
  ],
  "feature_attributes": [
    {
      "feature_name": "feature_bytes",
      "feature_enabled": true,
      "aggregation_query": {
        "agg1": {
          "sum": {
            "field": "bytes"
          }
        }
      }
    },
    {
      "feature_name": "feature_response",
      "feature_enabled": true,
      "aggregation_query": {
        "agg2": {
          "avg": {
            "field": "response"
          }
        }
      }
    },
    {
      "feature_name": "feature_responseLatency",
      "feature_enabled": true,
      "aggregation_query": {
        "agg3": {
          "avg": {
            "field": "responseLatency"
          }
        }
      }
    }
  ],
  "detection_interval": {
    "period": {
      "interval": 1,
      "unit": "Minutes"
    }
  },
  "window_delay": {
    "period": {
      "interval": 1,
      "unit": "Minutes"
    }
  }
}
```
{% include copy-curl.html %} 

## 注册参数

下表列出了代理注册时可用的工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`model_id` | 字符串 | 必需 | 用于建议所需创建异常检测器 API 参数的 LLM 模型 ID。
`model_type` | 字符串 | 可选 | 模型类型。有效值为 `CLAUDE`（Anthropic Claude 模型）和 `OPENAI`（OpenAI 模型）。默认为 `CLAUDE`。模型类型决定发送给 LLM 的默认提示。
`prompt` | 字符串 | 可选 | 工具发送给 LLM 的自定义提示。如果未指定，工具将使用指定 `model_type` 的默认提示。

## 执行参数

下表列出了运行代理时可用的工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`index` | 字符串 | 必需 | 索引名称。支持通配符（例如，`weblogs-*`）。如果使用通配符，则工具会从第一个解析的索引获取映射并将其发送给 LLM。

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。
