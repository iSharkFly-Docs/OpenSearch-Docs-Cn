---
layout: default
title: 管理预测器
nav_order: 8
parent: 预测
has_children: false
---

# 管理预测器

在[创建预测器]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/getting-started/)后，您可以使用**详细信息**页面管理其生命周期和配置。这包括启动或停止预测器、更新其设置或完全删除它。使用此页面监视预测器状态、排除问题并随时间微调行为。

## 预测器表

**预测器**表提供了您配置的每个预测器的概览。

| 列 | 描述 |
|--------|-------------|
| **名称** | 您在创建预测器时分配的名称。 |
| **状态** | 当前生命周期状态——例如，`运行中`、`初始化中`或`测试完成`。点击 <i class="euiIcon euiIcon--xs euiIcon--expand"></i> 图标以获取更多信息，包括最近状态更改的时间戳和任何失败消息。 |
| **索引** | 预测器读取的源索引或别名。 |
| **最后更新** | 最近配置更改的时间戳。 |
| **快速操作** | 根据预测器的当前状态，显示上下文感知按钮，如**启动**、**停止**或**删除**。 |

## 执行状态

预测器（即底层预测作业）可以处于以下任何状态。标记为*自动*的转换在没有用户操作的情况下发生；其他转换需要您手动选择**启动**或**停止**。

| 状态 | 描述 | 典型触发器 |
|-------|-------------|------------------|
| **非活动** | 预测器已创建但从未启动。 | 无。 |
| **非活动：已停止** | 预测器在运行后被手动停止。 | 用户选择**停止预测**。 |
| **等待数据以初始化预测** | 作业正在尝试启动但缺少足够的历史数据。 | 自动。 |
| **等待数据以重启预测** | 作业在数据间隙后正在恢复并等待新数据。 | 数据中断后自动。 |
| **初始化测试** | 正在为一次性回测构建模型。 | 在**创建并测试**或**开始测试**时自动。 |
| **测试完成** | 回测已完成，作业不再运行。 | 自动。 |
| **初始化预测** | 正在为持续的实时预测训练模型。 | 选择**开始预测**后自动。 |
| **运行中** | 作业正在流式传输实时数据并生成预测。 | 初始化成功完成时自动。 |
| **初始化测试失败** | 测试失败，通常是由于数据不足。 | 自动。 |
| **初始化预测失败** | 实时模式初始化失败。 | 自动。 |
| **预测失败** | 作业启动但遇到运行时错误，例如分片故障。 | 自动但需要用户关注。 |

下图说明了状态之间的关系和转换。

![Forecast state diagram]({{site.url}}{{site.baseurl}}/images/forecast/state.png){: width="1600" height="1600" }

## 查找和过滤预测器

如果您有许多预测器，请使用表底部的分页控件在页面之间导航。您还可以使用搜索栏按**名称**、**状态**或**索引**进行过滤，这在管理大量预测器时会很有帮助。

## 对预测值发出警报

由于预测结果索引不是系统索引，因此您可以像对任何其他用户索引一样为结果索引创建[告警监视器]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/)。

### 示例警报监视器

例如，以下是高基数预测器的监视器。您可以修改计划、查询和聚合以匹配您的用例：

{% raw %}
```json
{
   "name": "test",
   "type": "monitor",
   "monitor_type": "query_level_monitor",
   "enabled": true,
   "schedule": {
      "period": {
         "unit": "MINUTES",
         "interval": 1
      }
   },
   "inputs": [
      {
         "search": {
            "indices": [
               "opensearch-forecast-results*"
            ],
            "query": {
               "size": 1,
               "query": {
                  "bool": {
                     "filter": [
                        {
                           "range": {
                              "execution_end_time": {
                                 "from": "{{period_end}}||-15m",
                                 "to": "{{period_end}}",
                                 "include_lower": true,
                                 "include_upper": true,
                                 "format": "epoch_millis",
                                 "boost": 1
                              }
                           }
                        }
                     ],
                     "adjust_pure_negative": true,
                     "boost": 1
                  }
               },
               "aggregations": {
                  "metric": {
                     "max": {
                        "field": "forecast_upper_bound"
                     }
                  }
               }
            }
         }
      }
   ],
   "triggers": [
      {
         "query_level_trigger": {
            "id": "29oAl5cB5QuI4WJQ3hnx",
            "name": "breach",
            "severity": "1",
            "condition": {
               "script": {
                  "source": "return ctx.results[0].aggregations.metric.value == null ? false : ctx.results[0].aggregations.metric.value > 10000",
                  "lang": "painless"
               }
            },
            "actions": [
               {
                  "id": "notification378084",
                  "name": "email",
                  "destination_id": "2uzIlpcBMf-0-aT5HOtn",
                  "message_template": {
                     "source": "Monitor **{{ctx.monitor.name}}** entered **ALERT** state — please investigate.\n\nTrigger    : {{ctx.trigger.name}}\nSeverity   : {{ctx.trigger.severity}}\nTime range : {{ctx.periodStart}} → {{ctx.periodEnd}} UTC\n\nEntity\n{{#ctx.results.0.hits.hits.0._source.entity}}\n  • {{name}} = {{value}}\n{{/ctx.results.0.hits.hits.0._source.entity}}\n",
                     "lang": "mustache"
                  },
                  "throttle_enabled": true,
                  "subject_template": {
                     "source": "Alerting Notification action",
                     "lang": "mustache"
                  },
                  "throttle": {
                     "value": 15,
                     "unit": "MINUTES"
                  }
               }
            ]
         }
      }
   ],
   "ui_metadata": {
      "schedule": {
         "timezone": null,
         "frequency": "interval",
         "period": {
            "unit": "MINUTES",
            "interval": 1
         },
         "daily": 0,
         "weekly": {
            "tue": false,
            "wed": false,
            "thur": false,
            "sat": false,
            "fri": false,
            "mon": false,
            "sun": false
         },
         "monthly": {
            "type": "day",
            "day": 1
         },
         "cronExpression": "0 */1 * * *"
      },
      "monitor_type": "query_level_monitor",
      "search": {
         "searchType": "query",
         "timeField": "execution_end_time",
         "aggregations": [
            {
               "aggregationType": "max",
               "fieldName": "forecast_upper_bound"
            }
         ],
         "groupBy": [],
         "bucketValue": 15,
         "bucketUnitOfTime": "m",
         "filters": []
      }
   }
}
```
{% endraw %}
{% include copy-curl.html %}

### 监视器设计

下表解释了示例警报监视器中使用的每个设计选择及其重要性。

| 设计选择 | 理由 |
|---------------|-----------|
| 搜索输入中的 `size: 1` | 检索单个文档，以便您可以在通知中引用 `ctx.results.0.hits.hits.0` 以识别触发警报的实体（例如 `host` 或 `service`）。 |
| `execution_end_time` 范围 `"now-15m"` → `now` | 过滤结果创建时间戳，该时间戳反映预测生成的时间。这避免了由摄取延迟引起的延迟。如果您的索引包含延迟到达的数据（例如回填日志），请避免过滤 `data_end_time`。 |
| `max(forecast_upper_bound)` 作为指标 | 检测上界峰值。替代方案包括：<br> `min(forecast_lower_bound)` 用于突然下降。<br> `avg(forecast_value)` 用于趋势转变。<br> 有关其他字段，请参阅[预测结果架构](https://github.com/opensearch-project/anomaly-detection/blob/main/src/main/resources/mappings/forecast-results.json)。 |
| 索引模式 `opensearch-forecast-results*` | 匹配默认结果索引模式。如果您将结果路由到自定义索引，请更新此模式，例如 `opensearch-forecast-result-abc*`。 |
| 可选的 `forecaster_id` 术语过滤器 | 使用此过滤器定位特定预测器并避免匹配不相关的预测。 |
| 每 1 分钟监视一次，查询窗口 15 分钟 | 每分钟评估预测以快速检测异常。15 分钟的回看窗口增加了对定时延迟的弹性。结合 15 分钟的警报节流，这避免了同一事件的重复通知。 |
| Mustache 块打印所有实体维度 | 显示单维度（`host=server_3`）和多维度（`host=server_3`，`service=auth`）实体值。您还可以包含指向预过滤仪表板的链接以加快分类。 |
| 阈值 | 使用 OpenSearch Dashboards 可视化编辑器分析最近的预测值，并确定可靠指示异常的适当阈值。 |


### 示例警报

以下示例显示了由监视器生成的示例警报电子邮件，该监视器检测预测值何时突破定义的阈值。在这种情况下，监视器正在跟踪高基数预测器，并为特定实体（`host = server_3`）触发了警报：

```
Monitor **test** entered **ALERT** state — please investigate.

Trigger    : breach
Severity   : 1
Time range : 2025-06-22T09:56:14.490Z → 2025-06-22T09:57:14.490Z UTC

Entity
  • host = server_3
```

## 后续步骤

在设置和管理预测器后，您可能希望控制谁可以访问和修改它们。要了解如何管理权限、保护结果索引和应用细粒度访问控制，请参阅[安全性页面]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/security/)。
