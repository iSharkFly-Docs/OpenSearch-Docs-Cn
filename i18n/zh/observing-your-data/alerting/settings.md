---
layout: default
title: 管理
parent: 告警
nav_order: 5
redirect_from:
  - /monitoring-plugins/alerting/settings/
---

# 管理


## 告警索引

告警功能创建多个索引和一个别名。安全插件演示脚本将它们配置为[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)以提供额外的保护层。不要删除这些索引或在不使用告警 API 的情况下修改其内容。

索引 | 用途
:--- | :---
`.opendistro-alerting-alerts` | 存储正在进行的告警。
`.opendistro-alerting-alert-history-<date>` | 存储已完成告警的历史记录。
`.opendistro-alerting-config` | 存储监控器、触发器和目的地。对此索引进行[快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore)以备份你的告警配置。
`.opendistro-alerting-alert-history-write`（别名） | 为 `.opendistro-alerting-alert-history-<date>` 索引提供一致的 URI。

默认情况下，所有告警索引都是隐藏的。要获取摘要，请发出以下请求：

```
GET _cat/indices?expand_wildcards=open,hidden
```


## 告警设置

我们不建议更改这些设置；默认值应该适用于大多数用例。

所有设置都可以使用 OpenSearch `_cluster/settings` API 获取。都不需要重启，所有设置都可以标记为 `persistent` 或 `transient`。要了解有关静态和动态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

设置 | 默认值 | 描述
:--- | :--- | :---
`plugins.scheduled_jobs.enabled` | true | 告警插件是否启用。如果禁用，所有监控器会立即停止运行。
`plugins.alerting.index_timeout` | 60s | 使用 REST API 创建监控器和目的地的超时时间。
`plugins.alerting.request_timeout` | 10s | 插件的杂项请求的超时时间。
`plugins.alerting.action_throttle_max_value` | 24h | 你可以为操作节流设置的最大时间量。默认情况下，此值在 OpenSearch Dashboards 中显示为 1440 分钟。
`plugins.alerting.input_timeout` | 30s | 监控器发出搜索请求所需的时间。
`plugins.alerting.bulk_timeout` | 120s | 监控器将告警写入告警索引所需的时间。
`plugins.alerting.alert_backoff_count` | 3 | 写入告警操作失败前的重试次数。
`plugins.alerting.alert_backoff_millis` | 50ms | 重试之间等待的时间——每次失败重试后呈指数增长。
`plugins.alerting.alert_history_rollover_period` | 12h | 检查 `.opendistro-alerting-alert-history-write` 别名是否应滚动到新的历史索引以及告警插件是否应删除任何历史索引的频率。
`plugins.alerting.move_alerts_backoff_millis` | 250 | 重试之间等待的时间——每次失败重试后呈指数增长。
`plugins.alerting.move_alerts_backoff_count` | 3 | 在监控器或触发器被删除后，将告警移动到已删除状态的重试次数。
`plugins.alerting.monitor.max_monitors` | 1000 | 用户可以创建的最大监控器数量。
`plugins.alerting.alert_history_max_age` | 30d | 在创建新索引之前存储在 `.opendistro-alert-history-<date>` 索引中的最旧文档。如果此时间段内的告警数量不超过 `alert_history_max_docs`，告警会按周期创建一个历史索引（例如每 30 天一个索引）。
`plugins.alerting.alert_history_max_docs` | 1000 | 在创建新索引之前存储在 `.opendistro-alert-history-<date>` 索引中的最大告警数量。
`plugins.alerting.alert_history_enabled` | true | 是否创建 `.opendistro-alerting-alert-history-<date>` 索引。
`plugins.alerting.alert_history_retention_period` | 60d | 自动删除历史索引之前保留它们的时间量。
`plugins.alerting.destination.allow_list` | ["chime", "slack", "custom_webhook", "email", "test_action"] | 允许的目的地列表。如果你不想允许用户使用某种类型的目的地，可以将其从此列表中删除，但我们建议保留此设置不变。
`plugins.alerting.filter_by_backend_roles` | "false" | 按后端角色限制对监控器的访问。请参阅[告警安全]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/security/)。
`plugins.alerting.remote_monitoring_enabled` | "false" | 切换集群指标监控器是否支持针对远程集群执行。
`plugins.scheduled_jobs.sweeper.period` | 5m | 告警功能使用其"作业清扫器"组件定期检查新的或更新的作业。此设置是清扫器检查是否有任何作业（监控器）已更改并需要重新调度的频率。
`plugins.scheduled_jobs.sweeper.page_size` | 100 | 清扫器的页面大小。你不应该需要更改此值。
`plugins.scheduled_jobs.sweeper.backoff_millis` | 50ms | 清扫器在重试之间等待的时间——每次失败重试后呈指数增长。
`plugins.scheduled_jobs.sweeper.retry_count` | 3 | 清扫器在抛出错误之前应重试的总次数。
`plugins.scheduled_jobs.request_timeout` | 10s | 扫描分片以查找作业的请求的超时时间。
