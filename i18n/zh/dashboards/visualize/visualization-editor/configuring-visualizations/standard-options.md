---
layout: default
title: 标准选项
parent: 配置可视化
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 30
---

# 标准选项

标准选项控制可视化中数值的格式化方式。使用它们设置单位、自定义后缀、小数精度，以及对于有刻度的图表，设置最小和最大值。

## 支持的图表类型

下表列出了每种可视化类型支持的标准选项。

| 可视化类型 | 最小和最大 | 单位 | 单位后缀 | 小数位数 |
| --- | --- | --- | --- | --- |
| [面积图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/area-chart/) | 是 | 是 | 是 | 是 |
| [条形图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/bar-chart/) | 是 | 是 | 是 | 是 |
| [条形仪表图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/bar-gauge-chart/) | 是 | 是 | 是 | 是 |
| [仪表图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/gauge-chart/) | 是 | 是 | 是 | 是 |
| [热力图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/heatmap-chart/) | 否 | 是 | 是 | 是 |
| [直方图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/histogram-chart/) | 是 | 是 | 是 | 是 |
| [折线图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/line-chart/) | 是 | 是 | 是 | 是 |
| [指标图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/metric-chart/) | 否 | 是 | 是 | 是 |
| [饼图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/pie-chart/) | 否 | 是 | 是 | 是 |
| [散点图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/scatter-chart/) | 是 | 是 | 是 | 是 |
| [状态时间线]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/state-timeline-chart/) | 否 | 否 | 否 | 否 |
| [表格]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/table-chart/) | 否 | 否 | 否 | 否 |

## 选项

下表描述了可用的标准选项。

| 设置 | 描述 |
| --- | --- |
| **最小** | 值刻度的下限。对于笛卡尔图表，这设置值轴最小值。对于仪表图和条形仪表图，这设置刻度最小值。 |
| **最大** | 值刻度的上限。对于笛卡尔图表，这设置值轴最大值。对于仪表图和条形仪表图，这设置刻度最大值。 |
| **单位** | 与值一起显示的单位。某些单位（如货币符号）显示在值之前。其他单位显示在值之后或自动缩放值。 |
| **单位后缀** | 附加在单位或值之后的自定义文本，例如 `/sec`。使用此设置显示自定义单位或速率。 |
| **小数位数** | 要显示的小数位数。将此设置留空以使用自动精度。 |

## 单位

**单位**菜单分组了常见格式，如数字、百分比、货币、数据单位、时间单位、质量单位和长度单位。

对于支持缩放的单位组，所选单位充当输入单位，可视化将值转换为同一组中最易读的单位。例如，如果**单位**设置为 `bytes(B)`，值 `1000` 将显示为 `1 KB`。

某些单位仅更改显示的标签或符号。例如，货币单位可以在值之前显示符号，而百分比单位附加 `%`。

以下指标图显示的基础值为 `7911`，**单位**设置为 `bytes(B)`。

![指标图显示 7.91 KB，基础值为 7911，单位设置为字节]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/metric-chart-unit-byte.png)

## 单位后缀

使用**单位后缀**在格式化值后附加自定义文本。这对于速率或自定义单位很有用。

例如，要在指标图中显示字节速率，请将**单位**设置为 `bytes(B)` 并将**单位后缀**设置为 `/sec`。使用自动精度的**小数位数**，基础值 `14074` 总字节数显示为 `14.07 KB/sec`。

![指标图显示 14.07 KB/sec，基础值为 14074，单位设置为字节，单位后缀为 /sec]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/metric-chart-unit-byte-suffix.png)

## 小数位数

使用**小数位数**控制数字精度。例如，输入 `2` 显示两位小数。将此设置留空让可视化自动选择精度。

以下条形图的**单位**设置为 `bits(b)`，**小数位数**设置为 `1`。对于笛卡尔图表，单位格式化也适用于轴标签。

![单位设置为比特、小数位数设置为 1 的条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-unit-bit-decimal-1.png)

## 最小和最大

使用**最小**和**最大**定义显示的值范围。

对于笛卡尔图表，如面积图、条形图、直方图、折线图和散点图，**最小**和**最大**设置值轴范围。

以下条形图的**最小**设置为 `100`，**最大**设置为 `300`。条形基线从 `100` 开始，因此低于此范围的值被裁剪，值轴延伸到 `300`。

![最小设置为 100、最大设置为 300 的条形图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/bar-chart-min-100-max-300.png)

对于仪表图和条形仪表图，**最小**和**最大**定义刻度边界。阈值和填充范围在此范围内计算。留空时，可视化会自动计算范围。

下图显示了带有基础颜色和在 `1000`、`1100`、`1700`、`1800`、`1900` 和 `2100` 处的步进的阈值配置。

![带有基础颜色和在 1000、1100、1700、1800、1900 和 2100 处步进的阈值配置]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/standard-options-threshold-config.png){: width="40%" }

以下仪表图使用该阈值配置，值为 `2000`，**最小**设置为 `1200`，**最大**设置为 `2200`。仪表刻度使用此范围定位阈值段。

![显示值 2000、最小设置为 1200、最大设置为 2200 的仪表图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/gauge-min-1200-max-2200.png)
