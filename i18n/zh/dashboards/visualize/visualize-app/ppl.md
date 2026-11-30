---
layout: default
title: PPL 可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 140
redirect_from:
  - /dashboards/visualize/ppl/
---

# PPL 可视化

管道处理语言（PPL）可视化使用 PPL 查询进行数据处理和可视化。从**新建可视化**对话框中选择 **PPL** 会打开可观测性日志资源管理器，您可以在其中编写 PPL 查询并将结果映射到图表。

## 何时使用 PPL 可视化

当您想直接使用 PPL 管道语法编写查询而不是通过点击式界面配置聚合时，使用 PPL 可视化。有关更多信息，请参阅[可观测性]({{site.url}}{{site.baseurl}}/observing-your-data/)和[探索数据]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/index/)。

## 创建 PPL 可视化

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建 PPL 可视化，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择 **PPL**。可观测性日志资源管理器打开。
2. 在 PPL 查询栏中，输入查询。例如：

   ```sql
   source = opensearch_dashboards_sample_data_flights | stats count() by Carrier
   ```
   {% include copy.html %}

3. 将时间过滤器设置为包含数据的范围（例如，选择**过去 7 天**）。
4. 选择**运行**。
5. 选择**可视化**选项卡以查看图表。
6. （可选）使用右侧的图表类型选择器更改图表类型（例如，**饼图**）。

资源管理器自动将查询结果字段映射到图表。**配置**面板显示**系列**（指标）和**维度**（分组字段），如下图所示。

![PPL 可视化显示按承运人统计航班数量的饼图]({{site.url}}{{site.baseurl}}/images/dashboards/ppl-example.png)


## 相关文档

- [使用查询创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/)

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
