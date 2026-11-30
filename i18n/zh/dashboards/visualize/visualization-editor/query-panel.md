---
layout: default
title: 查询面板
parent: 使用查询创建可视化
grand_parent: 构建数据可视化
nav_order: 91
---

# 查询面板

使用查询面板选择查询语言和数据集、编写或构建查询并运行它以生成可视化数据。

查询面板支持管道处理语言（PPL）、Prometheus 查询语言（PromQL）以及启用后的 SQL。要启用 SQL，请将以下设置添加到您的 `opensearch_dashboards.yml` 文件中：

```yaml
explore.sqlSupport.enabled: true
```
{% include copy.html %}

当为所选数据集启用提示模式时，AI 查询生成可用。

## 查询面板控件

查询面板包括以下控件。

| 控件 | 描述 |
| --- | --- |
| **语言切换** | 在 PPL、PromQL、SQL 和 AI（如果可用）之间切换编辑器。 |
| **数据集选择器** | 选择编辑器查询的数据集或数据源。可用数据集取决于所选语言。 |
| **已保存查询** | 保存当前查询或加载先前保存的查询。 |
| **查询编辑器** | 提供文本编辑器，或在选择 PromQL 时提供 PromQL 编辑器或构建器。 |

下图显示了带有语言切换、数据集选择器、已保存查询菜单和查询编辑器的查询面板。

![显示语言切换、数据集选择器、已保存查询菜单和查询编辑器的查询面板]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/query-panel.png){: width="100%" }

## 选择查询语言

使用语言切换选择查询语言。所选语言决定可用的数据集和显示的编辑器功能。

| 语言 | 描述 |
| --- | --- |
| **PPL** | 使用管道处理语言查询 OpenSearch 数据集。 |
| **PromQL** | 查询 Prometheus 数据源并显示 PromQL 多查询编辑器。 |
| **SQL** | 使用 SQL 查询 OpenSearch 数据集。此选项仅在 `explore.sqlSupport.enabled` 设置为 `true` 时显示。 |
| **AI** | 从自然语言提示生成查询。此选项仅在提示模式可用时显示。 |

## 选择数据集

使用数据集选择器选择可视化编辑器查询的数据。数据集可用性取决于所选查询语言：

- **PPL** 和 **SQL** 使用 OpenSearch 数据集，如索引和索引模式。
- **PromQL** 使用 Prometheus 数据集。

## 编写 PPL 查询

选择数据集后，您可以编写 PPL 查询。可视化编辑器使用所选数据集作为查询源。

例如，如果选择了 `opensearch_dashboards_sample_data_logs`，您可以输入以下查询：

```sql
| stats count() by response
```
{% include copy.html %}

您也可以显式包含源：

```sql
source = opensearch_dashboards_sample_data_logs | stats count() by response
```
{% include copy.html %}

## 编写 PromQL 查询

当选择 **PromQL** 时，编辑器显示多查询编辑器。每个查询行可以在**构建器**模式或**代码**模式下编写。

下图显示了 PromQL 多查询编辑器。

![一个查询行处于构建器模式的 PromQL 多查询编辑器]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/promql-panel.png)

使用**构建器**模式从指标名称、标签过滤器和操作构建 PromQL 查询。使用**代码**模式直接编写 PromQL。某些代码查询无法在**构建器**模式中表示，因此对于复杂查询可能无法切换回**构建器**模式。

以下示例使用**构建器**模式编写 PromQL 查询：

```prometheus
sum(rate(go_gc_heap_allocs_bytes_total[50060s]))
```
{% include copy.html %}

下图显示了在**构建器**模式中从 `sum` 聚合、带有 `50060s` 窗口的 `rate` 函数和 `go_gc_heap_allocs_bytes_total` 指标构建的相同查询。

![在构建器模式中从 sum 聚合、rate 函数和指标名称构建的 PromQL 查询，生成的查询显示在控件下方]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/promql-builder-case.png){: width="100%" }

您可以按以下方式管理 PromQL 查询行：

- 选择**添加查询**以添加另一个 PromQL 查询行。
- 选择删除图标以删除查询行。
- 拖动查询行以重新排序。
- 选择**更新**以运行查询。在**代码**模式下，您也可以按 Command+Enter（macOS）或 Ctrl+Enter（Windows 和 Linux）。

## PromQL 查询选项

PromQL 为每个查询行提供单独的选项，并为所有行提供共享选项。要配置单个查询行的选项，请选择行末尾的齿轮图标。要配置所有行共享的选项，请选择**查询选项**。

下图显示了 PromQL 查询行的单独查询选项。

![PromQL 查询行的单独查询选项，包括系列名称和最小步长，以及估计的步长和速率窗口]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/per-query-option.png){: width="100%" }

### 系列名称

使用**系列名称**自定义显示的系列名称。您可以使用双大括号引用指标标签。

例如，输入 {% raw %}`{{job}}`{% endraw %} 以按其 job 标签命名每个系列，或输入 {% raw %}`{{job}}-{{instance}}`{% endraw %} 以组合多个标签。

以下条形图将**系列名称**设置为 {% raw %}`{{operation}}`{% endraw %}，因此图例按其 operation 标签命名每个系列，`Read` 和 `Write`。

![图例按其 operation 标签命名每个系列 Read 和 Write 的条形图，系列名称选项在查询行中设置]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/series-name-operation.png)

### 最小步长

使用**最小步长**设置 PromQL 查询步长的下限。输入带单位的持续时间，如 `15s`、`1m` 或 `2h`。将此值与您的 Prometheus 抓取间隔匹配。选项面板显示生成的步长（`$__interval`）和速率窗口（`$__rate_interval`）作为估计值；运行查询以确认值。

### 最大数据点数

使用**最大数据点数**设置每个系列返回的最大点数。此选项由所有 PromQL 查询行共享。将此设置留空以使用自动值。

下图显示了共享**查询选项**面板中的**最大数据点数**，自动值为 `1440`。

![共享查询选项面板中最大数据点数设置为自动值 1440]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/max-point.png)

## 保存和重用查询

要保存查询以供重用，请选择**已保存查询** > **保存查询**。要加载已保存的查询，请选择**已保存查询** > **打开查询**，然后选择要加载的查询。

下图显示了带有**保存查询**和**打开查询**选项的**已保存查询**菜单。

![展开的已保存查询菜单，显示保存查询和打开查询选项]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/query-panel/open-saved-query.png){: width="60%" }
