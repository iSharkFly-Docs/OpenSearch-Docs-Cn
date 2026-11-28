---
layout: default
title: Search Monitors 工具
has_children: false
has_toc: false
nav_order: 100
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# Search Monitors 工具
**2.12 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

`SearchMonitorsTool` 检索集群上设置的告警监控器的信息。有关告警监控器的更多信息，请参阅[监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/)。

## 步骤 1：注册将运行 SearchMonitorsTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Search_Monitors_Tool",
  "type": "flow",
  "description": "this is a test agent for the SearchMonitorsTool",
  "memory": {
    "type": "demo"
  },
  "tools": [
    {
      "type": "SearchMonitorsTool",
      "name": "DemoSearchMonitorsTool",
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
    "question": "Do I have any alerting monitors?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回集群上设置的告警监控器列表和告警监控器总数：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Monitors=[{id=j_9mYo0Bk4MTqircEzk_,name=test-monitor,type=query_level_monitor,enabled=true,enabledTime=1706752873144,lastUpdateTime=1706752873145}{id=ZuJnYo0B9RaBCvhuEVux,name=test-monitor-2,type=query_level_monitor,enabled=true,enabledTime=1706752938405,lastUpdateTime=1706752938405}]TotalMonitors=2"
        }
      ]
    }
  ]
}
```

如果没有找到监控器，OpenSearch 在结果中返回空数组：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Monitors=[]TotalMonitors=0"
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
`monitorId` | String | 要搜索的监控器 ID。
`monitorName` | String | 要搜索的监控器名称。
`monitorNamePattern` | String | 用于匹配要搜索的监控器名称的通配符查询。
`enabled` | Boolean | 是否返回当前已启用的监控器的信息。保持此参数未设置（或设置为 `null`）以返回已启用和已禁用监控器的信息。将此参数设置为 `true` 以仅返回已启用监控器的信息。将此参数设置为 `false` 以仅返回已禁用监控器的信息。默认为 `null`。
`hasTriggers` | Boolean | 是否返回已启用触发器的监控器的信息。保持此参数未设置（或设置为 `null`）以返回已启用和已禁用触发器的监控器的信息。将此参数设置为 `true` 以仅返回已启用触发器的监控器的信息。将此参数设置为 `false` 以仅返回已禁用触发器的监控器的信息。默认为 `null`。
`indices` | String | 返回的监控器跟踪的索引名称或索引模式。
`sortOrder` | String | 结果的排序顺序。有效值为 `asc`（升序）和 `desc`（降序）。默认为 `asc`。
`sortString` | String | 指定用于排序结果的监控器字段。默认为 `name.keyword`。
`size` | Integer | 要返回的结果数量。默认为 `20`。
`startIndex` | Integer | 监控器的分页起始索引。默认为 `0`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
