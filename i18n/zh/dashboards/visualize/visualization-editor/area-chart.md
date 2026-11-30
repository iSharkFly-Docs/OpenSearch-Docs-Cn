---
layout: default
title: 面积图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 10
---

# 可视化编辑器中的面积图

面积图将数据点用线连接并填充每条线下方的区域。使用面积图显示随时间变化的数量和组成。堆叠多个系列可以查看每个类别对总数的贡献。

## 创建面积图

以下示例相互构建，从基本图表开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本面积图

从一个按时间统计事件数量的聚合查询开始：

```sql
source = opensearch_dashboards_sample_data_logs | stats count() by SPAN(@timestamp, 1d)
```
{% include copy.html %}

运行此查询后，可视化编辑器会自动映射字段：

- **X 轴**显示 `SPAN(@timestamp, 1d)` 字段。
- **Y 轴**显示 `count()` 字段。

结果是一个显示每天事件数量的单个填充区域，如下图所示。

![显示随时间变化计数的基本面积图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/area-chart-basic-result.png){: width="100%" }

### 堆叠面积图

在查询中添加第三个维度，按类别将数据拆分为多个堆叠系列：

```sql
source = opensearch_dashboards_sample_data_logs | stats count() by SPAN(@timestamp, 1d), response
```
{% include copy.html %}

此查询按时间和 `response` 字段（HTTP 状态码）分组计数。选择 `response` 作为**颜色**字段，为每个状态码值（例如 200、404、503）渲染单独的堆叠区域。

结果是一个堆叠面积图，每个 HTTP 响应码以不同颜色显示。图表将区域堆叠在一起，同时显示各个类别的数量和所有类别的总数，如下图所示。

![按 HTTP 响应码显示计数的堆叠面积图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/area-chart-stacked-result.png){: width="100%" }

## 配置面积图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择日期或数字字段作为水平轴，定义数据绘制的分桶（例如 `SPAN(@timestamp, 1d)`）。 |
| **Y 轴** | 选择一个或多个数字字段作为单独的区域绘制。当选择多个字段时，每个字段都渲染为自己的区域层。 |
| **颜色** | 选择分类字段将数据拆分为多个堆叠系列，每个系列以不同颜色渲染。例如，使用 `response` 状态码字段为每个 HTTP 状态码显示单独的堆叠区域。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 区域

以下设置控制区域填充、线条样式和值显示。

| 设置 | 描述 |
| --- | --- |
| **堆叠** | 控制多个系列的显示方式。**无**将系列叠加而不堆叠。**堆叠**将系列值相加。**百分比**将系列堆叠为总数的百分比。 |
| **填充不透明度** | 设置线条下方填充区域的不透明度。 |
| **渐变模式** | 控制填充渐变。**无**使用纯色填充。**不透明度**使填充向基线逐渐淡出。**色调**向基线使用较浅的颜色。 |
| **线条样式** | 控制图表是显示带点的线条（**默认**）、仅线条（**仅线条**）还是仅点（**仅点**）。 |
| **线条虚线样式** | 将线条图案设置为**实线**、**虚线**或**点线**。 |
| **插值** | 确定点的连接方式。**直线**在点之间绘制直线。**平滑**应用曲线。**阶梯**创建阶梯图案。 |
| **线条宽度** | 设置线条的粗细（像素）。支持 1-10 范围内的值。 |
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
