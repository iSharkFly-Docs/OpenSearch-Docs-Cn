---
layout: default
title: Search Alerts 工具
has_children: false
has_toc: false
nav_order: 67
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# Search Alerts 工具
**2.12 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

`SearchAlertsTool` 检索已生成告警的信息。有关告警的更多信息，请参阅[告警]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/index/)。

## 步骤 1：注册将运行 SearchAlertsTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Search_Alerts_Tool",
  "type": "flow",
  "description": "this is a test agent for the SearchAlertsTool",
  "memory": {
    "type": "demo"
  },
  "tools": [
      {
      "type": "SearchAlertsTool",
      "name": "DemoSearchAlertsTool",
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
    "question": "Do I have any alerts?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回已生成告警的列表和告警总数：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Alerts=[Alert(id=rv9nYo0Bk4MTqirc_DkW, version=394, schemaVersion=5, monitorId=ZuJnYo0B9RaBCvhuEVux, workflowId=, workflowName=, monitorName=test-monitor-2, monitorVersion=1, monitorUser=User[name=admin, backend_roles=[admin], roles=[own_index, all_access], custom_attribute_names=[], user_requested_tenant=null], triggerId=ZeJnYo0B9RaBCvhuEVul, triggerName=t-1, findingIds=[], relatedDocIds=[], state=ACTIVE, startTime=2024-02-01T02:03:18.420Z, endTime=null, lastNotificationTime=2024-02-01T08:36:18.409Z, acknowledgedTime=null, errorMessage=null, errorHistory=[], severity=1, actionExecutionResults=[], aggregationResultBucket=null, executionId=ZuJnYo0B9RaBCvhuEVux_2024-02-01T02:03:18.404853331_51c18f2c-5923-47c3-b476-0f5a66c6319b, associatedAlertIds=[])]TotalAlerts=1"
        }
      ]
    }
  ]
}
```

如果没有找到告警，OpenSearch 在结果中返回空数组：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Alerts=[]TotalAlerts=0"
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
`alertIds` | Array | 要搜索的告警 ID。
`monitorId` | String | 用于筛选告警的监控器名称。
`workflowIds` | Array | 用于筛选告警的工作流 ID 列表。
`alertState` | String | 用于筛选告警的告警状态。有效值为 `ALL`、`ACTIVE`、`ERROR`、`COMPLETED` 和 `ACKNOWLEDGED`。默认为 `ALL`。
`severityLevel` | String | 用于筛选告警的严重性级别。有效值为 `ALL`、`1`、`2` 和 `3`。默认为 `ALL`。
`searchString` | String | 用于搜索特定告警的搜索字符串。
`sortOrder` | String | 结果的排序顺序。有效值为 `asc`（升序）和 `desc`（降序）。默认为 `asc`。
`sortString` | String | 指定用于排序结果的监控器字段。默认为 `monitor_name.keyword`。
`size` | Integer | 要返回的结果数量。默认为 `20`。
`startIndex` | Integer | 告警的分页起始索引。默认为 `0`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
