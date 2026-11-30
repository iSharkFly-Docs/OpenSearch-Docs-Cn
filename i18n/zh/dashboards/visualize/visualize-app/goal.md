---
layout: default
title: 目标可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 80
redirect_from:
  - /dashboards/visualize/goal/
---

# 目标可视化

目标可视化在类似速度表的仪表中显示一个值。它将值显示为预定义目标的比例。可视化还显示指标，可以是绝对值或目标的百分比。可视化可以显示单个值或多个分桶值。如果分桶，所有桶的目标相同。

## 何时使用目标可视化

使用目标可视化来监控关键指标相对于目标值的情况。

## 创建目标可视化

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建目标可视化，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**目标**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。

   可视化显示一个仪表，将文档计数显示为默认目标 `10,000` 的百分比。对于 `opensearch_dashboards_sample_data_flights` 数据，如果日期范围包含所有文档，则为 `130.59%`。
   {: .note}

2. 在**指标**下，展开**指标 count**。
3. 将**聚合**设置为**求和**，将**字段**设置为 **DistanceKilometers**。
4. 要查看数据集距离记录总计一亿公里有多近，将 100,000,000 设置为目标：

   1. 选择**选项**选项卡。
   2. 在**范围**框中，输入 `1e8` 作为范围顶部。

      数字输入不能使用分组分隔符。对大数字使用指数表示法。
      {: .note}

   3. 取消选择**百分比模式**。
   4. 选择**更新**。

   可视化显示 `92,616,288.34`，所有航班距离的总和（公里）。此值显示为仪表最大值的约 93%，该最大值校准为目标，如下图所示。

   ![显示总飞行距离朝向 1 亿公里目标的目标]({{site.url}}{{site.baseurl}}/images/dashboards/example-goal-total-km.png)

5. （可选）通过添加刻度来组合仪表和目标显示，如[仪表可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/gauge/)中所述。

## 配置目标可视化

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

### 选项选项卡

| 设置 | 描述 |
| :--- | :--- |
| **范围** | 定义目标范围。最大值代表目标。 |
| **百分比模式** | 启用后，将值显示为目标的百分比。 |
| **显示刻度** | 启用后，在进度条上显示刻度标记。 |
| **颜色选项** | 控制分配给每个范围段的颜色。 |

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
