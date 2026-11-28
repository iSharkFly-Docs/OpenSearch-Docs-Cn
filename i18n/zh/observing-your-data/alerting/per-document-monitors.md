---
layout: default
title: 按文档监控器
nav_order: 20
parent: 监控器
grand_parent: 告警
has_children: false
---

# 按文档监控器
引入于 2.0 版本
{: .label .label-purple }

按文档监控器是一种告警监控器，可用于识别和告警 OpenSearch 索引中的特定文档。例如，你可以使用监控器：

- 检测损坏的数据或未经授权的更改。
- 执行数据质量策略，例如确保所有文档包含某个字段或字段中的值在某个范围内。
- 随时间跟踪特定文档的更改，这对于审计和合规目的很有帮助

## 定义查询

按文档监控器允许你定义最多 10 个查询，将选定的字段与所需的值进行比较。你可以使用以下运算符定义支持的字段数据类型：

- `is`（是）
- `is not`（不是）
- `is greater than`（大于）
- `is greater than equal`（大于等于）
- `is less than`（小于）
- `is less than equal`（小于等于）

你可以使用最多 10 个标签查询每个[触发器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/)，将标签作为单个触发条件添加，而不是指定单个查询。[告警插件]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/)将所有查询的触发条件作为逻辑 `OR` 操作处理，因此如果任何查询条件满足，它就会触发告警。然后告警插件告诉[通知插件]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)将告警通知发送到渠道。

你只能在按文档监控器中使用_标签_——即可以应用于多个查询以使用逻辑 `OR` 操作组合它们的标签。
{: .important}

## 文档发现

告警插件创建一个_发现_列表，其中包含关于哪个文档匹配每个查询的元数据。_发现_是按文档监控器查询识别的满足告警条件的文档记录。发现的关键组成部分包括文档 ID、时间戳、告警条件详细信息。发现存储在发现索引 `.opensearch-alerting-finding*` 中。

安全分析可以使用发现数据来跟踪和分析查询数据，与告警流程分开。请参阅[使用发现]({{site.url}}{{site.baseurl}}/security-analytics/usage/findings/)了解更多信息。
{: .note}

告警 API 还提供_文档级监控器_，以编程方式完成与 OpenSearch Dashboards 中_按文档监控器_相同的功能。请参阅[文档级监控器]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/api/#document-level-monitors)了解更多信息。

为防止在高摄取集群中产生大量发现，除非规则定义明确，否则不建议为每个发现配置告警通知。
{: .important}

以下是为每个文档发现条目提供的元数据：

* **文档**：文档 ID 和索引名称。例如：`Re5akdirhj3fl | test-logs-index`。
* **查询**：匹配文档的查询名称。
* **发现时间**：指示在运行时发现文档的时间戳。
