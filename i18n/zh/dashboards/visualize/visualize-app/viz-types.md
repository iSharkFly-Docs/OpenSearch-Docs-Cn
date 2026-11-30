---
title: 可视化类型
description: "使用可视化应用在 OpenSearch Dashboards 中创建数据可视化的推荐可视化类型，包括图表、表格和地图。"
---

# 可视化类型

**可视化**应用支持以下可视化类型，按类别分组。每个描述都包含指导，说明何时该可视化类型最有效。有关更多信息，请参阅各个可视化类型页面。

## 文本可视化

文本可视化使用文字和数字而不是图形元素来显示数据。它们提供细节并帮助关键数据在仪表板上脱颖而出。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**指标可视化**](/dashboards/visualize/visualize-app/metric) <br><br> ![指标](/images/dashboards/metric-chart-1.png) | 显著显示单个数值。用于 KPI 和汇总统计。 |
| [**标签云**](/dashboards/visualize/visualize-app/tag-cloud) <br><br> ![标签云](/images/word-cloud-1.png) | 按频率或其他指标调整大小显示词汇。 |
| [**数据表**](/dashboards/visualize/visualize-app/data-table) <br><br> ![数据表](/images/data-table-1.png) | 以表格形式显示原始或聚合数据。 |

## 一维可视化

一维可视化显示单个分桶数据字段，比较跨类别的值或显示比例。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**仪表可视化**](/dashboards/visualize/visualize-app/gauge) <br><br> ![仪表](/images/dashboards/gauge-1.png) | 在表盘上显示相对于定义范围或阈值的单个值。 |
| [**目标可视化**](/dashboards/visualize/visualize-app/goal) <br><br> *目标* | 在进度条上显示相对于目标的单个值。 |
| [**饼图**](/dashboards/visualize/visualize-app/pie-charts) <br><br> ![饼图](/images/pie-1.png) | 将比例数据显示为圆形的切片。用于部分与整体的比较。 |

## 多维可视化

多维可视化将一个或多个数据字段显示为另一个数据字段的函数。对数据进行分桶的聚合使用数值而非分类值。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**条形图**](/dashboards/visualize/visualize-app/bar-charts) <br><br> ![垂直条形图](/images/dashboards/bar-chart-1.png) | 以垂直或水平条形比较分类数据。用于跨类别排名或比较值。 |
| [**面积图**](/dashboards/visualize/area) <br><br> ![面积图](/images/dashboards/area-chart-1.png) | 将数据显示为折线与坐标轴之间的填充区域。用于显示随时间变化的量或比较堆叠类别。 |
| [**热力图**](/dashboards/visualize/visualize-app/heat-map) <br><br> ![热力图](/images/dashboards/heat-map-1.png) | 使用颜色强度表示两个分类维度上的值。 |
| [**折线图**](/dashboards/visualize/visualize-app/line-charts) <br><br> ![折线图](/images/line-1.png) | 绘制由线连接的数据点。用于可视化趋势和随时间的变化。 |

## 地图可视化

地图可视化根据地理区域或坐标绘制数据。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**坐标地图**](/dashboards/visualize/visualize-app/coordinate-maps) <br><br> *坐标地图* | 使用纬度和经度坐标在地图上绘制地理数据点。 |
| [**区域地图**](/dashboards/visualize/visualize-app/region-maps) <br><br> ![区域地图](/images/map-1.png) | 按聚合值为地理区域着色。支持自定义 GeoJSON 矢量地图。 |
| [**地图应用**](/dashboards/visualize/maps) <br><br> ![地图](/images/dashboards/coordinate-1.png) | 具有多种图层类型、工具提示、过滤器和标签的独立映射工具。 |

## 实用可视化

实用可视化不直接显示数据，但在仪表板上下文中支持其他可视化。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**Markdown 可视化**](/dashboards/visualize/visualize-app/markdown) <br><br> ![Markdown](/images/dashboards/markdown.png) | 在数据可视化旁边渲染 Markdown 文本以提供上下文和说明。 |
| [**控件**](/dashboards/visualize/visualize-app/controls) <br><br> ![控件](/images/dashboards/controls-1.png) | 向仪表板添加交互式过滤面板（下拉列表或范围滑块）。 |

## 其他工具

以下可视化工具使用专用界面，而不是标准的基于聚合的编辑器。

| 可视化类型 | 描述 |
| :--- | :--- |
| [**PPL 可视化**](/dashboards/visualize/visualize-app/ppl) <br><br> *PPL* | 通过直接输入 PPL 查询创建可视化。 |
| [**TSVB 可视化**](/dashboards/visualize/visualize-app/tsvb) <br><br> ![TSVB](/images/dashboards/TSVB-1.png) | 创建详细的时间序列可视化，支持面积图、折线图、指标、仪表图、Markdown 和数据表类型。 |
| [**Vega 可视化**](/dashboards/visualize/visualize-app/vega) <br><br> ![Vega](/images/dashboards/vega-1.png) | 使用 Vega 和 Vega-Lite 声明式语法创建自定义可视化。 |
| [**VisBuilder**](/dashboards/visualize/visbuilder) <br><br> ![VisBuilder](/images/dashboards/vis-builder-2.png) | 无需提前选择图表类型即可创建可视化的拖放工具。 |
| [**时间线可视化**](/dashboards/visualize/visualize-app/timeline) <br><br> ![时间线](/images/dashboards/timeline-1.png) | 使用基于文本的表达式语法创建时间序列可视化。 |
