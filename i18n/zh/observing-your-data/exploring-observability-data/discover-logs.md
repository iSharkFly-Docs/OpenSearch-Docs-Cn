---
layout: default
title: 日志
nav_order: 20
parent: 可观测性工作区应用程序
redirect_from:
  - /observability-plugin/discover-logs/
---

# 在 Discover 中分析日志
**3.5 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的**日志**页面是一个日志分析工具，允许您使用管道处理语言（PPL）探索和分析应用程序日志。在此页面上，您可以查询日志数据，从聚合结果创建可视化，并将这些可视化添加到仪表板。

**日志**页面提供以下功能：

- **基于 PPL 的查询**：使用 PPL 语法过滤、聚合和转换日志数据。
- **自动可视化**：当您使用聚合命令（如 `stats`）时，界面会自动切换到可视化视图。
- **多种可视化类型**：从各种可视化类型中进行选择。
- **仪表板集成**：将可视化直接保存到新的或现有的仪表板。
- **查询管理**：保存查询以供重用并访问最近的查询。

## 前提条件

在使用**日志**页面之前，请确保您已满足以下前提条件：

1. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   ```
   {% include copy.html %}

   更新配置文件后，重启 OpenSearch Dashboards 以使更改生效。

2. **创建可观测性工作区**：您必须在可观测性工作区中工作。**日志**页面仅在此工作区类型中可用。

   注意：工作区不兼容多租户。要启用工作区，您必须首先通过设置 `opensearch_security.multitenancy.enabled: false` 来禁用多租户。
   {: .note}

3. **配置日志数据集**：您必须至少配置一个日志数据集。有关详细说明，请参阅[数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/)。

## 访问日志页面

要访问**日志**页面：

1. 在 OpenSearch Dashboards 中导航到可观测性工作区。
2. 在左侧导航栏中，选择**日志**。

## 探索日志数据

**日志**页面如下图所示。

![Discover 日志界面]({{site.url}}{{site.baseurl}}/images/discover-logs/discover-logs-interface.png)

它由以下组件组成：

- **PPL 编辑器**：页面顶部的查询栏，您可以在其中编写 PPL 查询。 
- **数据集选择器**：从页面顶部的下拉列表中选择要探索的日志数据集。
- **最近查询**：在页面顶部访问之前运行的查询。
- **已保存查询**：在页面顶部访问您已保存以供重用的查询。
- **字段**：位于左侧的**字段**面板显示可用字段，分为**已选择**字段和**查询**字段部分。
- **日志计数**：**日志计数**直方图显示日志条目随时间的分布。使用**间隔**选择器调整时间桶大小。
- **结果区域**：显示查询结果，有两个选项卡：
  - **日志**：以表格格式显示单个日志条目。
  - **可视化**：当使用 `stats` 命令时，将聚合数据显示为图表。
- **时间范围选择器**：位于右上角，允许您设置查询的时间范围。

## 使用 PPL 查询日志

您可以使用 PPL 查询日志数据。PPL 允许您使用管道字符（`|`）链接命令来过滤、转换和聚合数据。

### 基本查询

要从您的数据集检索所有日志，请通过输入查询并选择**刷新**来运行不带任何过滤器的查询。结果显示在**日志**选项卡中，显示单个日志条目。

### 使用 WHERE 子句过滤

使用 `WHERE` 子句根据字段值过滤日志：

```sql
| WHERE `resource.attributes.service.name` = 'frontend-proxy'
```
{% include copy.html %}

您可以通过提供多个 `WHERE` 子句来组合多个条件：

```sql
| WHERE `resource.attributes.service.name` = 'frontend-proxy'
| WHERE `attributes.url.path` in ("/api/cart","/api/checkout")
```
{% include copy.html %}

### 管理查询

**日志**页面提供工具来帮助您有效地组织和重用 PPL 查询。

- **最近查询**：选择**最近查询**以查看和重新运行之前执行的查询。
- **已保存查询**：选择**已保存查询**以访问您已保存的查询。要保存当前查询，请选择**操作** > **保存查询**。

## 从日志创建可视化

当您使用 `stats` 命令聚合数据时，**日志**页面会自动切换到**可视化**选项卡以将结果显示为图表。

### 使用 stats 命令

`stats` 命令根据指定的字段聚合数据。例如，要按 URL 路径分组的每分钟日志计数，请使用以下查询：

```sql
| WHERE `resource.attributes.service.name` = 'frontend-proxy'
| WHERE `attributes.url.path` in ("/api/cart","/api/checkout")
| STATS count() by span(time, 1m), `attributes.url.path`
```
{% include copy.html %}

运行此查询时，界面会自动切换到**可视化**选项卡并显示图表，如下图所示。

![日志中的可视化]({{site.url}}{{site.baseurl}}/images/discover-logs/discover-logs-visualization.png)

### 可视化类型

要更改可视化类型，请转到**设置** > **可视化类型**并选择可用选项之一，如下图所示。

![可视化类型选项]({{site.url}}{{site.baseurl}}/images/discover-logs/discover-logs-viz-types.png)

以下可视化类型可用。

| 类型 | 描述 |
|:-----|:------------|
| **折线图** | 将数据显示为连接的点；非常适合显示随时间的趋势。 |
| **面积图** | 类似于折线图，但线下方的区域被填充。 |
| **柱状图** | 将数据显示为垂直或水平条形图，用于比较类别。 |
| **指标** | 将单个聚合值显示为大数字。|
| **状态时间线** | 在水平时间线上显示状态变化。 |
| **热图** | 使用颜色强度在矩阵格式中表示值。 |
| **条形仪表** | 将值显示为具有可配置阈值的水平条。 |
| **饼图** | 将比例显示为圆形图表的切片。 |

### 可视化设置

要自定义您的可视化，请更新**设置**面板中的选项，如下图所示。

![切换轴的柱状图]({{site.url}}{{site.baseurl}}/images/discover-logs/discover-logs-switch-axes.png)

您可以更新以下选项：

- **字段**：配置要在 **X 轴**、**Y 轴**和**颜色**上显示的字段（用于按不同值对数据系列进行分组）。对于柱状图，您可以在字段部分切换**切换轴**以将图表方向从垂直更改为水平（交换 X 和 Y 轴）。
- **条形/桶**：对于柱状图，配置条形大小（**自动**或**手动**）和桶设置（**类型**和**间隔**）。
- **阈值**：使用自定义颜色定义值阈值。
- **轴**：配置轴标签、比例和格式。
- **图例**：控制图例可见性和位置。

## 将可视化添加到仪表板

您可以使用以下步骤将可视化直接保存到仪表板以进行持续监控：

1. 创建可视化后，在结果区域中选择**添加到仪表板**。

2. 在**保存并添加到仪表板**对话框中，选择以下选项之一：
   - **保存到现有仪表板**：从下拉列表中选择现有仪表板。
   - **保存到新仪表板**：输入新仪表板的名称。

3. 在**保存搜索**字段中输入已保存搜索的名称。

4. 选择**添加**以将可视化保存到仪表板。

## 相关文档

- [数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/) -- 创建和管理日志数据集。
- [PPL]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) -- 学习 PPL 查询语法。
- [关联]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/correlations/) -- 链接日志和追踪数据集。