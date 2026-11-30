---
layout: default
title: 状态时间线
parent: 可视化类型
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 60
---

# 可视化编辑器中的状态时间线

状态时间线显示一系列代表状态随时间变化的水平条形。每个条形（称为状态区域）代表特定状态，其长度表示该状态的持续时间。

## 创建状态时间线

以下示例相互构建，从基本时间线开始逐步增加复杂性。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/#prerequisites)。

### 单类别状态时间线

从一个返回时间字段和状态字段的查询开始：

```sql
source = opensearch_dashboards_sample_data_logs | fields timestamp, response
```
{% include copy.html %}

运行此查询后，选择**状态时间线**作为图表类型。字段映射如下：

- **X 轴**显示 `timestamp` 字段。
- **颜色**显示 `response` 字段。

结果是一行彩色段，每个段代表记录特定响应状态码的时间段，如下图所示。

![显示请求随时间变化的基本状态时间线]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/state-timeline-single-cate-field.png){: width="100%" }

### 应用值映射

使用值映射为特定状态值分配自定义标签和颜色。例如，将 HTTP 响应码分类为有意义的组：

1. 在**值映射**部分，选择**编辑值映射**。
1. 选择**添加新映射**并选择**值**作为映射类型。
1. 在**值**字段中输入 `200`。在**显示文本**字段中输入 `成功`。选择绿色。
1. 对 `404` 重复，标签为 `错误`，颜色为橙色。
1. 对 `503` 重复，标签为 `错误`，颜色为红色，如下图所示，然后选择**保存**。

或者，选择**范围**作为映射类型以将连续值分组到区间中。例如，将 [400, 600) 范围内的所有状态码映射为红色显示"错误"。

![值映射选项]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/value-mapping-for-reponse.png){: width="400" }

时间线现在为每个数据值显示用户配置的标签，并使用一致的颜色——绿色表示成功响应，红色表示错误，如下图所示。

![应用值映射的状态时间线]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/state-timeline-value-mapping.png){: width="100%" }

### 处理数据间隙

在状态时间线中，每个数据点的 `timestamp` 作为状态区域的开始时间，下一个数据点的 `timestamp` 标记其结束。当数据有间隙（时间戳之间缺少数据点）时，使用**断开值**或**连接空值**设置来控制这些间隙的可视化方式。

您一次只能应用**断开值**和**连接空值**中的一个。
{: .note}

以下示例显示设置**断开值**阈值的效果：

![带有断开阈值设置的状态时间线]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/disconnect-threshold.gif){: width="100%" }

### 多类别状态时间线

添加分类分组字段以显示多行状态时间线：

```sql
source = opensearch_dashboards_sample_data_logs | fields timestamp, request, response
```
{% include copy.html %}

运行此查询后，选择**状态时间线**作为图表类型。字段映射如下：

- **X 轴**显示 `timestamp` 字段。
- **Y 轴**显示 `request` 字段。
- **颜色**字段显示 `response` 字段。

结果显示每个请求路径随时间的响应状态，便于识别哪些端点经常出现不稳定，如下图所示。

![按请求分组的状态时间线]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/state-timeline/state-timeline-grouped.png){: width="100%" }

## 配置状态时间线

您可以在配置面板中配置以下设置。

### 字段

在**字段**部分，配置每个轴上显示的字段。

| 字段 | 描述 |
| --- | --- |
| **X 轴** | 选择日期字段作为水平轴。每个数据点的时间戳作为状态区域的开始时间。 |
| **Y 轴** | 选择分类字段将状态时间线分组为单独的行。每个唯一值渲染为自己的行。对于单类别时间线是可选的。 |
| **颜色** | 选择分类或数值字段来定义每个时间点的状态。分类字段表示离散状态（如 `running`、`stopped` 或 `degraded`）。当每个值对应不同状态时，数值字段可以表示状态（例如 HTTP 状态码 200、404、503）。对于连续数值，使用[值映射](#value-mappings)将范围定义为命名状态。 |

### 拆分

在**拆分方式**下拉列表中，选择一个字段按值将图表拆分为单独的元素。有关更多信息，请参阅[拆分]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#split)。

### 值映射

值映射用自定义标签和颜色替换原始数据值。可用以下映射类型。

**值映射**：将特定值（数值或分类）映射到自定义显示文本和颜色。例如，将 HTTP 状态码 `200` 映射为绿色显示"成功"，将 `503` 映射为红色显示"错误"。

**范围映射**：将数值范围映射到自定义显示文本和颜色。例如，将 [0, 300) 范围映射为显示"低"，将 [300, 800) 映射为显示"中"。

每个映射条目具有以下选项。

| 设置 | 描述 |
| --- | --- |
| **值/范围** | 要匹配的目标值或数值范围。对于值映射，输入特定值。对于范围映射，定义开始和结束值（包含开始，不包含结束）。 |
| **显示文本** | 代替原始值显示的标签。如果留空，则显示原始值。 |
| **颜色** | 映射值的自定义颜色。如果未定义，则自动分配颜色。 |

有关完整示例，请参阅[应用值映射](#applying-value-mappings)。

### 阈值

有关配置阈值的信息，请参阅[阈值]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/thresholds/)。

### 坐标轴

X 轴和 Y 轴共享相同的配置选项。有关更多信息，请参阅[坐标轴]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/#axes)。

### 状态时间线

使用以下设置自定义状态时间线的外观和行为。

| 设置 | 描述 |
| --- | --- |
| **使用阈值颜色** | 启用时，状态区域颜色由阈值范围而不是默认或映射颜色决定。 |
| **显示显示文本** | 启用且配置了带显示文本的值映射时，映射的文本显示在每个状态区域内。禁用时，不显示文本。 |
| **行高** | 控制每个状态条的高度。值 0 产生最小条宽，1 产生最大条宽。 |
| **断开值** | 控制当间隙超过指定持续时间时是否视觉断开状态区域。**从不**保持所有区域连接。**阈值**在数据点之间的间隙超过配置的阈值时断开区域。 |
| **阈值（断开）** | 设置断开值的持续时间阈值。如果连续数据点之间的间隙超过此阈值，条形将渲染为单独的断开区域。指定为持续时间（例如 `1h` 或 `30m`）。 |
| **连接空值** | 控制空值（数据中的间隙）在图表上的显示方式。**从不**使间隙可见。**阈值**仅在间隙在配置的阈值内时连接。 |
| **阈值（连接）** | 设置连接空值的持续时间阈值。如果数据点之间的间隙在此阈值内，则连接点，弥合间隙。指定为持续时间（例如 `1h` 或 `30m`）。 |

### 图例

图例总结了图表中使用的视觉颜色编码。

| 设置 | 描述 |
| --- | --- |
| **显示图例** | 显示或隐藏图例。 |
| **位置** | 控制图例相对于图表的显示位置。支持的值：**左**、**右**、**上**、**下**。 |

### 工具提示

切换**显示工具提示**选择器以启用或禁用工具提示。
