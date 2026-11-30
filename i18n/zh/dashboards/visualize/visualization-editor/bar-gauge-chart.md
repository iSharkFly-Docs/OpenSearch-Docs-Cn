---
layout: default
title: 条形仪表图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 20
---

# 可视化编辑器中的条形仪表图

条形仪表图将数值显示为刻度上的水平或垂直条形，将每个字段简化为单个值。与条形图不同，条形仪表图设计用于将值与定义的阈值进行比较。

## 创建条形仪表图

以下示例相互构建，从基本图表开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本条形仪表图

从一个按分类字段分组数值指标的查询开始：

```sql
source = opensearch_dashboards_sample_data_logs | stats avg(bytes) by machine.os
```
{% include copy.html %}

运行此查询后，选择**条形仪表**作为图表类型。字段映射如下：

- **X 轴**显示 `machine.os` 字段（分类）。
- **Y 轴**显示 `avg(bytes)` 字段（数值）。

结果是一组垂直条形，每个操作系统一个，显示每个操作系统的平均字节数。**显示未填充区域**切换默认启用，在每个条形后面显示灰色背景以指示到最大值的剩余距离，如下图所示。

![显示按操作系统划分的平均字节数的基本条形仪表]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-gauge/bar-gauge-initial.png){: width="100%" }

### 添加阈值和显示样式

打开**阈值**部分并定义断点以对条形进行颜色编码。例如：

- 基础颜色：绿色（低于 3000 的值）
- 3000 处的阈值：橙色（中等范围）
- 5000 处的阈值：红色（高范围）

然后在**条形仪表**部分，切换**显示样式**以查看不同的视觉处理：

**渐变**——每个条形填充通过其经过的阈值的平滑颜色过渡，如下图所示。

![渐变显示样式的条形仪表]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-gauge/bar-gauge-gradient.png){: width="100%" }

**堆叠**——每个条形在阈值边界处分为不同的彩色段，如下图所示。

![堆叠显示样式的条形仪表]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-gauge/bar-gauge-stack.png){: width="100%" }

**基本**——每个条形根据值达到的最高阈值使用单一纯色，如下图所示。

![基本显示样式的条形仪表]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-gauge/bar-gauge-basic.png){: width="100%" }

## 配置条形仪表图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择分类字段（用于类别标签）或数值字段（用于条形值）。 |
| **Y 轴** | 选择互补字段。如果 X 轴是分类的，则为 Y 轴选择数值字段（反之亦然）。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 值选项

| 设置 | 描述 |
| --- | --- |
| **计算** | 确定如何将同一类别的多个数据点简化为单个值。支持的值：**最后 \***、**最后**、**第一 \***、**第一**、**最小**、**最大**、**平均**、**中位数**、**方差**、**计数**、**去重计数**、**总计**。有关更多信息，请参阅[值计算]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/value-calculations/)。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀、小数精度以及最小和最大值的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 条形仪表

| 设置 | 描述 |
| --- | --- |
| **显示样式** | 控制条形填充的渲染方式。**渐变**使用从阈值生成的平滑颜色渐变填充条形。**堆叠**显示每个阈值范围的不同彩色段。**基本**使用匹配阈值的单一纯色填充条形。 |
| **值显示** | 控制数值标签的着色方式。**值颜色**使用映射的阈值为文本着色。**文本颜色**使用默认文本颜色。**隐藏**完全隐藏值。 |
| **显示未填充区域** | 启用时，在每个条形的填充部分后面显示灰色背景，便于查看到最大值的剩余距离。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
