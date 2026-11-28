---
layout: default
title: 事件分析
nav_order: 20
redirect_from:
  - /observing-your-data/event-analytics/
---

# 事件分析

OpenSearch 可观测性中的事件分析允许你使用[管道处理语言]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) (PPL) 查询创建数据可视化。

## 事件分析入门

要开始，请在 OpenSearch Dashboards 中选择 **可观测性**，然后选择 **日志**。如果你想在不添加自己的数据的情况下开始探索，请选择 **添加示例**。Dashboards 会添加你可以交互的示例可视化。你也可以在 [OpenSearch Playground](https://playground.opensearch.org/app/observability-logs#/) 中尝试预配置的分析。

## 构建查询

要生成自定义可视化，你必须首先指定 PPL 查询。然后 OpenSearch Dashboards 会根据你的查询结果自动创建可视化。

例如，以下 PPL 查询返回数据中当前主机地址的数量。

```
source = opensearch_dashboards_sample_data_logs | fields host | stats count()
```

默认情况下，Dashboards 显示数据过去 15 分钟的结果。要查看不同时间范围的数据，请使用日期和时间选择器选择所需的设置。

有关构建 PPL 查询的更多信息，请参阅[管道处理语言]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/)。

### OpenSearch Dashboards 查询助手

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [OpenSearch 论坛帖子](https://forum.opensearch.org/t/feedback-opensearch-assistant/16741)。
{: .warning}

请注意，机器学习模型是概率性的，有些模型可能比其他模型表现更好，因此 OpenSearch 助手可能偶尔会产生不准确的信息。我们建议根据你的用例适当评估输出的准确性，包括审查输出或将其与其他验证因素结合使用。
{: .important}

为了简化查询构建，**OpenSearch 助手** 工具包提供了一个将自然语言查询转换为 PPL 的助手。下图显示了一个截图。

![OpenSearch 查询助手示例屏幕视图]({{site.url}}{{site.baseurl}}/images/log-explorer-query-assist.png)

#### 启用查询助手

要在 OpenSearch Dashboards 中启用 **查询助手**，请找到 `opensearch_dashboards.yml` 文件的副本并设置以下选项：

```
observability.query_assist.enabled: true
observability.query_assist.ppl_agent_name: "PPL agent"
```

要启用响应摘要功能，请找到 `opensearch_dashboards.yml` 文件的副本并设置以下选项：

```
observability.summarize.enabled: true
observability.summarize.response_summary_agent_name: "Response summary agent"
observability.summarize.error_summary_agent_name: "Error summary agent"
```

#### 设置查询助手

要设置 **查询助手**，请按照 GitHub 上的[入门指南](https://github.com/opensearch-project/dashboards-assistant/blob/main/GETTING_STARTED_GUIDE.md)中的步骤操作。本指南提供了 **OpenSearch 助手** 和 **查询助手** 的分步设置说明。要仅设置 **查询助手**，请使用指南中包含的 `query-assist-agent` 模板。

## 保存可视化

Dashboards 生成可视化后，如果你想重新访问它或将其包含在[操作面板]({{site.url}}{{site.baseurl}}/observing-your-data/operational-panels)中，请保存它。要保存可视化，请展开右上角的 **保存** 下拉菜单，输入可视化的名称，然后选择 **保存** 按钮。你可以在事件分析页面重新打开保存的可视化。

## 创建事件分析可视化并将其添加到仪表板

此功能在 OpenSearch Dashboards 2.7 及更高版本中可用。它适用于使用 PPL 从 OpenSearch 或联邦数据源（如 Prometheus）查询数据的新可视化。
{: .note}

要创建 PPL 可视化，请按照以下步骤操作：

1. 在主菜单上，选择 **可视化** > **PPL**。
2. 从 **可观测性** > **日志** > **Explorer** 窗口，在 **PPL 查询** 字段中输入索引源，例如 `source = opensearch_dashboards_sample_data_flights | stats count() by DestCountry`。你必须使用 PPL 语法输入查询。
3. 设置时间过滤器，例如 **本周**，然后选择 **刷新**。
4. 从右侧边栏下拉菜单中选择可视化类型，例如 **饼图**。
5. 选择 **保存** 并输入可视化的名称。

你现在已经创建了一个可以添加到新仪表板或现有仪表板的新可视化。要将 PPL 查询添加到仪表板，请按照以下步骤操作：

1. 从主菜单选择 **仪表板**。
2. 在 **仪表板** 窗口中，选择 **创建** > **仪表板**。
3. 在 **编辑新仪表板** 窗口中，选择 **添加现有项**。
4. 在 **添加面板** 窗口中，从 **类型** 下拉菜单中选择 **PPL**，然后选择可视化。它现在显示在你的仪表板上。
5. 选择 **保存** 并输入仪表板的名称。
6. 要向仪表板添加更多可视化，请选择 **选择现有可视化** 并按照步骤 1-5 操作。或者，选择 **新建**，然后在 **新建可视化** 窗口中选择 **PPL**。你将返回事件分析页面并按照前面说明中的步骤 1-5 操作。

以下演示概述了创建事件分析可视化并将其添加到仪表板的过程。

![创建事件分析可视化并将其添加到仪表板的演示]({{site.url}}{{site.baseurl}}/images/dashboards/event-analytics-dashboard.gif)

### 事件分析可视化的限制

事件分析可视化目前不支持 [Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/) 或[查询领域特定语言 (DSL)]({{site.url}}{{site.baseurl}}/query-dsl/index/)，也不使用索引模式。请注意以下限制：

- 事件分析可视化仅使用通过下拉界面创建的过滤器。如果仪表板中有 DQL 查询或 DSL 过滤器，可视化不会使用它们。
- **仪表板** 过滤器下拉界面仅显示默认索引模式或同一仪表板中其他可视化使用的索引模式中的字段。

## 查看日志

以下是你可以用来查看日志的方法。

### 关联日志和链路追踪

如果你定期跨应用程序跟踪事件，可以关联日志和链路追踪。要查看关联，你必须根据 OpenTelemetry 标准索引链路追踪，类似于[链路追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/)。将 `TraceId` 字段添加到日志后，你可以在事件浏览器日志详细信息中查看关联的链路追踪信息。此方法关联对应于相同执行上下文的日志和链路追踪。以下演示展示了此功能的实际效果。

![链路追踪日志关联]({{site.url}}{{site.baseurl}}/images/trace_log_correlation.gif)

### 查看周围事件

如果你需要有关日志事件的更多信息，可以选择 **查看周围事件** 以更全面地了解感兴趣时间点的上下文。以下演示展示了此功能的实际效果。

![周围事件]({{site.url}}{{site.baseurl}}/images/surrounding_events.gif)

### 实时流式日志

如果你更喜欢实时监控，可以设置事件分析内容自动刷新的间隔。使用 Live Tail，你可以使用指定的 PPL 查询将日志直接流式传输到 OpenSearch 可观测性事件分析，同时利用过滤器等强大功能。这可以增强你的调试过程，并实现无缝的实时日志监控，无需手动刷新内容。

使用 Live Tail，你可以选择间隔并在它们之间无缝切换，以控制实时日志流的频率。此功能类似于 `tail -f` CLI 命令，因为它仅检索最新的实时日志，可能会消除大部分实时日志。Live Tail 显示实时流期间 OpenSearch 接收的实时日志总数，提供对传入流量模式的洞察。以下演示展示了此功能的实际效果。

![Live Tail]({{site.url}}{{site.baseurl}}/images/live_tail.gif)

## 相关文章

- [演示 OpenSearch 助手工具包](https://www.youtube.com/watch?v=VTiJtGI2Sr4&t=152s)
- [OpenSearch Dashboards 中 OpenSearch 助手入门指南](https://github.com/opensearch-project/dashboards-assistant/blob/main/GETTING_STARTED_GUIDE.md)
- 通过 REST API 配置 OpenSearch 助手
