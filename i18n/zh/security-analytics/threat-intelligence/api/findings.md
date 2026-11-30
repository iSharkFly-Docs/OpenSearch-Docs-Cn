---
layout: default
title: 告警和发现 API
parent: 威胁情报 API
grand_parent: 威胁情报
nav_order: 50
---


# 告警和发现 API

威胁情报告警和发现 API 检索来自威胁情报源的告警和发现信息。


---

## 获取威胁情报告警

检索与威胁情报监控器相关的任何告警。

### 端点

```json
GET /_plugins/_security_analytics/threat_intel/alerts
```
{% include copy-curl.html %}


### 路径参数

在请求告警时，可以指定以下参数。

参数 | 描述 
:--- | :---- 
`severityLevel` | 按严重级别过滤告警。可选。        
`alertState`    | 用于按告警状态过滤。可能的值为 `ACTIVE`、`ACKNOWLEDGED`、`COMPLETED`、`ERROR` 或 `DELETED`。可选。 
`sortString`    | 安全分析用于排序告警的字符串。可选。                          
`sortOrder`     | 用于排序告警列表的顺序。可能的值为 `asc` 或 `desc`。可选。                        
`missing`       | 未找到别名映射的字段列表。可选。                                          
`size`          | 响应中要返回的最大结果数。可选。                          
`startIndex`    | 分页指示器。可选。  
`searchString`  | 要在搜索中返回的告警属性。可选。 

### 请求示例

```json
GET /_plugins/_security_analytics/threat_intel/alerts
```
{% include copy-curl.html %}

### 响应示例

```json
{
    "alerts": [{
      "id": "906669ee-56e8-4f40-a12f-ab4c274d7521",
      "version": 1,
      "schema_version": 0,
      "seq_no": 0,
      "primary_term": 1,
      "trigger_id": "regwarg",
      "trigger_name": "regwarg",
      "state": "ACTIVE",
      "error_message": null,
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "severity": "high",
      "finding_ids": [
        "a9c10094-6139-42b3-81a8-867dffbe381d"
      ],
      "acknowledged_time": 1722038395105,
      "last_updated_time": null,
      "start_time": 1722038395105,
      "end_time": null
    }],
    "total_alerts": 1
}
```

### 响应体字段

威胁情报告警可以处于以下状态之一。

| 状态  | 描述  |
| :---- | :--- |
| `ACTIVE`   | 告警正在进行中且未确认。告警将保持此状态，直到被确认、与告警关联的触发器被删除或威胁情报监控器被完全删除。 |
| `ACKNOWLEDGED` | 告警已确认，但告警的根本原因尚未解决。  |
| `COMPLETED` | 告警不再进行。告警在相应的触发器评估为 `false` 后进入此状态。   |
| `DELETED` | 告警处于活动状态时，该告警的监控器或触发器被删除。  |

---

## 更新告警状态 API 

将指定告警的状态更新为 `ACKNOWLEDGED` 或 `COMPLETED`。只能更新处于 `ACTIVE` 状态的告警。 

### 端点

```json
PUT /plugins/security_analytics/threat_intel/alerts/status
```

### 请求示例

以下示例将指定告警的状态更新为 `ACKNOWLEDGED`：

```json
PUT /plugins/security_analytics/threat_intel/alerts/status?state=ACKNOWLEDGED&alert_ids={alert-id},{alert-id}
```

以下示例将指定告警的状态更新为 `COMPLETED`：

```json
PUT /plugins/security_analytics/threat_intel/alerts/status?state=COMPLETED&alert_ids=alert_ids={alert-id},{alert-id}
```

### 响应示例

```json
{
  "updated_alerts": [
    {
      "id": "906669ee-56e8-4f40-a12f-ab4c274d7521",
      "version": 1,
      "schema_version": 0,
      "seq_no": 2,
      "primary_term": 1,
      "trigger_id": "regwarg",
      "trigger_name": "regwarg",
      "state": "ACKNOWLEDGED",
      "error_message": null,
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "severity": "high",
      "finding_ids": [
        "a9c10094-6139-42b3-81a8-867dffbe381d"
      ],
      "acknowledged_time": 1722039091209,
      "last_updated_time": 1722039091209,
      "start_time": 1722038395105,
      "end_time": null
    },
    {
      "id": "56e8-4f40-a12f-ab4c274d7521-906669ee",
      "version": 1,
      "schema_version": 0,
      "seq_no": 2,
      "primary_term": 1,
      "trigger_id": "regwarg",
      "trigger_name": "regwarg",
      "state": "ACKNOWLEDGED",
      "error_message": null,
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "severity": "high",
      "finding_ids": [
        "a9c10094-6139-42b3-81a8-867dffbe381d"
      ],
      "acknowledged_time": 1722039091209,
      "last_updated_time": 1722039091209,
      "start_time": 1722038395105,
      "end_time": null
    }
  ],
  "failure_messages": []
}
```



---

## 获取发现

返回威胁情报入侵指标（IOC）发现。当威胁情报监控器在数据扫描期间发现恶意 IOC 时，会自动生成发现。

### 端点

```json
GET /_plugins/_security_analytics/threat_intel/findings/
```

### 路径参数 

| 参数      | 描述                                                                                 |
|:---------------|:--------------------------------------------------------------------------------------------|
| `sortString`   | 指定安全分析用于排序告警的字符串。可选。     |
| `sortOrder`    | 用于排序发现列表的顺序。可能的值为 `asc` 或 `desc`。可选。 |
| `missing`      | 未找到别名映射的字段列表。可选。                     |
| `size`         | 响应中要返回的最大结果数。可选。     |
| `startIndex`   | 分页指示器。可选。                                                         |
| `searchString` | 要在搜索中返回的告警属性。可选。                              |

### 请求示例

```json
GET /_plugins/_security_analytics/threat_intel/findings/_search?size=3
```

```json
{
  "total_findings": 10,
  "ioc_findings": [
    {
      "id": "a9c10094-6139-42b3-81a8-867dffbe381d",
      "related_doc_ids": [
        "Ccp88ZAB1vBjq44wmTEu:windows"
      ],
      "ioc_feed_ids": [
        {
          "ioc_id": "2",
          "feed_id": "Bsp88ZAB1vBjq44wiDGo",
          "feed_name": "my_custom_feed",
          "index": ""
        }
      ],
      "monitor_id": "B8p88ZAB1vBjq44wkjEy",
      "monitor_name": "Threat intelligence monitor",
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "timestamp": 1722038394501,
      "execution_id": "01cae635-93dc-4f07-9e39-31076b9535d1"
    },
    {
      "id": "8d87aee0-aaa4-4c12-b4e2-b4b1f4ec80f9",
      "related_doc_ids": [
        "GsqI8ZAB1vBjq44wXTHa:windows"
      ],
      "ioc_feed_ids": [
        {
          "ioc_id": "2",
          "feed_id": "Bsp88ZAB1vBjq44wiDGo",
          "feed_name": "my_custom_feed",
          "index": ""
        }
      ],
      "monitor_id": "B8p88ZAB1vBjq44wkjEy",
      "monitor_name": "Threat intelligence monitor",
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "timestamp": 1722039165824,
      "execution_id": "54899e32-aeeb-401e-a031-b1728772f0aa"
    },
    {
      "id": "2419f624-ba1a-4873-978c-760183b449b7",
      "related_doc_ids": [
        "H8qI8ZAB1vBjq44woDHU:windows"
      ],
      "ioc_feed_ids": [
        {
          "ioc_id": "2",
          "feed_id": "Bsp88ZAB1vBjq44wiDGo",
          "feed_name": "my_custom_feed",
          "index": ""
        }
      ],
      "monitor_id": "B8p88ZAB1vBjq44wkjEy",
      "monitor_name": "Threat intelligence monitor",
      "ioc_value": "example-has00001",
      "ioc_type": "hashes",
      "timestamp": 1722039182616,
      "execution_id": "32ad2544-4b8b-4c9b-b2b4-2ba6d31ece12"
    }
  ]
}

```
