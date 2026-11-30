---
layout: default
title: 散点图
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 55
---

# 可视化编辑器中的散点图

散点图可视化两个数值变量之间的关系。图表上的每个点代表数据集中的一个观测值，其位置由两个变量的值决定。您可以按分类字段拆分数据，以比较不同组在相同维度上的分布情况。

## 创建散点图

以下示例相互构建，从基本的双变量散点图开始逐步添加维度。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 基本散点图

从一个返回两个数值字段的查询开始：

```sql
source = opensearch_dashboards_sample_data_flights | fields AvgTicketPrice, DistanceMiles
```
{% include copy.html %}

运行此查询后，选择**散点图**作为图表类型。字段映射如下：

- **X 轴**显示 `AvgTicketPrice` 字段。
- **Y 轴**显示 `DistanceMiles` 字段。

结果是一个显示票价与飞行距离关系的散点图。每个点代表一次航班，如下图所示。

![显示平均航班价格与距离比较的基本散点图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/scatter/scatter-two-num-fields.png){: width="100%" }

### 使用阈值

要应用阈值，请在**散点图**部分启用**使用阈值颜色**。然后打开**阈值**部分并添加 `6000` 的阈值以突出显示长途航班，如下图所示。

![在 6000 处设置阈值以突出显示长途航班的散点图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/scatter/scatter-with-threshold.png){: width="100%" }

有关更多信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 添加颜色维度

添加分类字段将数据点拆分为颜色编码的组：

```sql
source = opensearch_dashboards_sample_data_flights | fields AvgTicketPrice, DistanceMiles, DestWeather
```
{% include copy.html %}

此查询返回两个数值字段：`AvgTicketPrice` 和 `DistanceMiles`。选择 `DestWeather` 作为**颜色**字段。

结果是一个将点拆分为颜色编码组的散点图——每种天气条件以不同颜色渲染，如下图所示。

![带有颜色编码天气类别的散点图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/scatter/scatter-two-numerical-one-cate-fields.png){: width="100%" }

### 添加大小维度

添加第三个数值字段来控制点的大小，创建气泡图：

```sql
source = opensearch_dashboards_sample_data_flights | fields AvgTicketPrice, DistanceMiles, DestWeather, FlightDelayMin
```
{% include copy.html %}

此查询返回三个数值字段：`AvgTicketPrice`、`DistanceMiles` 和 `FlightDelayMin`。选择 `DestWeather` 作为**颜色**字段并将 `FlightDelayMin` 映射到**大小**字段。

点现在大小不同——较大的气泡代表较长的延误。每种颜色仍然代表一种天气条件，使得可以识别某些天气类型是否与较高的价格和较长的延误相关，如下图所示。

![大小代表航班延误分钟数的散点图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/scatter/scatter-two-numerical-one-cate-fields-one-size.png){: width="100%" }

## 配置散点图

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 配置 | 字段 | 描述 |
| :---| :---| :---|
| **两个数值** | X 轴（数值），Y 轴（数值） | 选择两个数值字段以显示两个数值变量之间关系的数据点。 |
| **两个数值 + 一个分类** | X 轴（数值），Y 轴（数值），颜色（分类） | 选择两个数值字段和一个分类颜色字段以显示拆分为颜色编码组的数据点。 |
| **三个数值 + 一个分类** | X 轴（数值），Y 轴（数值），大小（数值），颜色（分类） | 选择三个数值字段和一个分类颜色字段以显示颜色指示类别且第三个数值字段控制点大小的数据点。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 散点图

使用以下设置自定义散点图的外观。

| 设置 | 描述 |
| :---| :---|
| **点大小** | 控制未映射大小字段时数据点的默认大小。 |
| **形状** | 控制每个数据点的形状。支持的值：**圆形**、**方形**、**菱形**、**十字**。 |
| **填充** | 启用时，数据点填充颜色。禁用时，仅渲染轮廓。 |
| **角度** | 控制每个数据点的显示角度（度）。支持 0-360 范围内的值。 |

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 标准选项

有关配置单位、单位后缀、小数精度以及最小和最大值的信息，请参阅[标准选项]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/standard-options/)。

### 坐标轴

X 轴和 Y 轴共享相同的配置选项。有关更多信息，请参阅[坐标轴]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#axes)。

### 图例

图例总结了图表中使用的视觉颜色编码。

| 设置 | 描述 |
| :---| :---|
| **显示图例** | 显示或隐藏图例。 |
| **位置** | 控制图例相对于图表的显示位置。支持的值：**左**、**右**、**上**、**下**。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
