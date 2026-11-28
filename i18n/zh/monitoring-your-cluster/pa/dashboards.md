---
layout: default
title: 创建 PerfTop 仪表板
parent: 性能分析器
nav_order: 2
redirect_from:
  - /monitoring-plugins/pa/dashboards/
---

# PerfTop 仪表板

你可以在 PerfTop 仪表板中查看从性能分析器派生的指标。PerfTop 仪表板是用于显示指标的命令行界面（CLI）。PerfTop 仪表板由三个主要元素组成：表格、折线图和条形图。使用 JSON，你可以定义一个行和列的网格，然后将元素放置在该网格中，每个元素可以跨越你指定的行数和列数。

开始构建自定义仪表板的最佳方式是复制并修改 `dashboards` 目录中的现有 JSON 文件之一。
{: .tip }

下图显示了一个示例仪表板。
![PerfTop 仪表板]({{site.url}}{{site.baseurl}}/images/perftop.jpg)

---

#### 目录
1. TOC
{:toc}

---


## 元素摘要

- 表格按维度显示指标。例如，如果你的指标是 `CPU_Utilization`，维度是 `ShardID`，PerfTop 表格会为每个节点上的每个分片显示一行。
- 条形图在集群级别聚合，除非你向仪表板添加 `nodeName`。请参阅[所有元素的选项](#所有元素)。
- 折线图为每个节点聚合。每条线代表一个节点。


## 定位元素

PerfTop 在网格中定位元素。例如，考虑这个 12 * 12 的网格。

![仪表板网格]({{site.url}}{{site.baseurl}}/images/perftop-grid.png)

网格的左上角代表第 0 行、第 0 列，因此三个框的起始位置是：

- 橙色：第 0 行，第 0 列
- 紫色：第 2 行，第 2 列
- 绿色：第 1 行，第 6 列

这些框跨越若干行和列。在这种情况下：

- 橙色：2 行，4 列
- 紫色：1 行，4 列
- 绿色：3 行，2 列

用 JSON 形式表示，我们有以下内容：

```json
{
  "gridOptions": {
    "rows": 12,
    "cols": 12
  },
  "graphs": {
    "tables": [{
        "options": {
          "gridPosition": {
            "row": 0,
            "col": 0,
            "rowSpan": 2,
            "colSpan": 4
          }
        }
      },
      {
        "options": {
          "gridPosition": {
            "row": 2,
            "col": 2,
            "rowSpan": 1,
            "colSpan": 4
          }
        }
      },
      {
        "options": {
          "gridPosition": {
            "row": 1,
            "col": 6,
            "rowSpan": 3,
            "colSpan": 2
          }
        }
      }
    ]
  }
}
```

但是，此时 JSON 只是定义了三个表格的大小和位置。要用数据填充元素，你需要指定查询。


## 添加查询

查询使用与 [REST API]({{site.url}}{{site.baseurl}}/monitoring-plugins/pa/api/) 相同的元素，只是用 JSON 形式：

```json
{
  "queryParams": {
    "metrics": "estimated,limitConfigured",
    "aggregates": "avg,avg",
    "dimensions": "type",
    "sortBy": "estimated"
  }
}
```

有关可用指标的详细信息，请参阅[指标参考]({{site.url}}{{site.baseurl}}/monitoring-plugins/pa/reference/)。


## 添加选项

选项包括标签、颜色和刷新间隔。不同的元素类型有不同的选项。

仪表板支持 16 种 ANSI 颜色：black、red、green、yellow、blue、magenta、cyan 和 white。对于这些颜色的"亮色"变体，使用数字 8--15。如果你的终端支持 256 色，你还可以使用十六进制代码（例如 `#6D40ED`）。
{: .note }


### 所有元素

选项 | 类型 | 描述
:--- | :--- | :---
`label` | String 或 integer | 框左上角的文本。
`labelColor` | String 或 integer | 标签的颜色。
`refreshInterval` | Integer | 调用性能分析器 API 获取新数据之间的毫秒数。最小值为 5000。
`dimensionFilters` | String array | 要为图表显示的维度值。例如，如果你查询 `metric=Net_Throughput&agg=sum&dim=Direction`，可能的维度值是 `in` 和 `out`，你可以定义 `dimensionFilters: ["in"]` 以仅显示 `in` 维度的指标数据
`nodeName` | String | 如果非空，让你可以将元素限制为单个节点。你可以在仪表板文件中直接指定节点名称，但更好的方法是在仪表板中使用 `"nodeName": "#nodeName"` 并在启动 PerfTop 时包含 `--nodename <node_name>` 参数。


### 表格

选项 | 类型 | 描述
:--- | :--- | :---
`bg` | String 或 integer | 背景颜色。
`fg` | String 或 integer | 文本颜色。
`selectedFg` | String 或 integer | 聚焦文本的文本颜色。
`selectedBg` | String 或 integer | 聚焦文本的背景颜色。
`columnSpacing` | Integer | 列之间的空间量（以字符为单位）。
`keys` | Boolean | 目前没有影响。


### 条形图

选项 | 类型 | 描述
:--- | :--- | :---
`barWidth` | Integer | 图表中每个条形的宽度（以字符为单位）。
`xOffset` | Integer | y 轴和图表中第一个条形之间的空间量（以字符为单位）。
`maxHeight` | Integer | 图表中每个条形的最大高度（以字符为单位）。


### 折线图

选项 | 类型 | 描述
:--- | :--- | :---
`showNthLabel` | Integer | 显示哪些 `xAxis` 标签。例如，`"showNthLabel": 2` 显示每隔一个标签。
`showLegend` | Boolean | 是否显示折线图的图例。
`legend.width` | Integer | 图表中图例的宽度（以字符为单位）。
`xAxis` | String array | x 轴的标签数组。例如，`["0:00", "0:10", "0:20", "0:30", "0:40", "0:50"]`。
`colors` | String array | 可选择的线条颜色数组。例如，`["magenta", "cyan"]`。如果你不提供此值，PerfTop 会为每条线选择随机颜色。
