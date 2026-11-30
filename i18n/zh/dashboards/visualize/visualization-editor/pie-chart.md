---
layout: default
title: 饼图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 50
---

# 可视化编辑器中的饼图

饼图将数据显示为圆形的比例扇区。使用饼图显示部分与整体的关系。

## 创建饼图

以下示例相互构建，从基本图表开始逐步添加自定义设置。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本饼图

从一个按类别统计事件数量的聚合查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | stats count() by Carrier
```
{% include copy.html %}

运行此查询后，可视化编辑器会自动映射字段：

- **大小**显示 `count()` 字段。
- **颜色**显示 `Carrier` 字段。

默认渲染为**环形**图。每个航空公司显示为与其事件数量成比例的彩色扇区，如下图所示。

![按航空公司显示计数的环形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/pie-chart-donut-result.png){: width="100%" }

### 自定义饼图

打开**饼图**设置面板并配置以下选项：

1. 将**显示为**从**环形**更改为**饼图**以渲染没有中心孔的完整圆形。
1. 启用**显示值**以在每个扇区上显示计数。
1. 启用**显示标签**以在每个扇区旁边显示航空公司名称。
1. 将**截断后**设置为 `300` 以显示较长的标签文本，如下图所示。

![启用饼图模式、显示值和显示标签的饼图设置]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/pie-chart-settings-custom.png){: width="400" }

结果是一个完整的饼图，每个扇区上都显示类别标签和数值，如下图所示。

![显示标签和值的饼图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/pie-chart-labels-result.png){: width="100%" }

## 配置饼图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置数据字段。

| 字段 | 描述 |
| --- | --- |
| **大小** | 选择一个数值字段来确定每个扇区的大小。例如，`count()` 使每个扇区与该类别中的事件数量成比例。 |
| **颜色** | 选择一个分类字段将数据拆分为单独的扇区，每个扇区以不同颜色渲染。例如，使用 `Carrier` 字段为每个航空公司显示一个扇区。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 饼图

下表描述了饼图设置。

| 设置 | 描述 |
| --- | --- |
| **显示为** | 控制图表渲染为完整饼图还是**环形**（环形）形状。**环形**是默认值。 |
| **显示值** | 启用时，在图表上显示每个扇区的数值。 |
| **显示标签** | 启用时，在图表上显示每个扇区的类别标签。 |
| **截断后** | 设置标签截断前的最大宽度（像素）。仅在启用**显示标签**时可见。 |

### 标准选项

有关配置单位、单位后缀和小数精度的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 图例

图例总结了图表中使用的视觉颜色编码。

| 设置 | 描述 |
| --- | --- |
| **显示图例** | 显示或隐藏图例。 |
| **位置** | 控制图例相对于图表的显示位置。支持的值：**左**、**右**、**上**、**下**。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
