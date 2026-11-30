---
layout: default
title: VisBuilder
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 190
redirect_from:
  - /dashboards/visualize/visbuilder/
  - /dashboards/drag-drop-wizard/
---

# VisBuilder

VisBuilder 在 OpenSearch Dashboards 中提供拖放式可视化创建。使用 VisBuilder，您可以：

* 无需预先选择可视化输出即可立即查看数据。
* 灵活快速地更改可视化类型和索引模式。
* 能够轻松在多个屏幕之间导航。

## 何时使用 VisBuilder

使用 VisBuilder 通过直观的拖放界面快速探索数据关系，减少测试假设和探索数据模式所需的时间，无需查询语言知识。

## 使用 VisBuilder 创建可视化

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要使用 VisBuilder 创建可视化，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择 **VisBuilder**，如下图所示。

   ![VisBuilder 新建可视化起始页]({{site.url}}{{site.baseurl}}/images/dashboards/vis-builder-2.png)
2. 从**数据源**下拉列表中，选择 **opensearch_dashboards_sample_data_flights**。
3. 在**配置**面板中，通过从左侧字段列表拖动字段或选择每个部分中的 **+** 图标向图表添加字段：
   - **Y 轴**：选择 **+** 图标，将**聚合**设置为**平均值**，将**字段**设置为 **AvgTicketPrice**。
   - **X 轴**：选择 **+** 图标，将**聚合**设置为**词条**，将**字段**设置为 **Carrier**，将**顺序**设置为**降序**。
   - **拆分系列**：选择 **+** 图标，将**聚合**设置为**词条**，将**字段**设置为 **FlightDelay**。

图表会在您添加字段时自动更新。**拆分系列**字段将每个条形分成颜色编码的子组。在此示例中，`FlightDelay` 有两个值（`true` 和 `false`），因此每个承运人显示两个条形——一个用于延误航班，一个用于未延误航班——使用不同的颜色，如下图所示。

![VisBuilder 条形图显示按承运人拆分航班延误的平均票价]({{site.url}}{{site.baseurl}}/images/dashboards/visbuilder-example.png)

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
