---
layout: default
title: 阈值
parent: 配置可视化
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 10
---

# 可视化编辑器中的阈值

阈值是一个边界值，当数据点达到或超过该值时，会触发颜色的视觉变化。使用阈值定义有意义的范围，以便您可以立即了解值是在正常、警告还是关键区域。

每个阈值定义一个值范围。基础阈值适用于低于第一个阈值的所有值，每个额外的阈值从其配置的值开始，直到下一个阈值开始。例如，如果基础颜色是绿色，50 处的阈值是黄色，80 处的阈值是红色，则低于 50 的值为绿色，50 到低于 80 的值为黄色，80 或更高的值为红色。

## 支持的图表类型

阈值在以下图表类型中可用：

- [面积图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/area-chart/)
- [条形图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/bar-chart/)
- [条形仪表图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/bar-gauge-chart/)
- [仪表图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/gauge-chart/)
- [热力图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/heatmap-chart/)
- [直方图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/histogram-chart/)
- [折线图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/line-chart/)
- [指标图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/metric-chart/)
- [散点图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/scatter-chart/)
- [状态时间线]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/state-timeline-chart/)
- [表格]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/table-chart/)

## 配置阈值

要添加阈值，请打开配置面板中的**阈值**部分并选择 **+ 添加阈值**。对于每个阈值，配置以下设置。

| 设置 | 描述 |
| :--- | :--- |
| **颜色** | 选择应用于落在此阈值范围内的值的颜色。选择预设颜色或自定义颜色。 |
| **值** | 输入此阈值开始的数值边界。等于或大于此数字（且低于下一个阈值）的值以此颜色显示。 |

OpenSearch Dashboards 自动按值对阈值进行排序。基础阈值始终存在，代表低于其他阈值的所有值的起始颜色。您可以更改基础颜色，但不能删除基础阈值或为其设置值。要删除任何其他阈值，请选择其旁边的垃圾箱图标。

## 按图表类型的阈值效果

阈值的应用方式因图表类型而异。某些可视化使用阈值为图表标记着色，某些使用阈值作为参考线，某些需要额外的图表特定设置，如**使用阈值颜色**或**单元格样式**。下表描述了每种图表类型中阈值的应用方式。

| 图表类型 | 阈值效果 | 额外设置 |
| :--- | :--- | :--- |
| 仪表 | 按阈值范围为仪表弧着色。当启用**使用阈值颜色**时，显示的值也使用匹配的阈值颜色。 | 启用**使用阈值颜色**。 |
| 条形仪表 | 按阈值范围为条形仪表着色。视觉结果还取决于所选的显示样式，如渐变、堆叠或基本。 | 无。 |
| 指标 | 根据指标值和所选颜色模式为指标值或背景着色。 | 设置**颜色模式**然后启用**使用阈值颜色**。 |
| 折线和面积 | 将阈值显示为水平参考线。线条或区域标记本身不会改变颜色。 | 将**阈值线模式**设置为**实线**、**虚线**或**点线**。 |
| 条形和直方图 | 启用阈值颜色时按值范围为条形着色。您还可以显示阈值参考线。 | 启用**使用阈值颜色**为条形着色。设置**阈值线模式**以显示参考线。 |
| 热力图 | 按值范围为单元格着色，覆盖所选颜色方案。 | 启用**使用阈值颜色**。 |
| 散点图 | 启用阈值颜色时按值范围为点着色。您还可以显示阈值参考线。 | 启用**使用阈值颜色**为点着色。设置**阈值线模式**以显示参考线。 |
| 状态时间线 | 按值范围为状态区域着色，覆盖值映射颜色。 | 启用**使用阈值颜色**。 |
| 表格 | 按值范围为数字表格单元格着色。 | 在**单元格样式**中，选择数值字段然后选择**彩色文本**或**彩色背景**。 |

状态时间线图还包括通过时间阈值断开值和连接空值的设置。这些设置控制时间线中的间隙，不影响本页描述的颜色阈值。
{: .note}

## 阈值示例

以下示例展示了如何使用 OpenSearch Dashboards 示例数据将阈值应用于每种支持的图表类型。

### 仪表图

在仪表图中，阈值直接为弧着色。**标准选项**下的**最小**和**最大**控件定义刻度范围，阈值将该刻度划分为彩色段。要将阈值应用于仪表图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by span(`@timestamp`, 5m)
   ```
   {% include copy.html %}

1. 选择**仪表**作为可视化类型。
1. 在**仪表**部分，启用**使用阈值颜色**。
1. 打开**阈值**部分并选择 **+ 添加阈值**。
1. 将基础颜色设置为绿色并在 `6000`、`8000` 和 `10000` 处添加阈值。

弧使用每个范围的阈值颜色，显示的值使用匹配的阈值颜色，如下图所示。

![带有阈值着色弧和以匹配阈值颜色显示的值的仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/gauge-chart-threshold-result.png){: width="100%" }

### 条形仪表图

在条形仪表图中，阈值定义每个条形的彩色范围。结果取决于所选的显示样式：

- **渐变**显示跨阈值颜色的平滑过渡。
- **堆叠**将条形划分为不同的阈值段。
- **基本**使用包含该值的阈值范围为条形着色。

要将阈值应用于条形仪表图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by span(`@timestamp`, 5m), extension
   ```
   {% include copy.html %}

1. 选择**条形仪表**作为可视化类型。
1. 在**字段**部分，将 **X 轴**设置为 `extension`，将 **Y 轴**设置为 `AVG(bytes)`。
1. 在**阈值**部分，在 `3000`、`5000` 和 `8000` 处设置阈值。
1. 在**条形仪表**部分，选择**显示样式**。

每个条形按包含其值的阈值范围着色，如下图所示。

![每个条形按其阈值范围着色的条形仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-gauge/bar-gauge-threshold-result.png){: width="100%" }

### 指标图

在指标图中，阈值根据所选**颜色模式**为显示的值或其背景着色。要将阈值应用于指标图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by span(`@timestamp`, 5m), extension
   ```
   {% include copy.html %}

1. 选择**指标**作为可视化类型。
1. 在**指标**部分，将**颜色模式**设置为**背景渐变**并启用**使用阈值颜色**。
1. 在**阈值**部分，在 `4000`、`6000` 和 `8000` 处设置阈值。

每个指标的背景使用包含指标值的阈值范围的颜色，如下图所示。

![阈值颜色应用于每个指标背景的指标图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/metric-chart-threshold-result.png){: width="100%" }

### 折线图和面积图

在折线图和面积图中，阈值显示为跨图表的水平参考线。线条或区域标记本身不会改变颜色。要向折线图或面积图添加阈值线，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by span(`@timestamp`, 5m)
   ```
   {% include copy.html %}

1. 选择**折线**作为可视化类型。
1. 打开**阈值**部分并选择 **+ 添加阈值**。
1. 在 `5000` 和 `8000` 处设置阈值。
1. 将**阈值线模式**设置为**虚线**。

每个阈值值处出现一条虚线水平线，如下图所示。

![每个阈值值处有虚线水平参考线的折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/line-area-threshold-lines.png){: width="100%" }

使用**阈值线模式**设置控制线条外观：

- **关闭**：不显示阈值线。
- **实线**：在每个阈值值处绘制实线水平线。
- **虚线**：在每个阈值值处绘制虚线水平线。
- **点线**：在每个阈值值处绘制点线水平线。

### 条形图和直方图

在条形图和直方图中，阈值可以根据每个条形的值为条形着色。这些图表类型还可以显示阈值参考线。要将阈值颜色应用于条形图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by extension
   ```
   {% include copy.html %}

1. 选择**条形**作为可视化类型。
1. 在**字段**部分，将 **X 轴**设置为 `extension`，将 **Y 轴**设置为 `AVG(bytes)`。
1. 在**条形**部分，启用**使用阈值颜色**。
1. 在**阈值**部分，在 `2000`、`4000` 和 `6000` 处设置阈值。
1. 将**阈值线模式**设置为**关闭**。

每个条形按包含其值的阈值范围着色，如下图所示。

![每个条形按其阈值范围着色的条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-histogram-threshold-result.png){: width="100%" }

### 热力图

在热力图中，阈值按值范围为单元格着色，覆盖所选颜色方案。要将阈值应用于热力图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | stats avg(bytes) by extension, `machine.os`
   ```
   {% include copy.html %}

1. 选择**热力图**作为可视化类型。
1. 在**字段**部分，将 **X 轴**设置为 `extension`，将 **Y 轴**设置为 `machine.os`，将**值**设置为 `AVG(bytes)`。
1. 在**热力图**部分，启用**使用阈值颜色**。
1. 在**阈值**部分，在 `4000`、`6000` 和 `8000` 处设置阈值。

每个单元格按包含其值的阈值范围着色，如下图所示。

![每个单元格按其阈值范围着色的热力图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/heatmap/heatmap-threshold-colors.png){: width="100%" }

### 散点图

在散点图中，阈值可以根据每个点的值为点着色。散点图还可以显示阈值参考线。要将阈值应用于散点图，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_flights` 数据集并选择**更新**。
1. 选择**散点图**作为可视化类型。
1. 在**字段**部分，将 **X 轴**设置为 `DistanceMiles`，将 **Y 轴**设置为 `AvgTicketPrice`。
1. 打开**阈值**部分并选择 **+ 添加阈值**。
1. 在 `400`、`600` 和 `800` 处设置阈值。

每个点按包含其票价的阈值范围着色，如下图所示。

![每个点按其票价阈值范围着色的散点图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/scatter-threshold-result.png){: width="100%" }

### 状态时间线

在状态时间线中，阈值按数值范围为状态区域着色。当颜色代表范围（如成功、警告和错误响应码）而不是单个值时使用阈值。要将阈值应用于状态时间线，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_logs` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | FIELDS @timestamp, response
   ```
   {% include copy.html %}

1. 选择**状态时间线**作为可视化类型。
1. 在**字段**部分，将 **X 轴**设置为 `@timestamp`，将**颜色**设置为 `response`。因为 `response` 字段是数值的，OpenSearch Dashboards 可以将其划分为阈值范围。
1. 在**阈值**部分，保持基础颜色为绿色并在 `400` 和 `500` 处设置阈值。
1. 在**状态时间线**部分，启用**使用阈值颜色**。要仅显示阈值着色的区域，保持**显示显示文本**关闭。

时间线区域按响应码范围着色：从 `0` 到低于 `400` 的值，从 `400` 到低于 `500` 的值，以及 `500` 或更高的值，如下图所示。

![按响应码范围着色区域的状态时间线]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/state-timeline-threshold-colors.png){: width="100%" }

### 表格

在表格中，阈值为数字单元格着色。要将阈值应用于表格，请按照以下步骤操作：

1. 选择 `opensearch_dashboards_sample_data_flights` 数据集。
1. 输入以下查询并选择**更新**：

   ```sql
   | FIELDS AvgTicketPrice, Carrier, Dest, Origin
   ```
   {% include copy.html %}

1. 选择**表格**作为可视化类型。
1. 在**表格**部分，将**单元格样式**设置为 `AvgTicketPrice` 并选择**彩色背景**。
1. 在**阈值**部分，在 `400`、`600` 和 `1000` 处设置阈值。

每个 `AvgTicketPrice` 单元格背景按包含其值的阈值范围着色，如下图所示。

![数字单元格背景按阈值范围着色的表格]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/table-threshold-cells.png){: width="100%" }
