---
layout: default
title: 表格
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 65
---

# 可视化编辑器中的表格

表格以行和列显示查询结果。使用表格查看原始数据或汇总统计信息。

## 创建表格

以下示例演示基本的表格可视化。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本表格

从一个返回多个字段的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | fields Carrier, AvgTicketPrice, DistanceMiles, FlightDelayMin | head 20
```
{% include copy.html %}

运行此查询后，选择**表格**作为图表类型。结果是一个将所选字段显示为列的表格，如下图所示。

![显示航班数据的表格]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/table-chart-basic-result.png){: width="100%" }

## 配置表格

您可以在配置面板中配置以下设置。

### 表格

| 设置 | 描述 |
| --- | --- |
| **每页最大行数** | 设置每页显示的最大行数。 |
| **单元格对齐** | 控制单元格内的文本对齐方式。支持的值：**自动**、**左**、**居中**、**右**。 |
| **单元格样式** | 选择**添加新单元格类型**以对特定列应用自定义样式。 |
| **列过滤器** | 启用时，在列标题中显示过滤器控件以进行交互式过滤。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 表格页脚

| 设置 | 描述 |
| --- | --- |
| **显示页脚** | 启用时，显示包含每列汇总计算的页脚行。 |

### 数据链接

选择**添加链接**以在表格单元格内创建可点击的链接。使用数据链接根据单元格值导航到外部 URL 或其他仪表板。
