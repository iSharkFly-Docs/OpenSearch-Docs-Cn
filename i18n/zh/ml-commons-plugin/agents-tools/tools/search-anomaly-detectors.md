---
layout: default
title: Search Anomaly Detectors 工具
has_children: false
has_toc: false
nav_order: 70
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# Search Anomaly Detectors 工具
**2.12 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

`SearchAnomalyDetectorsTool` 检索集群上设置的异常检测器的信息。有关异常检测器的更多信息，请参阅[异常检测]({{site.url}}{{site.baseurl}}/observing-your-data/ad/index/)。

## 步骤 1：注册将运行 SearchAnomalyDetectorsTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Search_Anomaly_Detectors_Tool",
  "type": "flow",
  "description": "this is a test agent for the SearchAnomalyDetectorsTool",
  "memory": {
    "type": "demo"
  },
  "tools": [
      {
      "type": "SearchAnomalyDetectorsTool",
      "name": "DemoSearchAnomalyDetectorsTool",
      "parameters": {}
    }
  ]
}
```
{% include copy-curl.html %} 

有关参数描述，请参阅[注册参数](#注册参数)。

OpenSearch 返回代理 ID：

```json
{
  "agent_id": "EuJYYo0B9RaBCvhuy1q8"
}
```

## 步骤 2：运行代理

通过发送以下请求来运行代理：

```json
POST /_plugins/_ml/agents/EuJYYo0B9RaBCvhuy1q8/_execute
{
  "parameters": {
    "question": "Do I have any anomaly detectors?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回集群上设置的异常检测器列表和异常检测器总数：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "AnomalyDetectors=[{id=y2M-Yo0B-yCFzT-N_XXU,name=sample-http-responses-detector,type=SINGLE_ENTITY,description=A sample detector to detect anomalies with HTTP response code logs.,index=[sample-http-responses],lastUpdateTime=1706750311891}]TotalAnomalyDetectors=1"
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`detectorName` | String | 要搜索的检测器名称。
`detectorNamePattern` | String | 用于匹配要搜索的检测器名称的通配符查询。
`indices` | String | 返回的检测器用作数据源的索引名称或索引模式。
`highCardinality` | Boolean | 是否返回高基数检测器的信息。保持此参数未设置（或设置为 `null`）以返回高基数（多实体）和非高基数（单实体）检测器的信息。将此参数设置为 `true` 以仅返回高基数检测器的信息。将此参数设置为 `false` 以仅返回非高基数检测器的信息。
`lastUpdateTime` | Long | 指定要返回的检测器的最早最后更新时间，以纪元毫秒为单位。默认为 `null`。
`sortOrder` | String | 结果的排序顺序。有效值为 `asc`（升序）和 `desc`（降序）。默认为 `desc`。
`sortString` | String | 指定用于排序结果的检测器字段。默认为 `name.keyword`。
`size` | Integer | 要返回的结果数量。默认为 `20`。
`startIndex` | Integer | 检测器的分页起始索引。默认为 `0`。
`running` | Boolean | 是否返回当前正在运行的检测器的信息。保持此参数未设置（或设置为 `null`）以返回正在运行和未运行的检测器信息。将此参数设置为 `true` 以仅返回正在运行的检测器的信息。将此参数设置为 `false` 以仅返回当前未运行的检测器的信息。默认为 `null`。
`disabled` | Boolean | 是否返回当前已禁用的检测器的信息。保持此参数未设置（或设置为 `null`）以返回已启用和已禁用检测器的信息。将此参数设置为 `true` 以仅返回已禁用检测器的信息。将此参数设置为 `false` 以仅返回已启用检测器的信息。默认为 `null`。
`failed` | Boolean | 是否返回当前失败的检测器的信息。保持此参数未设置（或设置为 `null`）以返回失败和未失败检测器的信息。将此参数设置为 `true` 以仅返回失败检测器的信息。将此参数设置为 `false` 以仅返回未失败检测器的信息。默认为 `null`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
