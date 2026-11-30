---
layout: default
title: 了解主要应用程序
parent: 入门指南
nav_order: 25
has_children: false
---

# 了解主要应用程序

OpenSearch Dashboards 提供了多个用于处理数据的应用程序。标准工作流程是探索数据、构建单个可视化，然后将这些可视化组装到仪表板中。

## 发现应用程序

**发现**应用程序允许您交互式地搜索、过滤和检查数据。使用它来了解有哪些可用字段、数据如何随时间分布以及存在哪些模式。

![显示按延误过滤的航班数据的发现应用程序]({{site.url}}{{site.baseurl}}/images/dashboards/opensearch-dashboards-discover.png)

## 可视化应用程序

**可视化**应用程序允许您使用点击式界面创建图表、地图、表格和其他数据的可视化表示。您选择可视化类型，配置指标和桶，并调整显示设置。

![在可视化应用程序中创建的折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualize-app-line-chart-example.png)

## 仪表板应用程序

**仪表板**应用程序允许您将多个可视化组合到单个页面中进行监控和分析。您可以添加现有可视化、创建新可视化、调整面板大小和位置，以及应用同时影响所有面板的过滤器。

![包含多个可视化面板的仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/add-dash-panel.png)

## 开发工具

**开发工具**控制台允许您直接使用 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 运行 OpenSearch API 查询。使用它来测试查询、管理索引和执行集群操作，而无需离开浏览器。

![显示查询和响应的开发工具控制台]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-response.png)


## 后续步骤

要尝试每个应用程序，请按顺序跟随以下页面或直接转到您想要了解的应用程序:

1. [探索发现应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-discover/)
1. [探索可视化应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)
1. [探索仪表板应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dashboards/)
1. [在开发工具控制台中运行查询]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dev-tools/)
