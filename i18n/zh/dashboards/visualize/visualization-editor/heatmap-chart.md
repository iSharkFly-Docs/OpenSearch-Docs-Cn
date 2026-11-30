---
layout: default
title: 热力图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 30
---

# 可视化编辑器中的热力图

热力图使用颜色表示数据集中值的大小。图中的每个单元格对应两个维度的组合，单元格的颜色强度反映与该组合关联的值。

## 创建热力图

以下示例相互构建，从基本热力图开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本热力图

从一个按两个分类字段聚合数值指标的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | where FlightDelay = true | stats avg(FlightDelayMin) as avg_delay by OriginWeather, DestWeather
```
{% include copy.html %}

运行此查询后，选择**热力图**作为图表类型。字段映射如下：

- **X 轴**显示 `OriginWeather` 字段。
- **Y 轴**显示 `DestWeather` 字段。
- **值**显示 `avg_delay` 字段。

结果是一个彩色单元格网格，每个单元格代表特定出发地-目的地天气组合的平均航班延误分钟数。颜色较深的单元格表示值较高，如下图所示。

![显示按天气条件划分的平均航班延误分钟数的基本热力图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/heatmap/heatmap-initial.png){: width="100%" }

### 自定义颜色方案和刻度

为了更好地区分值，请更改颜色设置：

1. 在**热力图**部分，将**颜色方案**更改为不同的调色板（例如**黄色到橙色**）以提高对比度。
2. 启用**缩放到数据边界**以将颜色范围映射到数据的实际最小和最大值，而不是计算的边界。
3. 更改**最大颜色数**以增加或减少颜色分箱的粒度，如下图所示。

![自定义颜色方案和刻度的热力图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/heatmap/heatmap-custom-colors.png){: width="100%" }

### 启用标签

要在每个单元格内显示数值，请启用**显示标签**。如果单元格较窄，请启用**旋转**以倾斜标签以提高可读性，如下图所示。

![在单元格中显示值标签的热力图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/heatmap/heatmap-with-labels.png){: width="100%" }

## 配置热力图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择沿水平轴显示的分类字段。每个唯一值成为热力图网格中的一列。 |
| **Y 轴** | 选择沿垂直轴显示的分类字段。每个唯一值成为热力图网格中的一行。 |
| **值** | 选择一个数值字段，其大小决定每个单元格的颜色强度。每个单元格代表一个 X 轴类别和一个 Y 轴类别的交集。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 热力图

使用以下设置自定义热力图的外观。

| 设置 | 描述 |
| --- | --- |
| **使用阈值颜色** | 启用时，单元格颜色由阈值范围而不是所选颜色方案决定。 |
| **颜色方案** | 控制用于表示跨单元格值的颜色主题。支持的值：**绿色**、**蓝色**、**红色**、**灰色**、**绿色到蓝色**、**黄色到橙色**。 |
| **反转方案** | 启用时，颜色映射反转：较高的值用较浅的颜色表示，较低的值用较深的颜色表示。 |
| **颜色刻度** | 定义数据值如何映射到颜色。支持的值：**线性**、**对数**、**平方根**。 |
| **缩放到数据边界** | 启用时，从数据集计算最小和最大值并相应地映射颜色刻度。 |
| **百分比模式** | 启用时，值转换为百分比，颜色刻度在 0 和 1 之间归一化。 |
| **最大颜色数** | 控制颜色刻度中使用的最大离散颜色分箱数。 |
| **显示标签** | 启用时，在每个单元格内显示数值作为标签。 |

启用**显示标签**时可用以下设置。

| 设置 | 描述 |
| --- | --- |
| **旋转** | 启用时，将值标签旋转 45 度以在窄单元格中提高可读性。 |
| **覆盖自动颜色** | 启用时，设置自定义标签颜色。 |
| **颜色** | 启用**覆盖自动颜色**时设置自定义标签颜色。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀和小数精度的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 坐标轴

X 轴和 Y 轴共享相同的配置选项。有关更多信息，请参阅[坐标轴]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#axes)。

### 图例

图例总结了图表中使用的视觉颜色编码。

| 设置 | 描述 |
| --- | --- |
| **显示图例** | 显示或隐藏图例。 |
| **位置** | 控制图例相对于图表的显示位置。支持的值：**左**、**右**、**上**、**下**。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
