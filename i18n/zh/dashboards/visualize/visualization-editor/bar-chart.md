---
layout: default
title: 条形图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 15
---

# 可视化编辑器中的条形图

条形图将数据显示为垂直或水平条形。使用条形图比较离散类别。选择**颜色**字段将类别拆分为子组，并添加阈值线来标记高于或低于目标的值。

## 创建条形图

以下示例相互构建，从基本图表开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本条形图

从一个按类别统计事件数量的聚合查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | stats count() by Carrier
```
{% include copy.html %}

运行此查询后，可视化编辑器会自动选择**条形**图并映射字段：

- **X 轴**显示 `Carrier` 字段。
- **Y 轴**显示 `count()` 字段。

结果是一个比较每个航空公司事件数量的条形图，如下图所示。

![显示按航空公司计数的基本条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-basic-result.png){: width="100%" }

### 分组条形图

在查询中添加第二个维度，将每个类别拆分为子组：

```sql
source = opensearch_dashboards_sample_data_flights | stats count() by Carrier, Cancelled
```
{% include copy.html %}

此查询按航空公司和 `Cancelled` 字段分组计数。选择 `Cancelled` 作为**颜色**字段，为每个航空公司内的每个取消状态渲染单独的条形。

结果是一个分组条形图，每个航空公司有两个并排的条形——一个用于未取消的航班，一个用于已取消的航班——便于比较每个取消状态的航班数量，如下图所示。

![按航空公司和取消状态显示计数的分组条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-grouped-result.png){: width="100%" }

### 添加阈值

使用阈值添加参考线并根据目标值对条形进行颜色编码。

使用前面示例中的相同分组条形图，配置设置面板：

1. 在**条形**部分，启用**使用阈值颜色**。
1. 在**阈值**部分，选择 **+ 添加阈值**。
1. 将基础颜色设置为绿色（`#00BD6B`）并在值 `200` 处添加红色（`#F13939`）阈值。
1. 将**阈值线模式**设置为**虚线**，如下图所示。

![在 200 处配置阈值的条形图设置]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-threshold-settings.png){: width="400" }

结果显示根据阈值规则着色的条形：低于 200 的条形显示为绿色，高于 200 的条形显示为红色。200 处的虚线参考线提供了清晰的视觉锚点，如下图所示。

![带有阈值着色和 200 处虚线参考线的条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-threshold-result.png){: width="100%" }

## 配置条形图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择定义水平轴上分组的分类或日期字段（例如 `Carrier`）。 |
| **Y 轴** | 选择一个或多个数字字段来确定条形的高度。当选择多个字段时，每个字段在每个类别组内渲染为单独的条形。 |
| **颜色** | 选择分类字段将每个类别拆分为分组条形，每个条形以不同颜色渲染。例如，使用 `Cancelled` 字段在每个航空公司内显示已取消和未取消航班的单独条形。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 条形

以下设置控制条形的显示样式和大小。

| 设置 | 描述 |
| --- | --- |
| **堆叠** | 控制多个系列的显示方式。**无**将系列叠加而不堆叠。**堆叠**将系列值相加。**百分比**将系列堆叠为总数的百分比。 |
| **填充不透明度** | 设置条形的不透明度。 |
| **大小** | 控制条形宽度。**自动**自动调整条形大小。**手动**设置特定的宽度百分比（1-100）。 |
| **圆角** | 设置每个条形的圆角（像素）。 |
| **显示值** | 在图表上显示值标签。 |
| **使用阈值颜色** | 启用时，图表根据**阈值**部分中定义的阈值规则为条形着色。 |
| **显示边框** | 启用时，在每个条形周围添加边框。 |
| **边框宽度** | 设置边框粗细（像素）。此设置在启用**显示边框**时可用。 |
| **边框颜色** | 设置边框颜色。此设置在启用**显示边框**时可用。 |

### 分桶

以下设置控制每个条形内数据的聚合方式。

| 设置 | 描述 |
| --- | --- |
| **类型** | 用于计算每个分桶值的聚合类型。支持的值：**求和**、**平均**、**最小**、**最大**、**计数**。 |
| **间隔** | 将数据分组到分桶的时间间隔。支持的值：**自动**、**月**、**日**、**小时**、**分钟**、**秒**。 |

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
