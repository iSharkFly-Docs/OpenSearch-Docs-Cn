---
layout: default
title: 复合监控器 API
parent: 告警
nav_order: 65
---

# 复合监控器 API

使用复合监控器 API 创建和管理[复合监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/composite-monitors/)及其链式告警。在 API 中，复合监控器称为 _workflow_（工作流），其 ID 为 workflow ID。

## 创建复合监控器

创建一个复合监控器。

### 端点

```json
POST _plugins/_alerting/workflows
```

### 请求正文字段

下表列出了可用的请求正文字段。

字段 | 数据类型 | 必需 | 描述
:--- | :--- | :--- | :---
`name` | String | 必需 | 复合监控器的名称。
`workflow_type` | String | 必需 | 设置为 `composite`。
`schedule` | Object | 必需 | 复合监控器的运行频率。请参阅 [`schedule` 对象](#the-schedule-object)。
`inputs` | Array | 必需 | 委托监控器及其运行顺序。请参阅 [`inputs` 数组](#the-inputs-array)。
`triggers` | Array | 可选 | 生成链式告警的触发器。请参阅 [`triggers` 数组](#the-triggers-array)。
`enabled` | Boolean | 可选 | 复合监控器是否启用。默认值为 `true`。

### `schedule` 对象

`schedule` 对象包含 `period` 对象，该对象包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`interval` | Integer | 运行之间的时间单位数。
`unit` | String | 间隔的时间单位。有效值为 `MINUTES`、`HOURS` 和 `DAYS`。

### `inputs` 数组

`inputs` 数组包含一个带有 `composite_input.sequence.delegates` 数组的对象。`delegates` 数组中的每个对象包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`order` | Integer | 委托监控器在序列中的位置。委托监控器按升序运行。
`monitor_id` | String | 委托监控器的 ID。复合监控器支持按查询、按桶和按文档监控器作为委托监控器。

### `triggers` 数组

`triggers` 数组中的每个对象包含一个 `chained_alert_trigger` 对象，该对象包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`id` | String | 触发器 ID。
`name` | String | 触发器名称。
`severity` | String | 告警严重性，从 `1`（最高）到 `5`（最低）。
`condition` | Object | 触发器条件。包含一个 `script` 对象，其中 `source` 是生成链式告警的 Painless 条件，`lang` 是 `painless`。请参阅[定义链式告警触发器条件](#defining-chained-alert-trigger-conditions)。
`actions` | Array | 满足触发器条件时执行的操作。有关操作字段，请参阅[操作]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/actions/)。

### 定义链式告警触发器条件

链式告警触发器条件使用 `monitor[id=<monitor-id>]` 引用委托监控器，当委托监控器在当前运行中生成告警时，该引用为 `true`。您可以使用以下运算符组合引用：

- `&&`（AND）
- `||`（OR）
- `!`（NOT）
- `()`（优先级）

例如：

- `monitor[id=1] && monitor[id=2]` 当监控器 1 和监控器 2 都生成告警时生成链式告警。
- `monitor[id=1] || !monitor[id=2]` 当监控器 1 生成告警或监控器 2 不生成告警时生成链式告警。
- `monitor[id=1] && (monitor[id=2] || monitor[id=3])` 当监控器 1 生成告警且监控器 2 或监控器 3 生成告警时生成链式告警。

条件中监控器 ID 的顺序不会影响委托监控器的运行顺序。运行顺序由 `delegates` 数组中的 `order` 字段设置。
{: .note }

### 示例请求

以下请求创建一个包含两个委托监控器和两个触发器的复合监控器。`Both monitors` 触发器在两个委托监控器都生成告警时生成链式告警。`Either monitor` 触发器在至少一个委托监控器生成告警时生成链式告警：

```json
POST _plugins/_alerting/workflows
{
  "name": "Traffic and errors",
  "workflow_type": "composite",
  "enabled": true,
  "schedule": {
    "period": {
      "interval": 1,
      "unit": "MINUTES"
    }
  },
  "inputs": [
    {
      "composite_input": {
        "sequence": {
          "delegates": [
            {
              "order": 1,
              "monitor_id": "grsbCIcBvEHfkjWFeCqb"
            },
            {
              "order": 2,
              "monitor_id": "agasbCIcBvEHfkjWFeCqa"
            }
          ]
        }
      }
    }
  ],
  "triggers": [
    {
      "chained_alert_trigger": {
        "id": "m1ANDm2",
        "name": "Both monitors",
        "severity": "1",
        "condition": {
          "script": {
            "source": "(monitor[id=grsbCIcBvEHfkjWFeCqb] && monitor[id=agasbCIcBvEHfkjWFeCqa])",
            "lang": "painless"
          }
        },
        "actions": []
      }
    },
    {
      "chained_alert_trigger": {
        "id": "m1ORm2",
        "name": "Either monitor",
        "severity": "2",
        "condition": {
          "script": {
            "source": "(monitor[id=grsbCIcBvEHfkjWFeCqb] || monitor[id=agasbCIcBvEHfkjWFeCqa])",
            "lang": "painless"
          }
        },
        "actions": []
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 获取复合监控器

返回复合监控器的配置。

### 端点

```json
GET _plugins/_alerting/workflows/{workflow_id}
```

### 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`workflow_id` | String | 复合监控器的 workflow ID。必需。

### 示例请求

```json
GET _plugins/_alerting/workflows/SX9egKEBrJhc2kcbnbU_
```
{% include copy-curl.html %}

## 更新复合监控器

替换复合监控器的配置。请求正文字段与[创建复合监控器](#create-composite-monitor)相同。

### 端点

```json
PUT _plugins/_alerting/workflows/{workflow_id}
```

### 示例请求

以下请求将复合监控器更改为每 5 分钟运行一次，并仅保留 `Both monitors` 触发器：

```json
PUT _plugins/_alerting/workflows/SX9egKEBrJhc2kcbnbU_
{
  "name": "Traffic and errors",
  "workflow_type": "composite",
  "enabled": true,
  "schedule": {
    "period": {
      "interval": 5,
      "unit": "MINUTES"
    }
  },
  "inputs": [
    {
      "composite_input": {
        "sequence": {
          "delegates": [
            {
              "order": 1,
              "monitor_id": "grsbCIcBvEHfkjWFeCqb"
            },
            {
              "order": 2,
              "monitor_id": "agasbCIcBvEHfkjWFeCqa"
            }
          ]
        }
      }
    }
  ],
  "triggers": [
    {
      "chained_alert_trigger": {
        "id": "m1ANDm2",
        "name": "Both monitors",
        "severity": "1",
        "condition": {
          "script": {
            "source": "(monitor[id=grsbCIcBvEHfkjWFeCqb] && monitor[id=agasbCIcBvEHfkjWFeCqa])",
            "lang": "painless"
          }
        },
        "actions": []
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 删除复合监控器

删除复合监控器。委托监控器不会被删除。

### 端点

```json
DELETE _plugins/_alerting/workflows/{workflow_id}
```

### 示例请求

```json
DELETE _plugins/_alerting/workflows/SX9egKEBrJhc2kcbnbU_
```
{% include copy-curl.html %}

## 执行复合监控器

立即运行复合监控器并返回触发器结果。

### 端点

```json
POST _plugins/_alerting/workflows/{workflow_id}/_execute
```

### 示例请求

```json
POST _plugins/_alerting/workflows/SX9egKEBrJhc2kcbnbU_/_execute
```
{% include copy-curl.html %}

### 示例响应

```json
{
    "execution_id": "I0GXeIgBYKBG2nHoiHCL_2023-06-01T20:18:48.511884_a9c1d055-9b70-49c2-b32a-716cff1f562e",
    "workflow_name": "scale_up",
    "workflow_id": "I0GXeIgBYKBG2nHoiHCL",
    "trigger_results": {
        "m1ANDm2": {
            "name": "jnkjn",
            "triggered": true,
            "action_results": {},
            "error": null
        },
        "m1ORm2": {
            "name": "jnkjn",
            "triggered": true,
            "action_results": {},
            "error": null
        }
    },
    "monitor_run_results": [{
            "monitor_name": "test triggers",
            "period_start": 1685650668501,
            "period_end": 1685650728501,
            "error": null,
            "input_results": {
                "results": [{
                    "bhjh": [
                        "OkGceIgBYKBG2nHoyHAn|test1",
                        "O0GceIgBYKBG2nHozHCW|test1"
                    ],
                    "nkjkj": [
                        "OkGceIgBYKBG2nHoyHAn|test1",
                        "O0GceIgBYKBG2nHozHCW|test1"
                    ],
                    "jknkjn": [
                        "OkGceIgBYKBG2nHoyHAn|test1",
                        "O0GceIgBYKBG2nHozHCW|test1"
                    ]
                }],
                "error": null
            },
            "trigger_results": {
                "NC3Dd4cBCDCIfBYtViLI": {
                    "name": "njkkj",
                    "triggeredDocs": [
                        "OkGceIgBYKBG2nHoyHAn|test1",
                        "O0GceIgBYKBG2nHozHCW|test1"
                    ],
                    "action_results": {},
                    "error": null
                }
            }
        },
        {
            "monitor_name": "test triggers 2",
            "period_start": 1685650668501,
            "period_end": 1685650728501,
            "error": null,
            "input_results": {
                "results": [{
                    "bhjh": [
                        "PEGceIgBYKBG2nHo1HCw|test",
                        "PUGceIgBYKBG2nHo3HA8|test"
                    ],
                    "nkjkj": [
                        "PEGceIgBYKBG2nHo1HCw|test",
                        "PUGceIgBYKBG2nHo3HA8|test"
                    ],
                    "jknkjn": [
                        "PEGceIgBYKBG2nHo1HCw|test",
                        "PUGceIgBYKBG2nHo3HA8|test"
                    ]
                }],
                "error": null
            },
            "trigger_results": {
                "NC3Dd4cBCDCIfBYtViLI": {
                    "name": "njkkj",
                    "triggeredDocs": [
                        "PEGceIgBYKBG2nHo1HCw|test",
                        "PUGceIgBYKBG2nHo3HA8|test"
                    ],
                    "action_results": {},
                    "error": null
                }
            }
        }
    ],
    "execution_start_time": "2023-06-01T20:18:48.511874Z",
    "execution_end_time": "2023-06-01T20:18:53.682405Z",
    "error": null
}
```

## 获取链式告警

返回复合监控器生成的链式告警。

### 端点

```json
GET _plugins/_alerting/workflows/alerts
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`workflowIds` | String | 以逗号分隔的 workflow ID 列表。仅返回这些复合监控器生成的告警。
`getAssociatedAlerts` | Boolean | 当为 `true` 时，响应还包含委托监控器生成的审计告警。默认值为 `false`。

### 示例请求

```json
GET _plugins/_alerting/workflows/alerts?workflowIds=SX9egKEBrJhc2kcbnbU_&getAssociatedAlerts=true
```
{% include copy-curl.html %}

### 示例响应

```json
{
    "alerts": [
        {
            "id": "PbQoZokBfd2ci_FqMGi6",
            "version": 1,
            "monitor_id": "",
            "workflow_id": "G7QoZokBfd2ci_FqD2iZ",
            "workflow_name": "scale_up",
            "associated_alert_ids": [
                "4e8256c5-529a-484c-bf7b-d3980c03e9a4",
                "513a8cb3-44bc-4eee-8aac-131be10b399e"
            ],
            "schema_version": -1,
            "monitor_version": -1,
            "monitor_name": "",
            "execution_id": "G7QoZokBfd2ci_FqD2iZ_2023-07-17T23:20:55.244970_edd977d2-c02b-4cbe-8a79-2aa7991c4191",
            "trigger_id": "m1ANDm2",
            "trigger_name": "jnkjn",
            "finding_ids": [],
            "related_doc_ids": [],
            "state": "ACTIVE",
            "error_message": null,
            "alert_history": [],
            "severity": "1",
            "action_execution_results": [],
            "start_time": 1689636057269,
            "last_notification_time": 1689636057270,
            "end_time": null,
            "acknowledged_time": null
        },
        {
            "id": "PrQoZokBfd2ci_FqMGj8",
            "version": 1,
            "monitor_id": "",
            "workflow_id": "G7QoZokBfd2ci_FqD2iZ",
            "workflow_name": "scale_up",
            "associated_alert_ids": [
                "4e8256c5-529a-484c-bf7b-d3980c03e9a4",
                "513a8cb3-44bc-4eee-8aac-131be10b399e"
            ],
            "schema_version": -1,
            "monitor_version": -1,
            "monitor_name": "",
            "execution_id": "G7QoZokBfd2ci_FqD2iZ_2023-07-17T23:20:55.244970_edd977d2-c02b-4cbe-8a79-2aa7991c4191",
            "trigger_id": "m1ORm2",
            "trigger_name": "jnkjn",
            "finding_ids": [],
            "related_doc_ids": [],
            "state": "ACTIVE",
            "error_message": null,
            "alert_history": [],
            "severity": "1",
            "action_execution_results": [],
            "start_time": 1689636057340,
            "last_notification_time": 1689636057340,
            "end_time": null,
            "acknowledged_time": null
        }
    ],
    "associatedAlerts": [
        {
            "id": "4e8256c5-529a-484c-bf7b-d3980c03e9a4",
            "version": -1,
            "monitor_id": "DrQoZokBfd2ci_FqCWh8",
            "workflow_id": "G7QoZokBfd2ci_FqD2iZ",
            "workflow_name": "",
            "associated_alert_ids": [],
            "schema_version": 5,
            "monitor_version": 1,
            "monitor_name": "test triggers",
            "execution_id": "G7QoZokBfd2ci_FqD2iZ_2023-07-17T23:20:55.244970_edd977d2-c02b-4cbe-8a79-2aa7991c4191",
            "trigger_id": "NC3Dd4cBCDCIfBYtViLI",
            "trigger_name": "njkkj",
            "finding_ids": [
                "277afca7-d5aa-46ed-8023-5449ece65d36"
            ],
            "related_doc_ids": [
                "H7QoZokBfd2ci_FqFmii|test1"
            ],
            "state": "AUDIT",
            "error_message": null,
            "alert_history": [],
            "severity": "1",
            "action_execution_results": [],
            "start_time": 1689636056410,
            "last_notification_time": 1689636056410,
            "end_time": null,
            "acknowledged_time": null
        },
        {
            "id": "513a8cb3-44bc-4eee-8aac-131be10b399e",
            "version": -1,
            "monitor_id": "EbQoZokBfd2ci_FqCmiR",
            "workflow_id": "G7QoZokBfd2ci_FqD2iZ",
            "workflow_name": "",
            "associated_alert_ids": [],
            "schema_version": 5,
            "monitor_version": 1,
            "monitor_name": "test triggers 2",
            "execution_id": "G7QoZokBfd2ci_FqD2iZ_2023-07-17T23:20:55.244970_edd977d2-c02b-4cbe-8a79-2aa7991c4191",
            "trigger_id": "NC3Dd4cBCDCIfBYtViLI",
            "trigger_name": "njkkj",
            "finding_ids": [
                "6d185585-a077-4dde-8e43-b4c01b9f3102"
            ],
            "related_doc_ids": [
                "ILQoZokBfd2ci_FqGmhb|test"
            ],
            "state": "AUDIT",
            "error_message": null,
            "alert_history": [],
            "severity": "1",
            "action_execution_results": [],
            "start_time": 1689636056943,
            "last_notification_time": 1689636056943,
            "end_time": null,
            "acknowledged_time": null
        }
    ],
    "totalAlerts": 2
}
```

### 响应正文字段

下表列出了所有响应正文字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`alerts` | Array | 复合监控器生成的链式告警。
`associatedAlerts` | Array | 委托监控器生成的审计告警。仅当 `getAssociatedAlerts` 为 `true` 时返回。
`totalAlerts` | Integer | 链式告警的总数。

## 确认链式告警

确认一个或多个活动链式告警。已处于 `ERROR`、`COMPLETED` 或 `ACKNOWLEDGED` 状态的告警将在 `failed` 数组中返回。

### 端点

```json
POST _plugins/_alerting/workflows/{workflow_id}/_acknowledge/alerts
```

### 请求正文字段

下表列出了可用的请求正文字段。

字段 | 数据类型 | 必需 | 描述
:--- | :--- | :--- | :---
`alerts` | Array of strings | 必需 | 要确认的告警 ID。要获取告警 ID，请使用[获取链式告警](#get-chained-alerts)。

### 示例请求

```json
POST _plugins/_alerting/workflows/SX9egKEBrJhc2kcbnbU_/_acknowledge/alerts
{
  "alerts": ["VH9egKEBrJhc2kcbnrU5"]
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "success": ["VH9egKEBrJhc2kcbnrU5"],
  "failed": []
}
```
