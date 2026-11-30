---
layout: default
title: 指标图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 45
---

# 可视化编辑器中的指标图

指标图突出显示单个数值。使用指标图显示关键绩效指标（KPI）或汇总统计数据。

## 创建指标图

以下示例演示基本的指标可视化。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本指标图

从一个返回数值字段的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | FIELDS AvgTicketPrice
```
{% include copy.html %}

运行此查询后，选择**指标**作为图表类型。编辑器映射字段如下：

- **值**字段显示 `AvgTicketPrice` 字段（默认使用**最后**计算）。

结果是一个显示最后一个票价值的大数字，如下图所示。

![显示最后平均票价的指标图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/metric-chart-basic-result.png){: width="100%" }

## 配置指标图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置数据字段。

| 字段 | 描述 |
| --- | --- |
| **值** | 选择一个数值字段显示为指标值。该字段使用配置的计算方法简化为单个数字。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 指标

| 设置 | 描述 |
| --- | --- |
| **文本显示** | 控制值旁边显示的文本。支持的值：**仅值**、**仅名称**、**值和名称**、**无**。 |
| **颜色模式** | 控制阈值颜色如何应用于指标。支持的值：**无**（无颜色）、**值**（为值文本着色）、**背景渐变**（应用渐变背景）、**背景纯色**（应用纯色背景）。 |
| **显示百分比** | 启用时，将值显示为最大值的百分比。 |
| **使用阈值颜色** | 启用时，根据当前值将阈值颜色应用于指标。 |

### 值选项

| 设置 | 描述 |
| --- | --- |
| **计算** | 确定如何将多个数据点简化为单个值。支持的值：**最后 \***、**最后**、**第一 \***、**第一**、**最小**、**最大**、**中位数**、**方差**、**去重计数**、**计数**、**总计**。有关更多信息，请参阅[值计算]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/value-calculations/)。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀和小数精度的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 文本大小

| 设置 | 描述 |
| --- | --- |
| **值大小** | 控制显示值的字体大小。 |
| **标题大小** | 控制指标标题的字体大小。 |
| **百分比大小** | 控制百分比显示的字体大小（启用**显示百分比**时）。 |
