---
layout: default
title: 配置异常告警
nav_order: 20
parent: 异常检测
has_children: false
---

# 配置异常告警

创建[异常检测器]({{site.url}}{{site.baseurl}}/observing-your-data/ad/)后，您可以配置告警以便在异常发生时收到通知。要配置告警，请创建一个[告警监控器]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/)，如下图所示。有关如何创建告警监控器的说明，请参阅[创建告警监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/index/#creating-an-alert-monitor)。

![告警编辑器]({{site.url}}{{site.baseurl}}/images/anomaly-detection/alerting_editor.png){: width="800" height="800" }

在**监控器定义方法**中，选择以下方法之一来定义您的监控器：

- **异常检测器**：用于监控单个检测器的结果，对异常等级和置信度设置阈值。
- **提取查询编辑器**：用于监控多个检测器、编写复杂查询或创建高级触发器条件。



## 告警监控器示例

以下监控器专为高基数检测器设计。您可以修改调度、查询和聚合以匹配您的特定用例：

{% raw %}
```json
{
   "name": "ad-monitor",
   "type": "monitor",
   "monitor_type": "query_level_monitor",
   "enabled": true,
   "schedule": {
      "period": {
         "unit": "MINUTES",
         "interval": 2
      }
   },
   "inputs": [
      {
         "search": {
            "indices": [
               ".opendistro-anomaly-results*"
            ],
            "query": {
               "size": 1,
               "sort": [
                  {
                     "anomaly_grade": "desc"
                  },
                  {
                     "confidence": "desc"
                  }
               ],
               "query": {
                  "bool": {
                     "filter": [
                        {
                           "range": {
                              "execution_end_time": {
                                 "from": "{{period_end}}||-2m",
                                 "to": "{{period_end}}",
                                 "include_lower": true,
                                 "include_upper": true
                              }
                           }
                        },
                        {
                           "term": {
                              "detector_id": {
                                 "value": "oJzeoZkB8KmRTvydzJDF"
                              }
                           }
                        }
                     ]
                  }
               },
               "aggregations": {
                  "max_anomaly_grade": {
                     "max": {
                        "field": "anomaly_grade"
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
            "id": "i5zuoZkB8KmRTvydn5Hg",
            "name": "ad-trigger",
            "severity": "1",
            "condition": {
               "script": {
                  "source": "return ctx.results != null && ctx.results.length > 0 && ctx.results[0].aggregations != null && ctx.results[0].aggregations.max_anomaly_grade != null && ctx.results[0].hits.total.value > 0 && ctx.results[0].hits.hits[0]._source != null && ctx.results[0].hits.hits[0]._source.confidence != null && ctx.results[0].aggregations.max_anomaly_grade.value != null && ctx.results[0].aggregations.max_anomaly_grade.value > 0.7 && ctx.results[0].hits.hits[0]._source.confidence > 0.7",
                  "lang": "painless"
               }
            },
            "actions": [
               {
                  "id": "notification606448",
                  "name": "ad-action",
                  "destination_id": "fpzsoZkB8KmRTvydkZGQ",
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
                     "value": 2,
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
            "interval": 2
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
         "cronExpression": "0 */2 * * *"
      },
      "monitor_type": "query_level_monitor",
      "search": {
         "searchType": "ad",
         "timeField": "",
         "aggregations": [],
         "groupBy": [],
         "bucketValue": 1,
         "bucketUnitOfTime": "h",
         "filters": []
      }
   }
}
```
{% endraw %}
{% include copy.html %}

注意示例告警监控器中的以下关键配置：

- 搜索输入中的 **`"size": 1`**：检索单个文档，以便您可以在通知中引用 `ctx.results.0.hits.hits.0` 来识别触发告警的实体（例如 `host` 或 `service`）。

- **`execution_end_time` 范围 `"{{period_end}}||-2m"` → `"{{period_end}}"`**：根据检测器的 `execution_end_time` 过滤结果——即检测器完成运行并索引结果的时间。由于 OpenSearch 以近实时方式运行（结果不是即时的），索引和刷新操作会在文档变得可搜索之前引入延迟。为了考虑这种写入到搜索的延迟，此示例包含一个小的重叠时间（`-2m`）。根据您系统的最坏情况延迟指定重叠时间。避免使用 `data_end_time`（桶的逻辑结束时间），因为这可能会错过稍后到达的结果。

- **`"indices": [".opendistro-anomaly-results*"]`**：匹配默认结果索引模式。如果您将结果路由到自定义索引（如 `opensearch-ad-plugin-result-abc*`），请更新此模式。

- **`"detector_id": {"value": "oJzeoZkB8KmRTvydzJDF"}`**（可选）：使用此过滤器定位特定检测器，避免匹配来自其他检测器的不相关异常。

- **`"max_anomaly_grade"` 聚合**：检测时间窗口中最严重的异常。您可以使用异常结果索引中的任何字段进行聚合。有关其他字段，请参阅[异常结果映射]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/result-mapping/)。

- **每 2 分钟的监控器调度**：每 2 分钟评估一次结果以快速检测异常。结合 2 分钟的告警节流，这可以避免同一事件的重复通知。

- **触发器条件 `max_anomaly_grade.value > 0.7 && confidence > 0.7`**：设置适当的阈值，可靠地指示异常。根据您对误报和漏报的容忍度调整这些值。

- **带有实体块的 Mustache 模板**：在通知中显示单维度（`host=server_3`）和多维度（`host=server_3`、`service=auth`）实体值。您还可以包含指向预过滤仪表板的链接，以加快故障分类。


## 告警通知示例

以下示例显示了当异常超过定义阈值时监控器生成的示例告警电子邮件。在这种情况下，监控器正在跟踪高基数检测器，并为特定实体（`host = server_3`）触发了告警：

```md
Monitor **ad-monitor** entered **ALERT** state — please investigate.

Trigger    : ad-trigger
Severity   : 1
Time range : 2025-10-01T23:42:33.699Z → 2025-10-01T23:44:33.699Z UTC

Entity
  • host = server_3
```
