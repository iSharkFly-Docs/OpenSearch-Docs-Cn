---
layout: default
title: 复合监控器
nav_order: 25
parent: 监控器
grand_parent: 告警
has_children: false
redirect_from:
 - /observing-your-data/alerting/composite-monitors/
---

# 复合监控器

---

<details markdown="block">
  <summary>
    目录
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 关于复合监控器

告警插件的基本[监控器类型]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/#monitor-types)设计用于定义单一触发器类型。例如，按文档监控器可以根据查询与文档的匹配触发告警，而按桶监控器可以根据针对数据源中聚合值的查询触发告警。复合监控器将多个监控器按顺序组合，根据多个条件分析数据源，然后使用它们各自的告警生成单个链式告警。这使你能够从数据源中获取更细粒度的信息，而且不需要手动协调各个独立监控器的调度。

复合监控器通过以下方式消除了基本监控器的限制：

* 复合监控器使你能够通过组合多种类型监控器生成的触发器来创建复杂查询。
* 它们能够定义作为单次执行运行的规则和查询管道。
* 它们向用户发送单个告警，而不是来自工作流中各个监控器的多个告警。
* 它们通过按顺序运行多个监控器和多种类型的监控器，提供给定数据源的更完整视图，创建更聚焦的结果并减少结果中的噪音。


## 关键术语

下表中的关键术语描述了复合监控器的基本概念。有关所有类型监控器通用的其他术语，请参阅告警部分中的[关键术语]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/index/#key-terms)。

| 术语 | 定义 |
| :--- | :--- |
| 复合监控器 | 复合监控器是一种支持在顺序工作流中执行多个监控器的监控器类型。它支持配置触发器以创建链式告警。 |
| 委托监控器 | 委托监控器根据其在复合监控器定义中的顺序依次执行。当委托监控器的触发条件满足时，它会生成审计告警。然后，此审计告警成为复合监控器触发器的条件。复合监控器支持按查询、按桶和按文档监控器作为委托监控器。 |
| 工作流 ID | 工作流 ID 为所有委托监控器的整个工作流提供标识符。它与复合监控器的监控器 ID 同���。 |
| 链式告警 | 当委托监控器生成审计告警时，复合监控器触发器会生成链式告警。链式告警触发条件支持使用逻辑运算符 `AND`、`OR` 和 `NOT`，因此你可以将多个函数组合成单个表达式。 |
| 审计告警 | 委托监控器以**审计**状态生成告警。用户不会收到关于每个单独审计告警的通知，也不需要确认它们。审计告警用于评估复合监控器中的链式告警触发条件。 |
| 执行 | 按照复合监控器配置中定义的顺序运行所有委托监控器的单次运行。 |

## 基本工作流

你可以通过在工作流中组合各个监控器来创建复合监控器，该工作流按定义的顺序执行每个监控器。当来自委托监控器的各个审计告警满足复合监控器的触发条件时，复合监控器会生成自己的链式告警。考虑以下事件序列来理解配置了两个委托监控器的简单复合监控器如何执行其工作流。在此示例中，当第一个监控器和第二个监控器都生成告警时，复合监控器的触发条件满足。

1. 复合监控器开始执行并将其委托给第一个监控器。第一个监控器的触发条件满足，它生成审计告警。
1. 然后复合监控器将执行委托给第二个监控器。第二个监控器的触发条件也满足，它生成自己的审计告警。
1. 因为复合监控器的触发条件要求第一个和第二个监控器都生成审计告警，所以复合监控器随后触发链式告警。
1. 如果在复合监控器的定义中配置了通知，用户会收到关于链式告警的通知。但是，他们不会收到由两个委托监控器生成的各个审计告警。

在这个简单示例中，第一个监控器可能是配置为使用三个不同查询分析数据源的按文档监控器，而第二个监控器可能是按客户端 IP 聚合数据的按桶监控器。通过组合每个委托监控器的要求，复合监控器聚焦于决定是否生成告警的条件。这可以提高告警的意义，同时消除不提供确定性价值的无关告警。


## 使用 API 管理复合监控器

你可以使用 OpenSearch REST API 或 [OpenSearch Dashboards](#creating-composite-monitors-in-opensearch-dashboards) 管理复合监控器。本节描述复合监控器的 API 功能。

### 创建复合监控器

此 API 允许你创建复合监控器。

```json
POST _plugins/_alerting/workflows
```
{% include copy-curl.html %}

#### 请求字段

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `schedule` | 对象 | 确定执行运行频率的计划。 |
| `schedule.period.interval` | 数字 | 接受数值来设置执行运行的频率。 |
| `schedule.period.unit` | 对象 | 间隔的时间测量单位：`SECONDS`、`MINUTES`、`HOURS`、`DAYS`。 |
| `inputs` | 对象 | 接受输入来定义委托监控器，指定委托监控器及其在执行序列中的顺序。 |
| `inputs.composite_input.sequence.delegates` | 对象 | 构成复合监控器基础的各个监控器的设置。 |
| `inputs.composite_input.sequence.delegates.order` | 数字 | 指定监控器在执行中运行的顺序。 |
| `inputs.composite_input.sequence.delegates.monitor_id` | 字符串 | 监控器的唯一标识符。 |
| `enabled_time` | 数字 | 启用监控器的时间。以纪元时间表示。 |
| `enabled` | 布尔值 | 确定复合监控器是否启用的设置。将其设置为 `true` 可启用复合监控器。默认为 `true`。 |
| `workflow_type` | 字符串 | 对于复合监控器，设置为 `composite`。 |
| `triggers` | 对象 | 各个告警触发器的详细信息。 |
| `triggers.chained_alert_trigger` | 对象 | 每个单独告警触发器的详细信息。每个监控器的告警触发器都需要其配置的设置。 |
| `triggers.chained_alert_trigger.id` | 字符串 | 告警触发器的唯一标识符。 |
| `triggers.chained_alert_trigger.name` | 字符串 | 告警触发器的名称。 |
| `triggers.chained_alert_trigger.severity` | 数字 | 告警严重性。1 = 最高；2 = 高；3 = 中；4 = 低；5 = 最低。 |
| `triggers.chained_alert_trigger.condition.script` | 对象 | 确定触发告警条件的脚本详细信息。 |
| `triggers.chained_alert_trigger.condition.script.source` | 字符串 | 定义触发告警条件的 Painless 脚本。 |
| `triggers.chained_alert_trigger.condition.script.lang` | 字符串 | 对于 Painless 脚本语言，输入 `painless`。 |
| `actions` | 对象 | 提供配置告警通知的字段。 |

#### 示例请求

```json
POST _plugins/_alerting/workflows
{
	"last_update_time": 1679468231835,
	"owner": "alerting",
	"type": "workflow",
	"schedule": {
		"period": {
			"interval": 1,
			"unit": "MINUTES"
		}
	},
	"inputs": [{
		"composite_input": {
			"sequence": {
				"delegates": [{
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
	}],
	"enabled_time": 1679468231835,
	"enabled": true,
	"workflow_type": "composite",
	"name": "scale_up",
	"triggers": [{
			"chained_alert_trigger": {
				"id": "m1ANDm2",
				"name": "jnkjn",
				"severity": "1",
				"condition": {
					"script": {
						"source": "(monitor[id=grsbCIcBvEHfkjWFeCqb] && monitor[id=agasbCIcBvEHfkjWFeCqa])",
						"lang": "painless"
					}
				}
			},
			"actions": [{
				"name": "test-action",
				"destination_id": "ld7912sBlQ5JUWWFThoW",
				"message_template": {
					"source": "This is my message body."
				},
				"throttle_enabled": true,
				"throttle": {
					"value": 27,
					"unit": "MINUTES"
				},
				"subject_template": {
					"source": "TheSubject"
				}
			}]
		},
		{
			"chained_alert_trigger": {
				"id": "m1ORm2",
				"name": "jnkjn",
				"severity": "1",
				"condition": {
					"script": {
						"source": "(monitor[id=grsbCIcBvEHfkjWFeCqb] || monitor[id=agasbCIcBvEHfkjWFeCqa])",
						"lang": "painless"
					}
				}
			}
		}
	]
}
```
{% include copy-curl.html %}

#### 使用 Painless 脚本语言定义链式告警触发条件

复合监控器配置使用 Painless 脚本语言来定义生成链式告警的条件。条件应用于复合监控器的每次执行。你在请求的 `triggers.chained_alert_triggers.condition.script.source` 字段中定义告警触发条件。使用 Painless 语法，你可以使用基本布尔运算符 AND、OR、NOT 和优先级对监控器之间的链接应用逻辑：

* AND = `&&`
* OR = `||`
* NOT = `!`
* 优先级 = `()`

请参阅以下示例以了解每个运算符在监控器定义中的使用方式。

* **示例 1**
   
   `monitor[id=1] && monitor[id=2]`
   
   以下委托监控器条件将在监控器 #1 和监控器 #2 都生成告警时触发复合监控器产生链式告警。

* **示例 2**
   
   `monitor[id=1] || !monitor[id=2]`

   以下条件将在监控器 #1 生成告警或监控器 #2 不生成告警时触发复合监控器产生链式告警。

* **示例 3**
   
   `monitor[id=1] && (monitor[id=2] || monitor[id=3])`

   以下条件将在监控器 #1 生成告警且监控器 #2 或监控器 #3 生成告警时触发复合监控器产生链式告警。
   
Painless 脚本中监控器 ID 的顺序不定义监控器的执行序列。监控器执行序列在请求的 `inputs.composite_input.sequence.delegates.order` 字段中定义。
{: .note }


### 获取复合监控器

此 API 检索指定监控器的信息。

```json
GET _plugins/_alerting/workflows/<workflow_id>
```
{% include copy-curl.html %}

#### 路径参数

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | 字符串 | 复合监控器的[工作流 ID](#关键术语)。 |


### 更新复合监控器

此 API 更新复合监控器的详细信息。有关请求字段的描述，请参阅[创建复合监控器](#创建复合监控器)。

#### 示例请求

```json
PUT _plugins/_alerting/workflows/<workflow_id>
{
    "owner": "security_analytics",
    "type": "workflow",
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
    "enabled_time": 1679468231835,
    "enabled": true,
    "workflow_type": "composite",
    "name": "NTxdwApKbv"
}
```
{% include copy-curl.html %}


### 删除复合监控器

```json
DELETE _plugins/_alerting/workflows/<workflow_id>
```
{% include copy-curl.html %}


### 执行复合监控器

此 API 开始复合监控器的工作流执行：

```json
POST /_plugins/_alerting/workflows/<workflow_id>/_execute
```
{% include copy-curl.html %}

#### 示例响应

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


### 获取链式告警

此 API 返回复合监控器工作流中生成的链式告警数组：

```json
GET /_plugins/_alerting/workflows/alerts?workflowIds=<workflow_ids>&getAssociatedAlerts=true
```

#### 查询参数

| 字段 | 类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `workflowIds` | 数组 | 否 | 使用此参数时，返回由指定工作流创建的告警。 |
| `getAssociatedAlerts` | 布尔值 | 否 | 当为 `true` 时，响应返回复合监控器用于创建链式告警的审计告警。默认为 `false`。 |


#### 示例响应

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

#### 请求字段

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `alerts` | 数组 | 由复合监控器生成的链式告警列表。 |
| `associatedAlerts` | 数组 | 由委托监控器生成的审计告警列表。 |


### 确认链式告警

[获取告警后](#获取链式告警)，你可以在一次调用中确认多个活动告警。如果告警已经处于 ERROR、COMPLETED 或 ACKNOWLEDGED 状态，它会出现在失败数组中。

```json
POST _plugins/_alerting/workflows/<workflow_id>/_acknowledge/alerts
{
    "alerts": ["eQURa3gBKo1jAh6qUo49"]
}
```
{% include copy-curl.html %}

#### 请求字段

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `alerts` | 数组 | 按 ID 列出的告警列表。结果包括系统确认的告警以及系统无法识别的告警。 |

#### 示例响应

```json
{
    "success": [
    "eQURa3gBKo1jAh6qUo49"
    ],
    "failed": []
}
```

## 在 OpenSearch Dashboards 中创建复合监控器

首先导航到 OpenSearch Dashboards 中的**创建监控器**页面：**告警 > 监控器**，然后选择**创建监控器**。为监控器命名，然后选择**复合监控器**作为监控器类型。创建复合监控器工作流和触发条件的步骤因你使用**可视化编辑器**还是**提取查询编辑器**而异。前者提供基本的 UI 选择器来定义复合监控器，而后者允许你使用脚本构建工作流和触发条件。决定使用哪种方法后，请参阅相应的部分。

### 可视化编辑器

要使用可视化编辑器定义工作流和触发条件，请在**监控器定义方法**部分选择**可视化编辑器**单选按钮。如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/alerting/vis-editor.png" alt="选择可视化编辑器" width="50%">

要在可视化编辑器中完成复合监控器的创建，请按照以下步骤操作：

1. 在**频率**下拉列表中，选择**按间隔**、**每天**、**每周**、**每月**或**自定义 cron 表达式**：
  * **按间隔** — 允许你根据指定的分钟数、小时数或天数重复运行计划。
  * **每天** — 指定一天中的时间和时区。
  * **每周** — 指定一周中的某一天、一天中的时间和时区。
  * **每月** — 指定一个月中的某一天、一天中的时间和时区。
  * **自定义 cron 表达式** — 为计划创建自定义 cron 表达式。使用 **cron 表达式**链接获取创建这些表达式的帮助，或参阅 [Cron 表达式参考]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/cron/)。

1. 在**委托监控器**部分，通过在下拉列表中选择你想要包含在工作流中的各个监控器来输入它们。在**可视化编辑器**中，你选择监控器的顺序决定了它们在工作流中的顺序。
  
   选择**添加另一个监控器**以添加另一个下拉列表。最少需要两个委托监控器，最多允许 10 个。请记住，复合监控器支持按查询、按桶和按文档监控器作为委托监控器。
   
   在每个下拉列表旁边，你可以选择查看监控器图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/view-monitor-icon.png" class="inline-icon" alt="查看监控器图标"/>{:/}) 来打开监控器的详细信息窗口并查看有关它的信息。
   
1. 为复合监控器定义一个或多个触发器。在**触发器**部分，选择**添加触发器**。添加触发器名称，然后定义触发条件。
    * 使用**选择委托监控器**标签打开如下图所示的弹出窗口。
    
    <img src="{{site.url}}{{site.baseurl}}/images/alerting/trigger1.png" alt="此弹出窗口显示选择委托监控器和触发条件运算符的选项" width="50%">
    
    * 使用**选择委托监控器**下拉列表从上一步定义的委托监控器中选择一个。对于第一个委托监控器，如果你愿意，可以选择 NOT 作为运算符。监控器填充到字段后，如果需要，你可以使用列表右侧的垃圾桶图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/alerting/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/}) 来移除监控器。
    * 选择第一个监控器右侧的加号 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/alerting/plus-sign-icon.png" class="inline-icon" alt="加号"/>{:/}) 来选择第二个委托监控器。选择第二个监控器后，选择 `AND`、`OR`、`AND NOT` 或 `OR NOT` 中的一个运算符来应用两个监控器之间的条件。应用运算符后，你可以选择运算符再次打开弹出窗口并更改选择。
    * 选择告警的严重性级别。选项包括 **1（最高）**、**2（高）**、**3（中）**、**4（低）** 和 **5（最低）**。
    * 在**通知**部分，从下拉列表中选择通知渠道。如果不存在渠道，选择下拉列表右侧的**管理渠道**标签来设置通知渠道。有关通知的更多信息，请参阅[通知]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)文档。你也可以选择**添加通知**为告警触发器指定其他通知。
      
      所有监控器类型的通知都是可选的。
      {: .note }

    * 要定义其他触发器，选择**添加另一个触发器**。你最多可以有 10 个触发器。选择屏幕右侧的**移除触发器**来移除触发器。
    
1. 完成监控器工作流并定义触发器后，选择屏幕右下角的**创建**。复合监控器已创建，监控器的详细信息窗口打开。

### 提取查询编辑器

要使用提取查询编辑器定义工作流和触发器，请在**监控器定义方法**部分选择**提取查询编辑器**单选按钮。如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/alerting/extract-q-editor.png" alt="选择提取查询编辑器" width="50%">

提取查询编辑器遵循与可视化编辑器相同的一般步骤，但它允许你使用 API 查询的提取来构建复合监控器工作流和告警触发器。这使你能够创建可视化编辑器不支持的更高级配置。以下部分提供了这两个字段各自内容的示例。复合监控器创建的所有其他步骤与可视化编辑器中的步骤相同。

* **定义工作流**
  
  在**定义工作流**字段中，输入一个定义委托监控器及其在工作流中顺序的序列。以下示例显示了工作流中包含的委托监控器及其在序列中的顺序：

  ```json
  {
      "sequence": {
          "delegates": [
              {
                  "order": 1,
                  "monitor_id": "0TgBZokB2ZtsLaRvXz70"
              },
              {
                  "order": 2,
                  "monitor_id": "8jgBZokB2ZtsLaRv6z4N"
              }
          ]
      }
  }
  ```
  
  工作流中包含的所有委托监控器都需要 `monitor_id` 和 `order` 值。
  
* **触发条件**
  
  在**触发条件**字段中，输入将用于定义它们之间条件的监控器和运算符。此字段要求触发条件以 Painless 脚本语言格式化。要了解如何为触发条件形成这些脚本，请参阅[使用 Painless 脚本语言定义链式告警触发条件](#使用-painless-脚本语言定义链式告警触发条件)。

  以下示例显示了一个触发条件，要求第一个监控器或第二个监控器生成审计告警，复合监控器才能生成链式告警：

  ```painless
  (monitor[id=8d36S4kB0DWOHH7wpkET] || monitor[id=4t36S4kB0DWOHH7wL0Hk])
  ```

### 查看监控器详情

创建复合监控器后，它会出现在**监控器**选项卡的监控器列表中。**类型**列指示监控器的类型，包括复合监控器类型。**与复合监控器的关联**列提供基本监控器作为委托监控器在多少个复合监控器中使用的计数。选择**监控器名称**列中的监控器以打开其详细信息窗口。

对于复合监控器，详细信息窗口的**告警**部分包括**操作**列，其中包含查看详情图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/view-monitor-icon.png" class="inline-icon" alt="查看监控器图标"/>{:/})。下图显示了**操作**列作为最右边的最后一列。

<img src="{{site.url}}{{site.baseurl}}/images/alerting/comp-details-alerts.png" alt="监控器详细信息窗口的告警部分" width="75%">

选择此图标以打开**告警详情**窗口。此窗口显示作为生成链式告警的执行一部分的所有审计告警，并包括生成审计告警的委托监控器。选择窗口右上角的 **X** 关闭**告警详情**。

返回监控器详细信息窗口的**告警**部分后，你可以选择**告警开始时间**左侧的复选框来高亮显示告警。告警高亮显示后，你可以选择此部分右上方的**确认**。告警被确认，**状态**列中的状态从"活动"更改为"已确认"。
