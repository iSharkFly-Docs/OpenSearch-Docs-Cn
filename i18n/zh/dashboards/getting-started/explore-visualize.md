---
layout: default
title: 探索可视化应用程序
parent: 入门指南
nav_order: 35
---

# 探索可视化应用程序

**可视化**应用程序允许您使用点击式界面创建图表、地图、表格和其他数据的可视化表示。

## 前提条件

本页面的示例使用 [**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory) 数据集，该数据集已安装在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中。

如果您正在使用本地安装的 OpenSearch Dashboards 且尚未添加示例数据，请参阅[准备数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 试一试: 使用示例数据创建折线图

按照以下步骤使用**可视化**应用程序创建显示随时间变化的航班数量的折线图:

1. 在左侧导航菜单中，选择 **OpenSearch Dashboards** > **Visualize**。
2. 选择**创建可视化**。
3. 在**新建可视化**对话框中，选择**折线图**。
4. 在**选择源**对话框中，选择 **opensearch_dashboards_sample_data_flights**。
5. 将时间过滤器设置为**最近 7 天**。
6. 在**桶**下，选择**添加** > **X 轴**。
7. 将**聚合**设置为**日期直方图**，将**字段**设置为 **timestamp**。
8. 选择**更新**。图表显示每个时间间隔的航班数量，如下图所示。

   ![显示随时间变化的航班数量的折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualize-app-line-chart-example.png)

9. 从工具栏选择**保存** (磁盘图标)。

   由于 OpenSearch Playground 是只读的，因此无法在其中保存。
   {: .note}
10. 在**保存可视化**对话框中，输入 `Flight count over time` 作为标题。
11. 选择**保存**。


可视化已保存并显示在**可视化**列表中。

## 进一步阅读

- 有关完整的可视化参考，请参阅[在可视化应用程序中创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)。
- 有关实践教程，请参阅[创建基于聚合的可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/aggregation-based-viz/)。

## 后续步骤

- 使用[探索仪表板应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dashboards/)将可视化组装到仪表板中。
