---
layout: default
title: 可观测性
nav_order: 1
has_children: true
nav_exclude: true
permalink: /observing-your-data/
redirect_from:
  - /observability-plugin/index/
  - /observing-your-data/index/
---

# 可观测性

可观测性是一系列插件和应用程序的集合，让你能够使用管道处理语言 (PPL) 来探索、发现和查询存储在 OpenSearch 中的数据，从而可视化数据驱动的事件。

你探索数据的体验可能有所不同，但如果你是创建可视化方面的新手，我们建议尝试以下工作流程：

1. 使用[管道处理语言]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index)在特定时间范围内探索数据。
2. 使用[事件分析]({{site.url}}{{site.baseurl}}/observing-your-data/event-analytics)将数据驱动的事件转换为可视化。
  ![事件分析示例视图]({{site.url}}{{site.baseurl}}/images/event-analytics.png)
3. 创建[操作面板]({{site.url}}{{site.baseurl}}/observing-your-data/operational-panels)并添加可视化，以你喜欢的方式比较数据。
  ![操作面板示例视图]({{site.url}}{{site.baseurl}}/images/operational-panel.png)
4. 使用[日志分析]({{site.url}}{{site.baseurl}}/observing-your-data/log-ingestion/)转换非结构化日志数据。
5. 使用[链路追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index)创建链路追踪并深入挖掘数据。
  ![链路追踪分析示例视图]({{site.url}}{{site.baseurl}}/images/observability-trace.png)
6. 利用[笔记本]({{site.url}}{{site.baseurl}}/observing-your-data/notebooks)组合不同的可视化和代码块，你可以与团队成员共享。
  ![笔记本示例视图]({{site.url}}{{site.baseurl}}/images/notebooks.png)
