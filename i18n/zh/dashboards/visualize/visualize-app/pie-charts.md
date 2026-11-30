---
layout: default
title: 饼图
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 130
redirect_from:
  - /dashboards/visualize/pie-charts/
---

# 饼图

饼图显示每个条件占数据字段整个计数的百分比。可视化可以显示单个值或多个分桶值。

## 何时使用饼图

使用饼图比较组成指标的每个条件的相对份额。您可以选择饼图扇区来过滤同一仪表板上的其他可视化。

## 创建饼图

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建饼图，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**饼图**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。

   可视化显示一个环形饼图，仅显示一个值。工具提示显示该值，即索引模式中文档的计数。对于 `opensearch_dashboards_sample_data_flights` 数据，如果日期范围包含所有文档，则为 `13059`。
   {: .note}

   如果您的可视化显示不同的值，请确保您的[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)窗口足够大以包含所有示例航班数据。
   {: .note}

2. 在**指标**下，展开**切片大小 count**。
3. 将**聚合**设置为**唯一计数**，将**字段**设置为 **FlightNum**。

   对于饼图，指标的分桶值必须合计为 100%。仅显示具有此属性的聚合。

4. 选择**更新**。

   饼图显示 `12,932`，以单值环形饼图呈现。

5. 要可视化字段在不同条件下的组成，请对数据进行分桶：

   1. 在**分桶**下，选择**添加** > **拆分切片**。
   2. 将**聚合**设置为**词条**，将**字段**设置为 **OriginCountry**，将**大小**设置为 `5`。
   3. 选择**将其他值分组到单独的桶中**，以便准确表示唯一航班的总数。
   4. 选择**更新**。

   可视化显示意大利和美国是航班出发地最多的国家。前五个国家占唯一航班号的近一半。

6. （可选）将可视化显示为传统饼图而非环形饼图：

   1. 选择**选项**选项卡。
   2. 在饼图设置面板中，取消选择**甜甜圈**。
   3. 选择**更新**。

   可视化显示前五个国家的楔形饼图，其他国家分组在一起，如下图所示。

   ![按出发国家显示唯一航班的饼图]({{site.url}}{{site.baseurl}}/images/dashboards/example-pie-unique-flights.png)

## 配置饼图

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

### 选项选项卡

| 设置 | 描述 |
| :--- | :--- |
| **甜甜圈** | 启用后，将图表渲染为环形（甜甜圈）而非实心圆。 |
| **显示标签** | 在每个切片上显示类别标签。 |
| **仅显示顶层** | 存在嵌套分桶时，仅显示最外层环。 |

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
