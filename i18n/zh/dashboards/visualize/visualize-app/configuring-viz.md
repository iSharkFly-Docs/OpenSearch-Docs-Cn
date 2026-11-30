---
layout: default
title: 配置可视化
parent: 在可视化应用中创建可视化
grand_parent: 构建数据可视化
nav_order: 200
redirect_from:
  - /dashboards/visualize/viz-tool-ref/
---

# 配置可视化

配置面板位于**可视化**应用的右侧。它包含两个或多个选项卡，具体取决于正在编辑的可视化类型。有关术语定义，请参阅[概念]({{site.url}}{{site.baseurl}}/dashboards/getting-started/concepts/)。

配置面板包含以下选项卡：

- **数据**选项卡允许向可视化添加指标和数据分桶。
- **指标和坐标轴**选项卡控制显示选项，如如何显示坐标轴、标签和刻度；文本显示和对齐以及特定于可视化的选项。对于某些可视化类型，此选项卡标记为**选项**。
- **面板设置**选项卡包含面板范围设置的选项，如图例、工具提示和网格线。

## 数据选项卡

**数据**选项卡使用[聚合]({{site.url}}{{site.baseurl}}/aggregations/)来确定显示的数据及其分组方式。配置可视化时，OpenSearch Dashboards 会根据您的选择自动生成聚合查询。有关实践演练，请参阅[创建基于聚合的可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/aggregation-based-viz/)。

以下可视化类型使用带有聚合的**数据**选项卡：**面积图**、**水平条形图**、**垂直条形图**、**坐标地图**、**数据表**、**仪表图**、**目标图**、**热力图**、**折线图**、**指标**、**饼图**、**区域地图**和**标签云**。
{: .note}

典型的**数据**选项卡如下图所示。

![可视化工具数据设置]({{site.url}}{{site.baseurl}}/images/dashboards/viz-tools-data.png){: width="600" }

**数据**选项卡通常包含两种类型的面板用于向可视化添加元素：

- **Y 轴**、**数据**或**指标**面板用于选择要显示的字段
- **X 轴**或**分桶**面板用于选择如何分割数据以进行显示

**指标**和**分桶**面板都使用_渐进式披露_，这意味着后续可用的选项基于您在面板中的上一个选择。选择指标或分桶的典型顺序如下：

1. 从可用选项的下拉列表中选择聚合类型，如平均值、计数、最大值或最小值。

1. 从下拉列表中选择字段。字段选择仅限于可应用所选聚合的数据类型。例如，**Count** 聚合适用于整个文档，因此不显示字段选择。**Date Histogram** 聚合仅适用于时间戳字段。

1. 您可以选择其他选项，如范围间隔或在可视化中标记字段的自定义名称。

1. 您可以选择添加更多字段或分桶。例如，在选择直方图的 _X 轴_分桶类型以在条形图中跨产品类别显示成本变量后，您可能会添加一个_拆分图表_分桶来为每个客户性别显示单独的条形图。

### 指标聚合

指标聚合出现在**指标**面板中，并成为图表中的 Y 轴值。下表列出了可用的指标聚合。

| 指标 | 描述 | 需要字段 |
| :--- | :--- | :--- |
| `Count` | 计算每个桶中的文档数。这是新可视化的默认指标，不需要字段选择。在聚合 API 中，每个[分桶聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/)响应都包含一个 `doc_count` 字段，其中包含该桶中的文档数——而 `Count` 显示此值。 | 否 |
| [`Average`]({{site.url}}{{site.baseurl}}/aggregations/metric/average/) | 计算数字字段的平均值。 | 是 |
| [`Max`]({{site.url}}{{site.baseurl}}/aggregations/metric/maximum/) | 返回数字字段的最大值。 | 是 |
| [`Median`]({{site.url}}{{site.baseurl}}/aggregations/metric/percentile/) | 返回数字字段的第 50 百分位值。在聚合 API 中，这使用第 50 位的 `percentiles` 聚合。 | 是 |
| [`Min`]({{site.url}}{{site.baseurl}}/aggregations/metric/minimum/) | 返回数字字段的最小值。 | 是 |
| [`Percentile Ranks`]({{site.url}}{{site.baseurl}}/aggregations/metric/percentile-ranks/) | 返回数字字段中指定值的百分位排名。选择后，在**值**列表中输入阈值以定义计算排名的点。 | 是 |
| [`Percentiles`]({{site.url}}{{site.baseurl}}/aggregations/metric/percentile/) | 返回数字字段指定百分位排名处的值。选择后，配置**百分比**列表以定义要计算的百分位数。默认值为 1、5、25、50、75、95 和 99。每个百分位数在可视化中显示为单独的系列。 | 是 |
| [`Standard Deviation`]({{site.url}}{{site.baseurl}}/aggregations/metric/extended-stats/) | 计算数字字段的标准差。在聚合 API 中，这使用 `extended_stats` 聚合。 | 是 |
| [`Sum`]({{site.url}}{{site.baseurl}}/aggregations/metric/sum/) | 计算数字字段的总和。 | 是 |
| [`Top Hit`]({{site.url}}{{site.baseurl}}/aggregations/metric/top-hits/) | 返回按指定指标排序的字段的一个或多个最高值。选择后，配置**聚合方式**（如何组合多个值：`Concat`、`Min`、`Max`、`Sum` 或 Average）、**大小**（要返回的最高值数量）、**排序依据**（排序字段）和**顺序**（升序或降序）。 | 是 |
| [`Unique Count`]({{site.url}}{{site.baseurl}}/aggregations/metric/cardinality/) | 计算字段中不同值的数量。在聚合 API 中，这对应于 `cardinality` 聚合。 | 是 |

### 父管道聚合

父管道聚合基于同一桶内另一个指标的输出计算值。它们出现在**指标**面板中基本指标聚合下方。

选择父管道聚合后，使用**指标**下拉列表选择要操作的指标。从 Y 轴选择现有指标，或选择**自定义指标**以内联定义新指标（这会显示一个嵌套的聚合选择器，您可以在其中配置任何基本指标聚合）。

| 指标 | 描述 |
| :--- | :--- |
| [`Cumulative Sum`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/cumulative-sum/) | 计算有序桶中指标的累计总和。 |
| [`Derivative`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/derivative/) | 计算连续桶之间指标的变化率。 |
| [`Moving Avg`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/moving-avg/) | 计算滑动窗口桶中指标的移动平均值。 |
| [`Serial Diff`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/serial-diff/) | 计算指标值与系列中较早值之间的差异。 |

### 兄弟管道聚合

兄弟管道聚合从兄弟聚合中的所有桶计算单个值，并将其与其他指标一起显示。它们出现在**指标**面板中父管道聚合下方。

与父管道聚合一样，兄弟管道聚合使用**指标**下拉列表选择要操作的指标。选择现有指标或**自定义指标**以内联定义一个。

| 指标 | 描述 |
| :--- | :--- |
| [`Average Bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/avg-bucket/) | 计算所有桶中指标的平均值。 |
| [`Max Bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/max-bucket/) | 返回所有桶中指标的最大值。 |
| [`Min Bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/min-bucket/) | 返回所有桶中指标的最小值。 |
| [`Sum Bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/sum-bucket/) | 计算所有桶中指标的总和。 |

### 分桶聚合

分桶聚合出现在**分桶**面板中，并确定数据如何分组。当您在**分桶**面板中选择**添加**时，首先选择分桶类型：

| 分桶类型 | 描述 |
| :--- | :--- |
| X 轴 | 沿图表的水平轴对数据进行分组。 |
| 拆分系列 | 在同一图表内创建多个系列（折线、条形或区域），每个代表不同的组。 |
| 拆分图表 | 为每个组创建单独的图表，以行或列布局显示。 |

选择分桶类型后，您选择分桶聚合以定义数据的分组方式。下表列出了可用的分桶聚合。

| 聚合 | 描述 |
| :--- | :--- |
| [`Date Histogram`]({{site.url}}{{site.baseurl}}/aggregations/bucket/date-histogram/) | 将文档分组到时间间隔（例如，每小时、每天或每周）。需要日期字段。 |
| [`Date Range`]({{site.url}}{{site.baseurl}}/aggregations/bucket/date-range/) | 将文档分组到您定义的自定义日期范围。需要日期字段。 |
| [`Filters`]({{site.url}}{{site.baseurl}}/aggregations/bucket/filters/) | 按您定义的自定义查询过滤器对文档进行分组。每个过滤器创建一个桶。 |
| [`Histogram`]({{site.url}}{{site.baseurl}}/aggregations/bucket/histogram/) | 将数值分组到固定大小的间隔。需要数字字段。 |
| [`IPv4 Range`]({{site.url}}{{site.baseurl}}/aggregations/bucket/ip-range/) | 将文档分组到自定义 IP 地址范围。需要 IP 字段。 |
| [`Range`]({{site.url}}{{site.baseurl}}/aggregations/bucket/range/) | 将数值分组到您定义的自定义范围。需要数字字段。 |
| [`Significant Terms`]({{site.url}}{{site.baseurl}}/aggregations/bucket/significant-terms/) | 识别在所选数据集中比在整个索引中出现更频繁的词条。需要关键字或文本字段。 |
| [`Terms`]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms/) | 按字段的唯一值对文档进行分组。需要关键字、数字、IP 或布尔字段。 |

有关分桶聚合类型的更多信息，请参阅[分桶聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/)。


## 指标和坐标轴选项卡

典型的**指标**选项卡如下图所示。

![可视化工具指标和坐标轴设置]({{site.url}}{{site.baseurl}}/images/dashboards/viz-tools-metrics.png){: width="600" }

与**数据**选项卡一样，**指标和坐标轴**（或**选项**）选项卡的内容取决于可视化类型以及您选择的数据的具体情况。选项差异很大，但通常分为以下类别。这不是详尽的列表：


### 指标选项

指标或显示选项包括：

- 图形的形式因素，如仪表的圆形或弧形；或折线/条形/面积图表类型
- 特定于可视化的选项，如堆叠或正常（叠加）面积图
- 是否在折线图中显示线条和点、线宽和线条样式（如直线或平滑）
- 范围宽度
- 颜色方案（例如，用于热力图）


### 坐标轴选项

X 轴和 Y 轴选项包括：

- 坐标轴的位置
- 模式，如正常或百分比刻度
- 是否显示或截断标签及其对齐方式
- 坐标轴的自定义标题
- 是否显示坐标轴线和刻度标记


## 面板设置

典型的**面板设置**选项卡如下图所示。

![可视化工具面板设置]({{site.url}}{{site.baseurl}}/images/dashboards/viz-tools-panel.png){: width="600" }

**面板设置**选项卡控制面板范围的显示选项，如下所示：

- 更改图例的位置
- 显示阈值线
- 在时间线上突出显示当前时间
- 显示或隐藏垂直或水平网格线
- 在图表上标记值


## 图例颜色

图例在范围、分类或文本变量由颜色表示的图表中显示颜色键。

使用图例更改图形元素的颜色。要更改颜色，请按照以下步骤操作：

1. 选择图例中的条目。

2. 从出现的调色板中选择颜色。

![可视化图例]({{site.url}}{{site.baseurl}}/images/dashboards/legend-colors.png){: width="300" }

## 后续步骤

- 有关实践教程，请参阅[创建基于聚合的可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/aggregation-based-viz/)。
