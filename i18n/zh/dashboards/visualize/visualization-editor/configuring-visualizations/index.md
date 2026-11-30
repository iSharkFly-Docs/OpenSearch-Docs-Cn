---
layout: default
title: 配置可视化
parent: 使用查询创建可视化
grand_parent: 构建数据可视化
nav_order: 90
has_children: true
has_toc: false
redirect_from:
  - /dashboards/visualize/visualization-editor/configuring-visualizations/
---

# 在可视化编辑器中配置可视化

可视化编辑器提供适用于多种可视化类型的共享配置选项。每个可视化类型页面都记录了其特定选项。以下配置在大多数可视化中是通用的。

## 字段

**字段**面板将查询结果列映射到图表轴。选择用于 X 轴、Y 轴以及颜色或大小等可选维度的字段。可用的字段映射取决于图表类型。

## 拆分

当您的数据具有的维度超过单个图表可以显示的维度时，请使用**拆分**选项。例如，如果您的查询返回三个维度，但折线图只能显示两个（X 轴和 Y 轴），请使用拆分沿第三个维度拆分数据以创建多个图表。每个生成的图表显示相同的轴，但过滤到拆分字段的不同值。

要创建拆分可视化，请按照以下步骤操作：

1. 在仪表板中，选择**新建** > **添加可视化**。
1. 选择 `opensearch_dashboards_sample_data_logs` 作为数据集。
1. 在查询编辑器中，输入以下查询并选择**更新**：

   ```sql
   | stats count() by span(`@timestamp`, 1h), extension, `machine.os`
   ```
   {% include copy.html %}

1. 在时间过滤器中，选择**最近 15 天**。
1. 将**可视化类型**设置为**折线**。
1. 在**字段**中，配置以下设置：
   - **X 轴**：选择 `span(@timestamp,1h)`。
   - **Y 轴**：选择 `count()`。
1. 在**拆分**中，配置以下设置：
   - **拆分方式**：选择 `machine.os`。
   - 将**显示标签**切换为开启。

可视化为每个 `machine.os` 值（例如 `win xp`、`osx`、`win 7`、`win 8`、`ios`）显示单独的折线图，每个都显示随时间变化的事件数量，如下图所示。

![显示每个 machine.os 值单独折线图的拆分可视化]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/split-example.png)

## 坐标轴

X 轴和 Y 轴共享相同的配置选项。每个轴都可以独立自定义。

| 设置 | 描述 |
| --- | --- |
| **显示轴** | 显示或隐藏轴。 |
| **标题** | 轴的自定义标签。 |
| **位置** | 控制轴相对于图表的位置。支持的值：X 轴：**上**、**下**。Y 轴：**左**、**右**。 |
| **显示网格线** | 启用时，显示从轴延伸到图表区域的网格线。 |
| **显示标签** | 启用时，沿轴显示类别标签。 |
| **对齐** | 控制轴标签的旋转：**水平**（0°）、**垂直**（90°）或**倾斜**（45°）。 |
| **截断后** | 设置轴标签截断前的最大字符长度。 |

坐标轴在面积图、条形图、热力图、直方图、折线图、散点图和状态时间线图中可用。

## 工具提示

**工具提示**面板控制将鼠标悬停在数据点上时显示的信息。选项包括显示所有系列值或仅显示悬停的系列。

工具提示在面积图、条形图、条形仪表图、热力图、直方图、折线图、饼图、散点图和状态时间线图中可用。

## 图例

**图例**面板控制图表图例的显示和位置。选项包括显示或隐藏图例以及选择其位置（上、下、左或右）。

图例在热力图、饼图、散点图和状态时间线图中可用。

## 标准选项

标准选项控制可视化中数值的格式化方式。有关详细信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

## 值选项

值选项控制单值可视化中值的计算和显示方式。

| 设置 | 描述 |
| --- | --- |
| **计算** | 用于将系列简化为单个值的函数（例如最后、平均、最大、最小）。有关详细信息，请参阅[值计算]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/value-calculations/)。 |
| **显示** | 控制是显示计算值、值名称还是两者。 |

值选项在条形仪表图、仪表图和指标图中可用。

## 阈值

阈值定义颜色编码的边界，指示值何时超过重要限制。有关详细信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

## 值计算

值计算确定如何将一系列值简化为单个数字进行显示（例如最后、平均、求和、最小、最大）。有关详细信息，请参阅[值计算]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/value-calculations/)。
