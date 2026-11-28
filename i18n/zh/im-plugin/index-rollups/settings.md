---
layout: default
title: 设置
parent: 索引滚动
nav_order: 30
---

# 索引滚动设置

我们不建议更改这些设置；对于大多数用例，默认值应该能很好地工作。

所有设置都可以使用 OpenSearch `_cluster/settings` 操作获得。都不需要重启，并且都可以标记为 `persistent` 或 `transient`。要了解更多关于静态和动态设置的信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

设置 | 默认值 | 描述
:--- | :--- | :---
`plugins.rollup.search.backoff_millis` | 1000 毫秒 | 失败滚动作业重试之间的退避时间。
`plugins.rollup.search.backoff_count` | 5 | 插件应该为失败的滚动作业尝试多少次重试。
`plugins.rollup.search.search_all_jobs` | false | OpenSearch 是否应该返回所有匹配所有指定搜索条件的作业。如果禁用，OpenSearch 只返回匹配搜索条件的一个作业，而不是所有作业。
`plugins.rollup.dashboards.enabled` | true | 是否在 OpenSearch Dashboards 中启用滚动。
`plugins.rollup.enabled` | true | 是否启用滚动插件。
`plugins.ingest.backoff_millis` | 1000 毫秒 | 滚动作业数据摄取之间的退避时间。
`plugins.ingest.backoff_count` | 5 | 插件应该为失败的摄取尝试多少次重试。
