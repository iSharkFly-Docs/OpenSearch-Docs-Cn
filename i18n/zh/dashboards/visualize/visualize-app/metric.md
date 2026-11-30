---
layout: default
title: 指标可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 120
redirect_from:
  - /dashboards/visualize/metric/
---

# 指标可视化

指标可视化显示单个数据字段。可视化可以显示单个值或多个分桶值。将指标可视化用于仪表板上的关键指标，尤其是频繁更新的值。

## 何时使用指标可视化

使用指标可视化来一目了然地传达关键业务或运营值，尤其是需要持续监控的实时或频繁更新的值，如系统健康状况、业务绩效或运营状态。

## 创建指标可视化

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建指标可视化，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**指标**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。

   可视化显示索引模式中文档的计数。对于 `opensearch_dashboards_sample_data_flights` 数据，如果日期范围包含所有文档，则为 `13059`。
   {: .note}

2. 在**指标**下，展开**指标 Count**。
3. 将**聚合**设置为**平均值**，将**字段**设置为 **DistanceKilometers**。
4. 选择**更新**。

   可视化显示 `7092.142`，航班数据库中每个文档的平均距离（公里）。

   如果您的可视化显示不同的值，请确保您的[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)窗口足够大以包含所有示例航班数据。
   {: .note}

   ![显示平均飞行距离的指标可视化]({{site.url}}{{site.baseurl}}/images/dashboards/metric-example.png)

## 配置指标可视化

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
