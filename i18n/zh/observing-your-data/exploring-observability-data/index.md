---
layout: default
title: 可观测性工作区应用程序
nav_order: 50
has_children: true
has_toc: false
description: "设置可观测性工作区，以在 Discover 中探索日志、追踪和指标，并使用应用程序性能监控、服务级别目标和代理监控。"
redirect_from:
  - /observing-your-data/exploring-observability-data/
---

# 可观测性工作区应用程序
**3.5 版本引入**
{: .label .label-purple }

在可观测性[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/index/)中，OpenSearch Dashboards 提供了用于在 Discover 中探索日志、追踪和指标的应用程序，监控应用程序性能，跟踪服务级别目标（SLO）以及监控生成式 AI 代理。每个应用程序都由 `opensearch_dashboards.yml` 中的设置启用，该设置列在应用程序的页面上。

## 前提条件

要启用所有可观测性工作区应用程序，请将以下设置添加到 `opensearch_dashboards.yml`，然后重启 OpenSearch Dashboards：

```yaml
workspace.enabled: true
explore.enabled: true                  # 日志
explore.discoverTraces.enabled: true   # 追踪、APM 和 SLO
explore.discoverMetrics.enabled: true  # 指标和 APM
explore.agentTraces.enabled: true      # 代理监控
datasetManagement.enabled: true        # 数据集和关联
observability.slo.enabled: true        # SLO
```
{% include copy.html %}

要仅启用部分应用程序，请参阅每个应用程序页面的前提条件部分，了解该应用程序所需的设置。

工作区有额外的要求，例如禁用多租户。有关更多信息，请参阅[启用工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace/#enabling-workspaces)。

## 创建可观测性工作区

要创建可观测性工作区，请按照以下步骤操作：

1. 在 OpenSearch Dashboards 主页上，在**我的工作区**中，选择**可观测性**卡片上的**创建工作区**。
1. 在**工作区详情**中，输入**名称**，以及可选的**描述**。
1. 在**用例和功能**中，确认已选择**可观测性**。
1. 如果您使用多个数据源，请选择要与工作区关联的数据源。
1. 选择**创建工作区**。

有关更多信息，请参阅[创建工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/create-workspace/)。

## 探索和监控您的数据

创建工作区后，按以下方式使用应用程序：

1. 连接您的数据：
   - 为您的日志和追踪索引创建[数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/)。日志和追踪页面、关联以及 APM 使用数据集查找您的数据。
   - 要使用指标、APM 或 SLO，请连接 [Prometheus 数据源]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)。
1. 探索您的数据：
   - 使用[日志]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-logs/)通过管道处理语言（PPL）搜索、过滤和可视化日志数据。
   - 使用[追踪]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-traces/)搜索和过滤跨度，并将单个追踪作为其跨度的时间线查看。
   - 使用[指标]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-metrics/)使用 PromQL 查询和可视化 Prometheus 指标。
   - 使用[关联]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/correlations/)将追踪数据集链接到日志数据集，以便您可以查看与追踪相关的日志条目。
1. 监控您的应用程序：
   - 使用[应用程序性能监控（APM）]({{site.url}}{{site.baseurl}}/observing-your-data/apm/)查看每个服务的速率、错误和持续时间（RED）指标以及服务依赖关系的拓扑图。
   - 使用 [SLO]({{site.url}}{{site.baseurl}}/observing-your-data/slo/) 为您的服务定义可用性和延迟目标，并跟踪它们的错误预算。
1. 监控您的 AI 代理：
   - 使用[代理监控]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/)查看生成式 AI 代理的 LLM 调用、工具调用和令牌使用情况。
1. 分享您的结果：
   - 将日志页面的可视化添加到[仪表板]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-logs/#adding-visualizations-to-dashboards)。
   - 使用 [Notebooks]({{site.url}}{{site.baseurl}}/dashboards/notebooks/) 将 Markdown 文本、SQL 和 PPL 查询以及可视化组合到报告和运行手册中。

## 相关文档

- 要了解日志、追踪和指标如何到达 OpenSearch，请参阅[摄取可观测性数据]({{site.url}}{{site.baseurl}}/observing-your-data/ingesting-observability-data/)。
- 要在显示追踪数据的应用程序之间进行选择，请参阅[选择追踪工具]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-data/#choosing-a-trace-tool)。