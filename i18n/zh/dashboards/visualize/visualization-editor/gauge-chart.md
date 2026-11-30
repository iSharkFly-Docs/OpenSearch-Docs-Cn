---
layout: default
title: 仪表图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 25
---

# 可视化编辑器中的仪表图

仪表图在半圆弧上显示单个数值。使用仪表图显示指标与定义的阈值或目标范围的比较情况。

## 创建仪表图

以下示例相互构建，从基本仪表开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本仪表图

从一个返回单个数值聚合的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | FIELDS AvgTicketPrice
```
{% include copy.html %}

运行此查询后，选择**仪表**作为图表类型。可视化自动应用**最后**计算将系列简化为单个值进行显示。编辑器映射字段如下：

- **值**字段显示 `AvgTicketPrice` 字段（默认使用**最后**计算）。

结果是一个显示最后一个票价值的仪表，带有默认的绿色弧线，如下图所示。

![显示最后平均票价的初始仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/gauge/gauge-initial-look.png){: width="100%" }

### 添加阈值

定义阈值断点以将仪表弧线分割成彩色范围，指示值的健康状态。

使用前面示例中的相同查询，在设置面板中打开**阈值**部分并添加阈值。例如：

- 基础颜色：绿色（低于 500 的值）
- 500 处的阈值：黄色（中等价格范围）
- 800 处的阈值：红色（高价格范围）

弧线现在显示彩色带——绿色到 500，黄色从 500 到 800，红色高于 800。启用**使用阈值颜色**将匹配的阈值颜色应用于显示的值文本和弧线，如下图所示。

![带有颜色编码阈值带的仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/gauge/gauge-with-thresholds.png){: width="100%" }

### 自定义仪表刻度

要根据代表完整预期范围的固定刻度监控票价，请打开**标准选项**部分并设置：

- **最小**：`500`
- **最大**：`1200`

仪表现在始终跨越 500 到 1200，便于在拆分面板之间进行比较，如下图所示。

![带有自定义最小/最大刻度的仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/gauge/gauge-custom-scale.png){: width="100%" }

## 配置仪表图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置数据字段。

| 字段 | 描述 |
| --- | --- |
| **值** | 选择一个数值字段，其值使用配置的计算方法简化为单个数字。结果显示为仪表的当前值。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 仪表

| 设置 | 描述 |
| --- | --- |
| **使用阈值颜色** | 启用时，中心数值采用当前值所在阈值范围的颜色。 |
| **显示标题** | 在数值下方显示标签。默认为字段名称，但您可以用自定义文本覆盖它。 |
| **标题** | 启用**显示标题**时在值下方显示的自定义标题文本。如果留空，则使用字段名称。 |

### 值选项

| 设置 | 描述 |
| --- | --- |
| **计算** | 确定如何将多个数据点简化为仪表上显示的单个值。支持的值：**最后 \***、**最后**、**第一 \***、**第一**、**最小**、**最大**、**平均**、**中位数**、**方差**、**计数**、**去重计数**、**总计**。有关更多信息，请参阅[值计算]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/value-calculations/)。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀、小数精度以及最小和最大值的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。
