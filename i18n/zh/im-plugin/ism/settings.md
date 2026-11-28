---
layout: default
title: 设置
parent: 索引状态管理
nav_order: 4
---

# ISM 设置

我们不建议更改这些设置；对于大多数用例，默认值应该能很好地工作。

索引状态管理 (ISM) 将其配置存储在 `.opendistro-ism-config` 索引中。不要在未使用 [ISM API 操作]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/) 的情况下修改此索引。

所有设置都可以使用 OpenSearch `_cluster/settings` 操作获得。都不需要重启，并且都可以标记为 `persistent` 或 `transient`。要了解更多关于静态和动态设置的信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

设置 | 默认值 | 描述
:--- | :--- | :---
`plugins.index_state_management.enabled` | True | 指定是否启用 ISM。
`plugins.index_state_management.job_interval` | 5 分钟 | 托管索引作业运行的间隔。
`plugins.index_state_management.jitter` | 0.6 | 添加到作业基本运行时间的随机延迟，以防止所有索引同时出现活动激增。0.6 的值意味着将作业间隔的 0-60% 的延迟添加到基本间隔。例如，如果你的基本间隔时间是 30 分钟，0.6 的值意味着 0 到 18 分钟之间的某个值会添加到你的作业间隔中。最大值为 1，这意味着额外的间隔时间为 100%。这个最大值不能超过 `plugins.jobscheduler.jitter_limit`，它的默认值也是 0.6。例如，如果 `plugins.index_state_management.jitter` 设置为 0.8，ISM 将使用 `plugins.jobscheduler.jitter_limit` 的 0.6。
`plugins.index_state_management.coordinator.sweep_period` | 10 分钟 | 例行后台扫描运行的频率。
`plugins.index_state_management.coordinator.backoff_millis` | 50 毫秒 | `ManagedIndexCoordinator` 中失败的重试之间的退避时间（例如当我们更新托管索引时）。
`plugins.index_state_management.coordinator.backoff_count` | 2 | `ManagedIndexCoordinator` 中失败的重试次数。
`plugins.index_state_management.history.enabled` | True | 指定是否启用审计历史记录。来自 ISM 的日志会自动索引到日志文档中。
`plugins.index_state_management.history.max_docs` | 2,500,000 | 滚动审计历史索引之前的最大文档数。
`plugins.index_state_management.history.max_age` | 24 小时 | 滚动审计历史索引之前的最大年龄。
`plugins.index_state_management.history.rollover_check_period` | 8 小时 | 审计历史索引的滚动检查之间的时间。
`plugins.index_state_management.history.rollover_retention_period` | 30 天 | 审计历史索引保留多长时间。
`plugins.index_state_management.allow_list` | 所有操作 | 你可以使用的操作列表。
