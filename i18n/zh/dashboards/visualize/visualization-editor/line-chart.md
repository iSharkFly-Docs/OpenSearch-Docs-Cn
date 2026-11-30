---
layout: default
title: 折线图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 40
---

# 可视化编辑器中的折线图

折线图将数据点用线连接绘制。使用折线图显示趋势和随时间的变化。在同一时间轴上比较多个系列，并使用辅助 Y 轴关联具有不同刻度的指标。

## 创建折线图

以下示例相互构建，从基本图表开始逐步增加复杂性。它们使用示例 Web 日志数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本折线图

从一个按时间统计事件数量的聚合查询开始：

```sql
source = opensearch_dashboards_sample_data_logs | stats count() by SPAN(@timestamp, 1h)
```
{% include copy.html %}

运行此查询后，可视化编辑器会自动选择**折线**图并映射字段：

- **X 轴**显示 `SPAN(@timestamp, 1h)` 字段。
- **Y 轴**显示 `count()` 字段。

结果是一条显示每小时事件数量的单线，如下图所示。

![显示每小时事件数量的基本折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/line-chart-basic-result.png){: width="100%" }

### 多系列折线图

在查询中添加第三个维度，按类别将数据拆分为多个系列：

```sql
source = opensearch_dashboards_sample_data_logs | stats count() by SPAN(@timestamp, 1h), response
```
{% include copy.html %}

此查询按时间和 `response` 字段（HTTP 状态码）分组计数。选择 `response` 作为**颜色**字段，为每个状态码值（例如 200、404、503）渲染单独的线条。

结果是一个多系列折线图，每个 HTTP 响应码以不同颜色显示，如下图所示。

![按 HTTP 响应码显示计数的多系列折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/line-chart-multi-series.png){: width="100%" }

### 多个 Y 轴字段

当查询计算多个指标时，您可以将它们全部绘制在同一图表上：

```sql
source = opensearch_dashboards_sample_data_logs | stats avg(bytes), max(bytes) by SPAN(@timestamp, 1h)
```
{% include copy.html %}

此查询返回两个数值字段：`avg(bytes)` 和 `max(bytes)`。在 **Y 轴**字段列表中选择 `avg(bytes)` 和 `max(bytes)`，将它们作为同一刻度上的单独线条绘制。

结果显示随时间变化的平均和最大字节值，如下图所示。

![两个 Y 轴指标绘制在一起的折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/line-chart-multiple-y-result.png){: width="100%" }

### 辅助 Y 轴（双轴）

当两个指标的刻度差异很大时，将它们绘制在同一轴上可能使其中一个看起来很平坦。使用 **Y 轴（第二）**字段为第二个指标在图表右侧提供自己的刻度。

使用前面示例中的相同查询：

```sql
source = opensearch_dashboards_sample_data_logs | stats avg(bytes), max(bytes) by SPAN(@timestamp, 1h)
```
{% include copy.html %}

这次，将 `avg(bytes)` 分配给 **Y 轴**，将 `max(bytes)` 分配给 **Y 轴（第二）**。

结果是一个双轴图表。左轴缩放到 `avg(bytes)`，右轴缩放到 `max(bytes)`，如下图所示。

![avg(bytes) 作为线条和 max(bytes) 作为条形的双轴图表]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/line-chart-dual-axis-result.png){: width="100%" }

## 配置折线图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择日期或数字字段作为水平轴。此字段定义数据绘制的分桶（例如 `SPAN(@timestamp, 1h)`）。 |
| **Y 轴** | 选择一个或多个数字字段作为单独的线条绘制。当选择多个字段时，每个字段在同一刻度上渲染为自己的线条。 |
| **Y 轴（第二）** | 选择一个数值字段叠加到具有自己刻度的辅助轴上。当两个指标具有不同的单位或量级时使用此选项。 |
| **颜色** | 选择分类字段将数据拆分为多个系列，每个系列以不同颜色渲染。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 线条

下表描述了线条样式设置。

| 设置 | 描述 |
| --- | --- |
| **线条样式** | 控制图表是显示带点的线条（**默认**）、仅线条（**仅线条**）还是仅点（**仅点**）。 |
| **线条虚线样式** | 将线条图案设置为**实线**、**虚线**或**点线**。 |
| **插值** | 确定点的连接方式。**直线**在点之间绘制直线。**平滑**应用曲线。**阶梯**创建阶梯图案，适用于在离散间隔变化的数据。 |
| **线条宽度** | 设置线条的粗细（像素）。支持 1-10 范围内的值。 |
| **点大小** | 设置数据点的大小。此设置在显示点时可用。 |
| **显示值** | 在图表上显示值标签。 |
| **显示当前时间标记** | 显示当前时间的垂直标记。此设置仅在 X 轴使用日期字段时可用。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀、小数精度以及最小和最大值的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 坐标轴

X 轴和 Y 轴共享相同的配置选项。有关更多信息，请参阅[坐标轴]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#axes)。

### 图例

有关配置图例的信息，请参阅[图例]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#legend)。

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
