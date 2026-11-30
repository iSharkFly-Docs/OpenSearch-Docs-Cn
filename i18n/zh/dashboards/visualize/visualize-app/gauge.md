---
layout: default
title: 仪表可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 70
redirect_from:
  - /dashboards/visualize/gauge/
---

# 仪表可视化

仪表可视化在类似速度表的模拟仪器中显示数据字段。仪表值可以立即与标记的范围或阈值进行比较。可视化可以显示单个值或多个分桶值。

## 何时使用仪表可视化

使用仪表可视化在仪表板中监控关键指标相对于可接受范围的情况。

## 创建仪表可视化

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建仪表可视化，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**仪表**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。

   可视化显示一个仪表，显示索引模式中文档的计数。对于 `opensearch_dashboards_sample_data_flights` 数据，如果日期范围包含所有文档，则为 `13059`。
   {: .note}

2. 在**指标**下，展开**指标 count**。
3. 将**聚合**设置为**中位数**，将**字段**设置为 **FlightTimeMin**。
4. 选择**更新**。

   仪表显示 `502.775`，作为仪表的完整范围呈现。

   如果您的可视化显示不同的值，请确保您的[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)窗口足够大以包含所有示例航班数据。
   {: .note}

5. 现在您已经对数据的量级有了一些了解，请更改显示范围，使显示的值落在其中。

   1. 选择**选项**选项卡。
   2. 在**范围**面板中，按如下方式编辑三个默认范围：

      | 从 | 到 |
      | :--- | :--- |
      | 0 | 250 |
      | 250 | 500 |
      | 500 | 750 |

   3. 选择**更新**。

6. 要在一个可视化中比较两种不同的条件，请对数据进行分桶。

   1. 在**分桶**下，选择**添加** > **拆分组**。
   2. 将**聚合**设置为**词条**，将**字段**设置为 **FlightDelay**。
   3. 选择**更新**。

   可视化显示两个仪表，分别显示延误和未延误航班的中位数飞行时间，如下图所示。

   ![按延误状态拆分显示中位数飞行时间的仪表]({{site.url}}{{site.baseurl}}/images/dashboards/example-gauge-flight-time.png)

## 配置仪表可视化

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

### 选项选项卡

| 设置 | 描述 |
| :--- | :--- |
| **范围** | 定义仪表弧的颜色编码段。每个范围有一个起始值和结束值。 |
| **百分比模式** | 启用后，将值显示为最大范围值的百分比。 |
| **显示刻度** | 启用后，在仪表上显示刻度标记。 |
| **颜色选项** | 控制分配给每个范围段的颜色。 |

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
