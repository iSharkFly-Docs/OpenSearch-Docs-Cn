---
layout: default
title: 直方图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 35
---

# 可视化编辑器中的直方图

直方图通过将值分组到分箱（桶）中并以垂直条形显示每个分箱中值的计数来显示数值字段的分布。

## 创建直方图

以下示例演示基本的直方图可视化。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本直方图

从一个按数值字段分组计数值的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | stats count() by AvgTicketPrice
```
{% include copy.html %}

运行此查询后，选择**直方图**作为图表类型。编辑器映射字段如下：

- **X 轴**显示 `AvgTicketPrice` 字段。

结果是一个显示票价分布的直方图，如下图所示。

![显示平均票价分布的直方图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/histogram-chart-basic-result.png){: width="100%" }

## 配置直方图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择要沿水平轴分布到分桶中的数值字段。 |
| **Y 轴** | 选择垂直轴的数值字段。如果留空，图表显示每个分桶中值的计数。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 分桶

以下设置控制数据如何分组到分箱中。

| 设置 | 描述 |
| --- | --- |
| **分桶大小** | 设置每个分箱的宽度。输入数值或留为**自动**让编辑器计算适当的大小。 |
| **分桶数量** | 设置要显示的最大分箱数。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀、小数精度以及最小和最大值的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 坐标轴

X 轴和 Y 轴共享相同的配置选项。有关更多信息，请参阅[坐标轴]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#axes)。

### 直方图

使用以下设置自定义直方图的外观。

| 设置 | 描述 |
| --- | --- |
| **使用阈值颜色** | 启用时，根据阈值范围为条形着色。 |
| **显示边框** | 启用时，在每个条形周围添加边框。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
