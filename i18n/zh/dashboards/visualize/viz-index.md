---
layout: default
title: 构建数据可视化
nav_order: 40
has_children: true
---

# 构建数据可视化

通过可视化数据，你可以将复杂的、大量的或数值数据转换为更容易处理的视觉表示。OpenSearch Dashboards 为你提供数据可视化工具，以改进和自动化视觉通信过程。通过使用图表、图形或地图等视觉元素来表示数据，你可以推进商业智能并支持数据驱动的决策和战略规划。

## 了解 OpenSearch Dashboards 中的可视化类型

Dashboards 有几种可视化类型来支持你的数据分析需求。以下部分概述了 Dashboards 中的可视化类型及其常见用例。

### 面积图

面积图描述随时间的变化，通常用于显示趋势。面积图更有效地识别日志数据中的模式，例如某个时间范围内的销售数据以及该时间内的趋势。请参阅[使用面积图]({{site.url}}{{site.baseurl}}/dashboards/visualize/area/)以了解更多关于如何在 Dashboards 中创建和使用它们的信息。

 <img src="{{site.url}}{{site.baseurl}}/images/dashboards/area-chart-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例面积图">

### 条形图

条形图（垂直或水平）比较分类数据并描述变量在一段时间内的变化。

垂直条形图             |  水平条形图
:-------------------------:|:-------------------------:
<img src="{{site.url}}{{site.baseurl}}/images/dashboards/bar-chart-1.png" width="300" height="300" alt="OpenSearch Dashboards 中的示例垂直条形图">  |  <img src="{{site.url}}{{site.baseurl}}/images/dashboards/bar-horizontal-1.png" width="300" height="300" alt="OpenSearch Dashboards 中的示例水平条形图">

### 控件

控件是添加到仪表板以过滤数据的面板，而不是可视化类型。控件使用户能够向仪表板添加交互式输入。你可以在 Dashboards 中创建两种类型的控件：**选项列表** 和 **范围滑块**。**选项列表** 是一个下拉选项列表，允许通过词条聚合过滤数据，例如 `machine.os.keyword`。**范围滑块** 允许在指定值范围内过滤，例如 `hour_of_day`。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/controls-1.png" width="600" height="600" alt="在 OpenSearch Dashboards 中使用控件过滤数据的示例可视化">

### 数据表

数据表或表格以表格形式显示原始数据。

<img src="{{site.url}}{{site.baseurl}}/images/data-table-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例数据表">

### 甘特图

甘特图显示序列中唯一事件的开始、结束和持续时间。甘特图在跟踪分析、遥测和异常检测用例中很有用，当你想了解计划中各种事件之间的交互和依赖关系时。**甘特图** 目前是 Dashboards 中的插件可视化类型，而不是内置类型。请参阅[甘特图]({{site.url}}{{site.baseurl}}/dashboards/visualize/gantt/)以了解如何在 Dashboards 中创建和使用它们。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/gantt-chart.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例甘特图">

### 仪表图

仪表图看起来类似于从左到右从零读取的模拟速度表。它们显示你正在测量的事物有多少，这个测量可以单独存在，也可以与另一个测量相关联，例如跟踪与基准或目标相比的性能。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/gauge-1.png" width="400" height="400" alt="OpenSearch Dashboards 中的示例仪表图">

### 热图

热图是随时间变化的直方图（数值数据分布的图形表示）的视图。热图使用颜色以表格形式显示数据来区分值在范围内的位置，而不是像直方图那样使用条形高度作为频率的表示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/heat-map-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例热图">

### 折线图

折线图比较一段时间内测量值的变化，例如按月的总销售额或按月的总销售额和净销售额。

<img src="{{site.url}}{{site.baseurl}}/images/line-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例折线图">

### 地图

你可以在 Dashboards 中创建两种类型的地图：坐标地图和区域地图。坐标地图按大小显示每个位置的数据值差异。区域地图按颜色的不同深浅显示每个位置的数据值差异。请参阅[使用地图]({{site.url}}{{site.baseurl}}/dashboards/visualize/maps/)以了解更多关于 Dashboards 中地图功能的信息。

#### 坐标地图

坐标地图在地图上显示基于位置的数据。使用坐标地图在地图上可视化 GPS 数据（纬度和经度坐标）。有关 OpenSearch 支持的坐标字段类型的信息，请参阅[地理字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/geo-shape/)和[笛卡尔字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/xy/)。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/coordinate-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例坐标地图">

#### 区域地图

区域地图显示跨地理位置的模式和趋势。区域地图是 Dashboards 中的底图之一。有关在 Dashboards 中创建自定义矢量地图的信息，请参阅[使用坐标和区域地图]({{site.url}}{{site.baseurl}}/dashboards/visualize/geojson-regionmaps/)以了解如何在 Dashboards 中创建和使用地图。

<img src="{{site.url}}{{site.baseurl}}/images/map-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例区域地图">

### Markdown

Markdown 是 Dashboards 中用于为数据可视化提供上下文的标记语言。使用 Markdown，你可以显示信息和说明以及可视化。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/markdown.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例坐标地图">

### 指标值

指标值或数字图表比较不同度量中的值。例如，你可以创建一个指标可视化来比较两个值，例如实际销售额与销售目标的比较。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/metric-chart-1.png" width="400" height="400" alt="OpenSearch Dashboards 中的示例指标图">

### 饼图

饼图比较维度中项目的值，例如总金额的百分比。

<img src="{{site.url}}{{site.baseurl}}/images/pie-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例饼图">

### TSVB

时间序列可视化构建器 (TSVB) 是 Dashboards 中的一个数据可视化工具，用于创建详细的时间序列可视化。例如，你可以使用 TSVB 构建显示随时间变化的数据的可视化，例如按状态随时间变化的航班或按延误类型随时间变化的航班延误。目前，TSVB 可用于创建以下 Dashboards 可视化类型：面积图、折线图、指标、仪表、Markdown 和数据表。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/TSVB-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例 TSVB">

### 标签云

标签（或词）云是一种显示一个词在数据集中相对于其他词使用频率的方式。这种类型的视觉效果最适合显示词或短语的频率。

<img src="{{site.url}}{{site.baseurl}}/images/word-cloud-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例标签云">

### Timeline

Timeline 是 Dashboards 中的一个数据可视化工具，你可以用它来创建时间序列可视化。目前，Timeline 可用于创建以下 Dashboards 可视化类型：面积图和折线图。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/timeline-1.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例 Timeline">

### VisBuilder

VisBuilder 是 Dashboards 中的一个拖放式数据可视化工具。它让你无需预先选择数据源或可视化类型输出即可立即查看数据。目前，VisBuilder 可用于创建以下 Dashboards 可视化类型：面积图、条形图、折线图、指标和数据表。请参阅 [VisBuilder]({{site.url}}{{site.baseurl}}/dashboards/visualize/visbuilder/) 以了解如何在 Dashboards 中创建和使用拖放式可视化。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/vis-builder-2.png" width="600" height="600" alt="OpenSearch Dashboards 中的示例 VisBuilder">

### Vega

[Vega](https://vega.github.io/vega/) 和 [Vega-Lite](https://vega.github.io/vega-lite/) 是开源的声明式语言可视化语法，用于创建、共享和保存交互式数据可视化。Vega 可视化使你能够灵活地使用分层方法可视化多维数据，以结构化方式构建和操作可视化。Vega 可用于使用任何 Dashboards 可视化类型创建自定义可视化。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/vega-1.png" width="600" height="600" alt="OpenSearch Dashboards 中带有 JSON 规范的示例 Vega 可视化">
