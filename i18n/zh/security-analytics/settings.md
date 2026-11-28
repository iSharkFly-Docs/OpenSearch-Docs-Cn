---
layout: default
title: 安全分析设置
nav_order: 100
has_children: false
---

# 安全分析设置

安全分析插件支持以下设置。此列表中的所有设置都是动态的：

`plugins.security_analytics.index_timeout`（时间值）：使用 REST API 创建检测器、发现结果、规则和自定义日志类型的超时时间。默认为 60 秒。

`plugins.security_analytics.alert_history_enabled`（布尔值）：指定是否创建 `.opensearch-sap-<detector_type>-alerts-history-<date>` 索引。默认为 `true`。

`plugins.security_analytics.alert_finding_enabled`（布尔值）：指定是否创建 `.opensearch-sap-<detector_type>-findings-<date>` 索引。默认为 `true`。

`plugins.security_analytics.alert_history_rollover_period`（时间值）：指定滚动和删除告警历史索引的频率。默认为 12 小时。

`plugins.security_analytics.alert_finding_rollover_period`（时间值）：指定滚动和删除发现结果历史索引的频率。默认为 12 小时。

`plugins.security_analytics.correlation_history_rollover_period`（时间值）：指定滚动和删除关联历史索引的频率。默认为 12 小时。

`plugins.security_analytics.alert_history_max_age`（时间值）：在创建新索引之前，存储在告警历史索引中的最旧文档。如果此时间段内的告警数量不超过 `alert_history_max_docs`，则每个周期创建一个新的告警历史索引（例如，每 30 天一个索引）。默认为 30 天。

`plugins.security_analytics.finding_history_max_age`（时间值）：在创建新索引之前，存储在发现结果历史索引中的最旧文档。如果此时间段内的发现结果数量不超过 `finding_history_max_docs`，则每个周期创建一个新的发现结果历史索引（例如，每 30 天一个索引）。默认为 30 天。

`plugins.security_analytics.correlation_history_max_age`（时间值）：在创建新索引之前，存储在关联历史索引中的最旧文档。如果此时间段内的关联数量不超过 `correlation_history_max_docs`，则每个周期创建一个新的关联历史索引（例如，每 30 天一个索引）。默认为 30 天。

`plugins.security_analytics.alert_history_max_docs`（整数）：在创建新索引之前，告警历史索引中存储的最大告警数。默认为 1,000。

`plugins.security_analytics.alert_finding_max_docs`（整数）：在创建新索引之前，发现结果历史索引中存储的最大发现结果数。默认为 1,000。

`plugins.security_analytics.correlation_history_max_docs`（整数）：在创建新索引之前，关联历史索引中存储的最大关联数。默认为 1,000。

`plugins.security_analytics.alert_history_retention_period`（时间值）：自动删除告警历史索引之前保留的时间。默认为 60 天。

`plugins.security_analytics.finding_history_retention_period`（时间值）：自动删除发现结果历史索引之前保留的时间。默认为 60 天。

`plugins.security_analytics.correlation_history_retention_period`（时间值）：自动删除关联历史索引之前保留的时间。默认为 60 天。

`plugins.security_analytics.request_timeout`（时间值）：安全分析插件向 OpenSearch 其他部分发送的所有请求的超时时间。默认为 10 秒。

`plugins.security_analytics.action_throttle_max_value`（时间值）：你可以为操作限流设置的最大时间量。默认为 24 小时。（此值在 OpenSearch Dashboards 中显示为 1440 分钟。）

`plugins.security_analytics.filter_by_backend_roles`（布尔值）：当设置为 `true` 时，在启用时通过后端角色限制对检测器、告警、发现结果和自定义日志类型的访问。默认为 `false`。

`plugins.security_analytics.enable_workflow_usage`（布尔值）：支持告警插件与安全分析的工作流集成。确定在安全分析中创建新威胁检测器后是否为告警插件生成复合监视器工作流。当设置为 `true` 时，启用基于关联威胁检测器配置的复合监视器工作流。当设置为 `false` 时，禁用基于关联威胁检测器配置的复合监视器工作流。默认为 `true`。有关告警插件与安全分析的工作流集成的更多信息，请参阅[集成的告警插件工作流]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/detectors-config/#integrated-alerting-plugin-workflows)。

`plugins.security_analytics.correlation_time_window`（时间值）：安全分析在时间窗口内生成关联。此设置指定文档必须在其中索引到索引中才能包含在同一关联中的时间窗口。默认为 5 分钟。

`plugins.security_analytics.mappings.default_schema`（字符串）：用于为安全分析检测器配置字段映射的默认映射模式。默认为 `ecs`。

`plugins.security_analytics.threatintel.tifjob.update_interval`（时间值）：威胁情报功能使用作业运行器定期获取新的订阅源。此设置是运行器获取和更新这些新订阅源的速率。默认为 1440 分钟。

`plugins.security_analytics.threatintel.tifjob.batch_size`（整数）：威胁情报订阅源数据创建过程中批量请求中摄取的最大文档数。默认为 10,000。

`plugins.security_analytics.threat_intel_timeout`（时间值）：创建和删除威胁情报订阅源数据的超时值。默认为 30 秒。

要了解更多关于静态和动态设置的信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。
