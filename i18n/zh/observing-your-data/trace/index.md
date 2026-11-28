---
layout: default
title: 链路追踪分析
nav_order: 40
has_children: true
has_toc: false
redirect_from:
  - /observability-plugin/trace/index/
  - /monitoring-plugins/trace/index/
---

# 链路追踪分析

链路追踪分析提供了一种在 OpenSearch 中摄取和可视化 [OpenTelemetry](https://opentelemetry.io/) 数据的方式。这些数据可以帮助你在分布式应用程序中查找和修复性能问题。

单个操作（例如用户选择按钮）可能会触发一系列事件。前端可能会调用后端服务，后端服务又调用另一个服务，然后查询数据库、处理数据并将其发送到原始服务，原始服务再向前端发送确认。

链路追踪分析可以帮助你可视化这种事件流并识别性能问题，如下图所示。

![详细链路视图]({{site.url}}{{site.baseurl}}/images/ta-trace.png)

## 使用 Jaeger 数据进行链路追踪分析

链路追踪分析在 OpenSearch 可观测性插件中支持 Jaeger 追踪数据。如果你使用 OpenSearch 作为 Jaeger 追踪数据的后端，你可以使用内置的链路追踪分析功能。

要设置你的环境以使用链路追踪分析，请参阅[分析 Jaeger 追踪数据]({{site.url}}{{site.baseurl}}/observability-plugin/trace/trace-analytics-jaeger/)。
