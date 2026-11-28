---
layout: default
title: OpenSearch Dashboards 插件
parent: 链路追踪分析
nav_order: 50
redirect_from:
  - /observability-plugin/trace/ta-dashboards/
  - /monitoring-plugins/trace/ta-dashboards/
---

# 链路追踪分析 OpenSearch Dashboards 插件

OpenSearch Dashboards 的链路追踪分析插件提供应用程序性能的一目了然视图，以及深入查看各个追踪的能力。有关安装说明，请参阅[独立 OpenSearch Dashboards 插件安装]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/plugins/)。

**仪表板**视图按 HTTP 方法和路径对追踪进行分组，以便你可以查看与特定操作相关的平均延迟、错误率和趋势。要获得更聚焦的视图，请尝试按追踪组名称过滤。

![仪表板视图]({{site.url}}{{site.baseurl}}/images/ta-dashboard.png)

要深入查看组成追踪组的追踪，请选择右侧列中的追踪数量。然后选择单个追踪以获取详细摘要。

![详细追踪视图]({{site.url}}{{site.baseurl}}/images/ta-trace.png)

**服务**视图列出应用程序中的所有服务，以及显示各种服务如何相互连接的交互式地图。与帮助按操作识别问题的仪表板不同，服务地图帮助按服务识别问题。尝试按错误率或延迟排序，以了解应用程序的潜在问题区域。

![服务视图]({{site.url}}{{site.baseurl}}/images/ta-services.png)
