---
layout: default
title: 经典可观测性应用
nav_order: 40
has_children: true
has_toc: false
---

# 经典可观测性应用

在经典导航中，OpenSearch Dashboards 在 **Observability** 菜单中提供可观测性应用。这些应用不需要工作空间或在 `opensearch_dashboards.yml` 中进行额外设置。

下表描述了这些应用，并列出了每个应用在单个数据源和启用[多数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)时是否可用。

| 应用 | 描述 | 单数据源 | 多数据源 |
|:---|:---|:---|:---|
| [事件分析]({{site.url}}{{site.baseurl}}/observing-your-data/event-analytics/) | 使用管道处理语言（PPL）查询日志事件并从结果创建可视化。| 是 | 否 |
| [追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/) | 查看追踪和服务的仪表板，包括延迟、错误率和吞吐量。| 是 | 是 |
| [指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/) | 查询和可视化存储在 Prometheus 或 OpenSearch 中的 OpenTelemetry 指标索引中的指标。| 是 | 是 |
| [应用程序分析]({{site.url}}{{site.baseurl}}/observing-your-data/app-analytics/) | 将应用程序的日志、追踪和指标组合到其健康状况的单个视图中。| 是 | 否 |
| [运维面板]({{site.url}}{{site.baseurl}}/observing-your-data/operational-panels/) | 将 PPL 可视化组织到仪表板中。| 是 | 否 |
| [笔记本]({{site.url}}{{site.baseurl}}/dashboards/notebooks/) | 将 Markdown 文本、SQL 和 PPL 查询以及可视化组合到报告和运行手册中。| 是 | 是 |
