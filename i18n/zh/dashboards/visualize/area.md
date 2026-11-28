---
layout: default
title: 使用面积图
parent: 构建数据可视化
nav_order: 5
---

# 使用面积图

面积图是折线图，折线和轴之间的区域用颜色填充，是用于显示时间序列数据的主要可视化类型。你可以在 Dashboards 中使用面积可视化类型或使用时间序列可视化构建器 (TSVB)、Vega 或 VisBuilder 可视化工具创建面积图。在本教程中，你将使用面积可视化类型。

![面积图教程步骤演示]({{site.url}}{{site.baseurl}}/images/dashboards/area-tutorial.gif)

# 试一试：创建一个简单的基于聚合的面积图

在本教程中，你将在 OpenSearch Dashboards 中使用示例数据和聚合创建一个简单的面积图，方法是通过浏览器连接到 [http://localhost:5601](http://localhost:5601)。

Dashboards 中有几个聚合选项，你的选择会影响你的分析。聚合的用例从实时分析数据到使用 Dashboards 创建可视化仪表板不等。如果你需要 OpenSearch 中聚合的概述，请在开始本教程之前参阅[聚合]({{site.url}}{{site.baseurl}}/opensearch/aggregations/)。

在继续本教程之前，请确保你已[安装最新版本的 Dashboards](https://opensearch.org/docs/latest/install-and-configure/install-dashboards/index/) 并添加了示例数据。_本教程使用 Dashboards 2.4.1 版本_。
{: .note}

## 设置面积图

1. 通过浏览器连接到 [http://localhost:5601](http://localhost:5601) 访问 Dashboards。
1. 从菜单中选择 **Visualize**，然后选择 **创建可视化**。
1. 从窗口中选择 **面积**。
1. 在 **新建面积/选择源** 窗口中选择 **opensearch_dashboards_sample_data_flights**。
1. 选择日历图标并将时间过滤器设置为 **最近 7 天**。
1. 选择 **更新**。

## 向面积图添加聚合

继续使用前面步骤中创建的面积图，你将创建一个可视化，显示过去七天内每三小时延误航班的前五个日志：

1. 添加 **指标** 聚合。
   1. 在 **指标** 下，选择 **聚合** 下拉列表并选择 **平均值**，然后选择 **字段** 下拉列表并选择 **FlightDelayMin**。
   1. 在 **指标** 下，选择 **添加** 以添加另一个 Y 轴聚合。
   1. 选择 **聚合** 下拉列表并选择 **最大值**，然后选择 **字段** 下拉列表并选择 **FlightDelayMin**。
1. 添加 **桶** 聚合。
   1. 选择 **添加** 以打开 **添加桶** 窗口，然后选择 **X 轴**。
   2. 从 **聚合** 下拉列表中，选择 **日期直方图**。
   3. 从 **字段** 下拉列表中，选择 **timestamp**。
   4. 选择 **更新**。
2. 添加子聚合。
   1. 选择 **添加** 以打开 **添加子桶** 窗口，然后选择 **拆分系列**。
   2. 从 **子聚合** 下拉列表中，选择 **词条**。
   3. 从 **字段** 下拉列表中，选择 **FlightDelay**。
   4. 选择 **更新** 以在图形中反映这些参数。

你现在已经创建了以下基于聚合的面积图。

![生成的基于聚合的面积图]({{site.url}}{{site.baseurl}}/images/area-aggregation-tutorial.png)

# 相关链接

- [可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)
- [OpenSearch Dashboards 中的可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)
- [安装和配置 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/)
- [聚合]({{site.url}}{{site.baseurl}}/opensearch/aggregations/)
