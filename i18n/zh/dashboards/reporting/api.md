---
layout: default
title: 报告 API
nav_order: 30
parent: 报告
redirect_from:
  - /reporting/api/
---

# 报告 API

使用报告 API 创建和管理报告定义，以及从仪表板、可视化、保存的搜索和笔记本生成报告。报告定义指定要捕获的源对象、文件格式、时间范围和可选计划。从定义生成报告会产生报告实例。

报告定义和报告实例通过 OpenSearch 管理，但文件本身由 OpenSearch Dashboards 渲染。创建定义和列出实例使用端口 9200 上的 OpenSearch 端点，下载报告内容使用端口 5601 上的 OpenSearch Dashboards 端点。有关更多信息，请参阅[下载报告内容](#下载报告内容)。

有关这些操作的 OpenSearch Dashboards 界面等效项，请参阅[使用 OpenSearch Dashboards 进行报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-dashboard-index/)。

## 报告源类型和文件格式

`Csv` 和 `Xlsx` 文件格式导出保存的搜索的基础行。它们不支持 `Visualization`、`Dashboard` 或 `Notebook` 源类型，这些类型被捕获为渲染图像。要将可视化背后的数据导出为 CSV，请在**发现**中将等效查询保存为保存的搜索，并将该保存的搜索用作报告源。

下表列出了每种报告源类型支持的文件格式。

| 源类型 | 支持的文件格式 |
| :--- | :--- |
| `SavedSearch` | `Csv`, `Xlsx` |
| `Visualization` | `Pdf`, `Png` |
| `Dashboard` | `Pdf`, `Png` |
| `Notebook` | `Pdf`, `Png` |

OpenSearch 接受将源类型与不支持的文件格式配对的报告定义，例如 `Visualization` 与 `Csv`，但无法渲染报告。具有不支持配对的定义还会导致 OpenSearch Dashboards 中的**报告**页面无法加载其报告定义列表，直到您删除该定义。
{: .warning}

## 创建报告定义 API

创建报告定义。

### 端点

```json
POST _plugins/_reports/definition
```

### 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `reportDefinition` | Object | 报告定义。必需。|
| `reportDefinition.name` | String | 报告定义的名称。必需。|
| `reportDefinition.isEnabled` | Boolean | 定义的计划是否处于活动状态。必需。|
| `reportDefinition.source` | Object | 要捕获的对象。必需。|
| `reportDefinition.source.type` | String | 源对象的类型。有效值为 `Dashboard`、`Visualization`、`SavedSearch` 和 `Notebook`。必需。|
| `reportDefinition.source.id` | String | 源对象的保存对象 ID。必需。|
| `reportDefinition.source.origin` | String | 渲染报告的 OpenSearch Dashboards 实例的基本 URL，例如 `http://localhost:5601`。必需。|
| `reportDefinition.source.description` | String | 源对象的描述。可选。|
| `reportDefinition.format` | Object | 输出格式。必需。|
| `reportDefinition.format.fileFormat` | String | 生成报告的文件格式。有效值为 `Pdf`、`Png`、`Csv` 和 `Xlsx`。必需。|
| `reportDefinition.format.duration` | String | 要捕获的时间范围，以报告生成时间为结束时间，作为 ISO 8601 持续时间，如 `PT30M` 或 `P60D`。必需。|
| `reportDefinition.format.limit` | Integer | `Csv` 或 `Xlsx` 报告中包含的最大行数。可选。|
| `reportDefinition.format.header` | String | 要添加到报告的页眉。可选。|
| `reportDefinition.trigger` | Object | 指定何时生成报告。必需。|
| `reportDefinition.trigger.triggerType` | String | 有效值为 `OnDemand`、`Download`、`CronSchedule` 和 `IntervalSchedule`。必需。|
| `reportDefinition.trigger.schedule` | Object | 生成报告的计划。当 `triggerType` 为 `CronSchedule` 或 `IntervalSchedule` 时必需。|
| `reportDefinition.delivery` | Object | 生成报告的通知设置。可选。|

### 示例请求

以下请求创建一个按需定义，将保存的搜索的最近 60 天导出为 CSV:

```json
POST _plugins/_reports/definition
{
  "reportDefinition": {
    "name": "Orders CSV",
    "isEnabled": true,
    "source": {
      "description": "CSV of all orders",
      "type": "SavedSearch",
      "origin": "http://localhost:5601",
      "id": "<saved_search_id>"
    },
    "format": {
      "duration": "P60D",
      "fileFormat": "Csv",
      "limit": 1000,
      "header": ""
    },
    "trigger": {
      "triggerType": "OnDemand"
    },
    "delivery": {
      "configIds": [],
      "title": "",
      "textDescription": "",
      "htmlDescription": ""
    },
    "status": "ACTIVE"
  }
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "reportDefinitionId": "7f6fY6ABLgrkzSeVjlGr"
}
```

### 示例请求: 计划报告

要按重复计划生成报告，请将 `triggerType` 设置为 `CronSchedule` 并提供 `schedule` 对象。以下请求每天上午 6:00 生成相同的 CSV 报告:

```json
POST _plugins/_reports/definition
{
  "reportDefinition": {
    "name": "Daily orders CSV",
    "isEnabled": true,
    "source": {
      "description": "CSV of all orders",
      "type": "SavedSearch",
      "origin": "http://localhost:5601",
      "id": "<saved_search_id>"
    },
    "format": {
      "duration": "P1D",
      "fileFormat": "Csv",
      "limit": 10000,
      "header": ""
    },
    "trigger": {
      "triggerType": "CronSchedule",
      "schedule": {
        "cron": {
          "expression": "0 6 * * *",
          "timezone": "America/Los_Angeles"
        }
      }
    },
    "status": "ACTIVE"
  }
}
```
{% include copy-curl.html %}

有关 cron 表达式的更多信息，请参阅 [Cron 表达式]({{site.url}}{{site.baseurl}}/api-reference/cron-expressions/)。

## 列出报告定义 API

检索所有报告定义。

### 端点

```json
GET _plugins/_reports/definitions
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `fromIndex` | Integer | 要返回的第一个定义的索引。默认为 `0`。|
| `maxItems` | Integer | 要返回的最大定义数。|

### 示例请求

```json
GET _plugins/_reports/definitions
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "startIndex": 0,
  "totalHits": 1,
  "totalHitRelation": "eq",
  "reportDefinitionDetailsList": [
    {
      "id": "7f6fY6ABLgrkzSeVjlGr",
      "lastUpdatedTimeMs": 1788377796262,
      "createdTimeMs": 1788377796262,
      "tenant": "",
      "reportDefinition": {
        "name": "Orders CSV",
        "isEnabled": true,
        "source": {
          "description": "CSV of all orders",
          "type": "SavedSearch",
          "origin": "http://localhost:5601",
          "id": "test-search"
        },
        "format": {
          "duration": "PT1440H",
          "fileFormat": "Csv",
          "limit": 1000,
          "header": "",
          "timeFrom": null,
          "timeTo": null
        },
        "trigger": {
          "triggerType": "OnDemand"
        },
        "delivery": {
          "title": "",
          "textDescription": "",
          "htmlDescription": "",
          "configIds": []
        }
      }
    }
  ]
}
```

## 获取报告定义 API

检索单个报告定义。

### 端点

```json
GET _plugins/_reports/definition/{report_definition_id}
```

### 示例请求

```json
GET _plugins/_reports/definition/7f6fY6ABLgrkzSeVjlGr
```
{% include copy-curl.html %}

## 更新报告定义 API

替换现有的报告定义。提供完整的定义，因为您省略的字段不会被保留。

### 端点

```json
PUT _plugins/_reports/definition/{report_definition_id}
```

### 示例请求

```json
PUT _plugins/_reports/definition/7f6fY6ABLgrkzSeVjlGr
{
  "reportDefinition": {
    "name": "Orders CSV",
    "isEnabled": true,
    "source": {
      "description": "CSV of all orders",
      "type": "SavedSearch",
      "origin": "http://localhost:5601",
      "id": "<saved_search_id>"
    },
    "format": {
      "duration": "P90D",
      "fileFormat": "Csv",
      "limit": 5000,
      "header": ""
    },
    "trigger": {
      "triggerType": "OnDemand"
    },
    "status": "ACTIVE"
  }
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "reportDefinitionId": "7f6fY6ABLgrkzSeVjlGr"
}
```

## 删除报告定义 API

删除报告定义。删除定义不会删除已从中生成的报告。

### 端点

```json
DELETE _plugins/_reports/definition/{report_definition_id}
```

### 示例请求

```json
DELETE _plugins/_reports/definition/7f6fY6ABLgrkzSeVjlGr
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "reportDefinitionId": "7f6fY6ABLgrkzSeVjlGr"
}
```

## 生成按需报告 API

从现有报告定义创建报告实例。响应记录使用的定义和捕获的时间范围。要检索文件内容，请参阅[下载报告内容](#下载报告内容)。

### 端点

```json
POST _plugins/_reports/on_demand/{report_definition_id}
```

### 示例请求

```json
POST _plugins/_reports/on_demand/7f6fY6ABLgrkzSeVjlGr
{}
```
{% include copy-curl.html %}

### 响应体字段

下表列出了响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `reportInstance.id` | String | 报告实例的 ID。|
| `reportInstance.beginTimeMs` | Integer | 捕获的时间范围的开始，自纪元以来的毫秒数。|
| `reportInstance.endTimeMs` | Integer | 捕获的时间范围的结束，自纪元以来的毫秒数。|
| `reportInstance.reportDefinitionDetails` | Object | 用于生成实例的报告定义。|
| `reportInstance.status` | String | 报告实例的状态，如 `Success`。|

## 列出报告实例 API

检索集群中生成的报告实例。

### 端点

```json
GET _plugins/_reports/instances
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `fromIndex` | Integer | 要返回的第一个实例的索引。默认为 `0`。|
| `maxItems` | Integer | 要返回的最大实例数。|

### 示例请求

```json
GET _plugins/_reports/instances?fromIndex=0&maxItems=2
```
{% include copy-curl.html %}

## 获取报告实例 API

检索单个报告实例。

### 端点

```json
GET _plugins/_reports/instance/{report_instance_id}
```

### 示例请求

```json
GET _plugins/_reports/instance/7v6fY6ABLgrkzSeVpVGM
```
{% include copy-curl.html %}

## 下载报告内容

OpenSearch 端点管理报告元数据，不返回报告文件。要检索内容，请使用报告定义的 ID 调用 OpenSearch Dashboards 报告端点:

```json
POST {osd_host}:{port}/api/reporting/generateReport/{report_definition_id}
```

此端点需要 `osd-xsrf: true` 标头和以下查询参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `timezone` | String | 用于解释报告时间范围的时区，如 `UTC`。必需。|
| `dateFormat` | String | 应用于输出中日期字段的格式，如 `MMM D, YYYY @ HH:mm:ss.SSS`。必需。|
| `csvSeparator` | String | 用于分隔 `Csv` 输出中值的字符。必需。|
| `allowLeadingWildcards` | Boolean | 保存的搜索查询是否可以以通配符开头。必需。|

### 示例请求

以下请求下载报告定义的 CSV 内容:

```bash
curl -X POST \
  -H 'osd-xsrf: true' \
  -H 'Content-Type: application/json' \
  'http://localhost:5601/api/reporting/generateReport/7f6fY6ABLgrkzSeVjlGr?timezone=UTC&dateFormat=MMM%20D,%20YYYY%20@%20HH:mm:ss.SSS&csvSeparator=,&allowLeadingWildcards=true' \
  -d '{}'
```
{% include copy.html %}

### 示例响应

对于 `Csv` 报告，`data` 字段包含文件内容作为文本:

```json
{
  "data": "order_date,customer_name,price\n\"Aug 1, 2026 @ 10:00:00.000\",Alice,24.99\n\"Aug 2, 2026 @ 11:00:00.000\",Bob,13.5\n\"Aug 3, 2026 @ 12:00:00.000\",Carla,99",
  "filename": "Orders CSV_2026-09-02T19:34:25.546Z_4e4bc6a0-a705-11f1-b9f2-73596a0bfb5c.csv"
}
```

对于 `Xlsx` 报告，`data` 字段包含 Base64 编码的数据 URL 而不是文本。

如果 `data` 是空字符串，报告定义的 `duration` 没有与任何文档重叠。增加 `duration` 以便以当前时间结束的时间范围包含您的数据。
{: .tip}

在 OpenSearch 2.16 及更早版本中，CSV 报告具有不可配置的 10,000 行限制。从 2.17 版本开始，使用报告定义中的 `limit` 字段设置限制。
{: .note}

## 相关文档

- [使用 OpenSearch Dashboards 进行报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-dashboard-index/)
- [保存对象 API]({{site.url}}{{site.baseurl}}/dashboards/management/saved-objects-api/)
- [报告定义访问控制]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-definition-access-control/)
- [报告实例访问控制]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-instance-access-control/)
