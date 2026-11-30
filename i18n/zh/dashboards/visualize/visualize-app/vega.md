---
layout: default
title: Vega 可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 180
redirect_from:
  - /dashboards/visualize/vega/
---

# Vega 可视化

[Vega](https://vega.github.io/vega/) 和 [Vega-Lite](https://vega.github.io/vega-lite/) 是开源的声明式语言可视化工具，您可以使用 OpenSearch 数据和 [Vega 数据](https://vega.github.io/vega/docs/data/)创建自定义数据可视化。这些工具非常适合熟悉直接编写 OpenSearch 查询的高级用户。您可以在 Vega 规范中内联定义数据源。

## 何时使用 Vega 可视化

当您需要标准 OpenSearch 可视化类型中不可用的可视化类型或分析功能时，使用 Vega 可视化，包括高级统计分析、自定义交互行为和专业分析技术。

## 启用 Vega 可视化

Vega 可视化默认启用。以 JSON 或 [Hjson](https://hjson.github.io/) 格式编写您的 [Vega 规范](https://vega.github.io/vega/docs/specification/)。您可以在规范中指定一个或多个 OpenSearch 查询。

要禁用 Vega 可视化，请在 `opensearch_dashboards.yml` 文件中将 `vis_type_vega.enabled` 设置为 `false`。

## 创建 Vega 可视化

本页面上的示例使用**示例电子商务数据**数据集。要了解添加示例数据集，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。
{: .note}

以下示例创建一个网络图，可视化示例电子商务数据集中产品制造商之间的关系。它使用 [`adjacency_matrix` 聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/adjacency-matrix/)来确定来自不同制造商的产品在同一订单中一起出现的频率。

要为此聚合创建 Vega 可视化，请按照以下步骤操作：

1. 从左侧菜单中，选择**可视化**。
2. 选择**创建可视化**，然后选择 **Vega**。
3. 用以下内容替换默认规范，然后选择**更新**：

```json
{
  "$schema": "https://vega.github.io/schema/vega/v5.json",
  "description": "来自邻接矩阵聚合的网络图",
  "autosize": "none",
  "width": 500,
  "height": 400,
  "padding": 50,

  "data": [
    {
      "name": "raw",
      "url": {
        "index": "opensearch_dashboards_sample_data_ecommerce",
        "body": {
          "size": 0,
          "aggs": {
            "interactions": {
              "adjacency_matrix": {
                "filters": {
                  "Low Tide Media": {"match": {"manufacturer.keyword": "Low Tide Media"}},
                  "Elitelligence": {"match": {"manufacturer.keyword": "Elitelligence"}},
                  "Oceanavigations": {"match": {"manufacturer.keyword": "Oceanavigations"}}
                }
              }
            }
          }
        }
      },
      "format": {"property": "aggregations.interactions.buckets"}
    },
    {
      "name": "nodes",
      "source": "raw",
      "transform": [
        {"type": "filter", "expr": "indexof(datum.key, '&') === -1"},
        {"type": "window", "ops": ["row_number"], "as": ["index"]},
        {"type": "formula", "as": "x", "expr": "250 + 150 * cos(2 * PI * (datum.index - 1) / 3)"},
        {"type": "formula", "as": "y", "expr": "200 + 150 * sin(2 * PI * (datum.index - 1) / 3)"}
      ]
    },
    {
      "name": "edges",
      "source": "raw",
      "transform": [
        {"type": "filter", "expr": "indexof(datum.key, '&') !== -1"},
        {"type": "formula", "as": "source", "expr": "split(datum.key, '&')[0]"},
        {"type": "formula", "as": "target", "expr": "split(datum.key, '&')[1]"},
        {"type": "lookup", "from": "nodes", "key": "key", "fields": ["source"], "as": ["sourceNode"]},
        {"type": "lookup", "from": "nodes", "key": "key", "fields": ["target"], "as": ["targetNode"]}
      ]
    }
  ],

  "scales": [
    {
      "name": "nodeSize",
      "type": "linear",
      "domain": {"data": "nodes", "field": "doc_count"},
      "range": [400, 2000]
    },
    {
      "name": "linkWidth",
      "type": "linear",
      "domain": {"data": "edges", "field": "doc_count"},
      "range": [2, 8]
    }
  ],

  "marks": [
    {
      "type": "rule",
      "from": {"data": "edges"},
      "encode": {
        "enter": {
          "x": {"field": "sourceNode.x"},
          "y": {"field": "sourceNode.y"},
          "x2": {"field": "targetNode.x"},
          "y2": {"field": "targetNode.y"},
          "stroke": {"value": "#888"},
          "strokeWidth": {"scale": "linkWidth", "field": "doc_count"},
          "strokeOpacity": {"value": 0.6}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "edges"},
      "encode": {
        "enter": {
          "x": {"signal": "(datum.sourceNode.x + datum.targetNode.x) / 2"},
          "y": {"signal": "(datum.sourceNode.y + datum.targetNode.y) / 2"},
          "text": {"signal": "datum.doc_count"},
          "align": {"value": "center"},
          "baseline": {"value": "middle"},
          "fontSize": {"value": 11},
          "fill": {"value": "#555"}
        }
      }
    },
    {
      "type": "symbol",
      "from": {"data": "nodes"},
      "encode": {
        "enter": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "size": {"scale": "nodeSize", "field": "doc_count"},
          "fill": {"value": "#4C78A8"},
          "stroke": {"value": "#fff"},
          "strokeWidth": {"value": 2},
          "tooltip": {"signal": "datum.key + ': ' + datum.doc_count + ' docs'"}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "nodes"},
      "encode": {
        "enter": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "dy": {"value": -30},
          "text": {"field": "key"},
          "align": {"value": "center"},
          "fontSize": {"value": 12},
          "fontWeight": {"value": "bold"}
        }
      }
    }
  ]
}
```
{% include copy.html %}

下图显示了生成的网络图。节点大小代表每个制造商的文档计数，边缘粗细代表包含两个制造商产品的订单数量。

![OpenSearch Dashboards 中的邻接矩阵网络图可视化]({{site.url}}{{site.baseurl}}/images/dashboards/adjacency-graph.png)

## 从多个数据源创建 Vega 可视化
2.13 版本引入
{: .label .label-purple }

在继续之前，请确保在 `config/opensearch_dashboards.yaml` 文件中启用了以下配置设置。有关配置详细信息，请参阅 `vis_type_vega` [`README`](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/src/plugins/vis_type_vega/README.md)。

```
data_source.enabled: true
vis_type_vega.enabled: true
```

在 OpenSearch Dashboards 中配置[多个数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)后，您可以使用 Vega 查询这些数据源。以下 GIF 显示了在 OpenSearch Dashboards 中创建 Vega 可视化的过程。

![在 OpenSearch Dashboards 中创建 Vega 可视化的过程]({{site.url}}{{site.baseurl}}/images/dashboards/configure-vega.gif)

### 步骤 1：设置和连接数据源

打开 OpenSearch Dashboards 并按照以下步骤操作：

1. 从左侧菜单中选择 **Dashboards 管理**。
2. 选择**数据源**，然后选择**创建数据源**按钮。
3. 在**创建数据源**页面上，输入连接详细信息和端点 URL，如以下 GIF 所示。
4. 在**主页**上，选择**添加示例数据**。在**数据源**下，选择您新创建的数据源，然后为**示例 Web 日志**数据集选择**添加数据按钮**。

以下 GIF 显示了设置和连接数据源所需的步骤。

![在 OpenSearch Dashboards 中设置和连接数据源]({{site.url}}{{site.baseurl}}/images/dashboards/Add_datasource.gif)

### 步骤 2：创建可视化

1. 从左侧菜单中，选择**可视化**。
2. 在**可视化**页面上，选择**创建可视化**，然后在弹出窗口中选择 **Vega**。

### 步骤 3：添加 Vega 规范

默认情况下，查询使用来自本地集群的数据。您可以为 Vega 规范中的每个 OpenSearch 查询分配单独的 `data_source_name` 值。这允许您在单个可视化中查询不同数据源上的多个索引。

1. 验证您创建的数据源是否在 `data_source_name` 下指定。或者，在您的 Vega 规范中，在 `url` 属性下添加 `data_source_name` 字段以按名称定位特定数据源。
2. 复制以下 Vega 规范，然后选择右下角的**更新**按钮。可视化应该会出现。

```json
{
  $schema: https://vega.github.io/schema/vega-lite/v5.json
  data: {
    url: {
      %context%: true
      %timefield%: @timestamp
      index: opensearch_dashboards_sample_data_logs
      data_source_name: YOUR_DATA_SOURCE_TITLE
      body: {
        aggs: {
          1: {
            date_histogram: {
              field: @timestamp
              fixed_interval: 3h
              time_zone: America/Los_Angeles
              min_doc_count: 1
            }
            aggs: {
              2: {
                avg: {
                  field: bytes
                }
              }
            }
          }
        }
        size: 0
      }
    }
    format: {
      property: aggregations.1.buckets
    }
  }
  transform: [
    {
      calculate: datum.key
      as: timestamp
    }
    {
      calculate: datum[2].value
      as: bytes
    }
  ]
  layer: [
    {
      mark: {
        type: line
      }
    }
    {
      mark: {
        type: circle
        tooltip: true
      }
    }
  ]
  encoding: {
    x: {
      field: timestamp
      type: temporal
      axis: {
        title: @timestamp
      }
    }
    y: {
      field: bytes
      type: quantitative
      axis: {
        title: 平均字节数
      }
    }
    color: {
      datum: 平均字节数
      type: nominal
    }
  }
}
```
{% include copy.html %}

## 使用 PromQL 查询 Prometheus 数据
3.10 版本引入
{: .label .label-purple }

您可以使用 Vega 或 Vega-Lite 规范通过 [Prometheus 查询语言（PromQL）](https://prometheus.io/docs/prometheus/latest/querying/basics/)查询 Prometheus 数据连接。OpenSearch Dashboards 在服务器上运行查询并将结果作为内联 `values` 插入规范中，因此浏览器不会进行外部 HTTP 调用。

在继续之前，请确保您已在 OpenSearch Dashboards 中配置了 Prometheus 数据连接。有关更多信息，请参阅[将 Prometheus 连接到 OpenSearch]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)。
{: .note}

### 规范字段

添加 `data.url` 对象并将 `%type%` 设置为 `prometheus`。`data.url` 对象支持以下字段。

| 字段 | 必需 | 描述 |
|-------|----------|-------------|
| `%type%` | 是 | 必须设置为 `prometheus`。 |
| `%datasource%` | 是 | 在 OpenSearch Dashboards 中配置的 Prometheus 数据连接的名称。 |
| `%context%` | 是 | 必须设置为 `true`。将仪表板时间范围应用于 PromQL 查询。 |
| `body.query` | 是 | 要评估的 PromQL 表达式，例如 `rate(http_requests_total[5m])`。要在一个请求中运行多个表达式，请用分号（`;`）分隔它们。 |
| `%maxdatapoints%` | 否 | 每个系列的最大数据点数。OpenSearch Dashboards 计算一个步长间隔，使每个系列保持在此限制内。使用此字段使图表在长时间范围内保持响应。 |
| `%step%` | 否 | 步长间隔，以秒为单位，例如 `60`。当两者都提供时，优先于 `%maxdatapoints%`。 |

### 响应字段

OpenSearch Dashboards 为每个数据点返回一条记录。每条记录包含以下字段，您可以在 Vega 编码中引用这些字段。

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `Time` | 数字 | 数据点的时间戳，自 Unix 纪元以来的毫秒数。 |
| `Series` | 字符串 | 时间序列的完整标签集，格式为 Prometheus 指标字符串，例如 `up{job="node"}`。当 `body.query` 包含多个表达式时，每个 `Series` 值以标识其表达式的字母开头。例如，第一个表达式的 `Series` 值为 `A: up{job="node"}`。 |
| `Labels` | 对象 | 系列的各个标签作为键值对，例如 `{"job": "node", "instance": "localhost:9100"}`。 |
| `Value` | 数字 | 此时间戳处的样本值。 |

### 示例

以下 Vega-Lite 规范创建一个折线图，绘制仪表板时间范围内 HTTP 请求的每秒速率：

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": {
    "url": {
      "%type%": "prometheus",
      "%datasource%": "my_prometheus_connection",
      "%context%": true,
      "%maxdatapoints%": 500,
      "body": {
        "query": "rate(http_requests_total[5m])"
      }
    }
  },
  "mark": "line",
  "encoding": {
    "x": {
      "field": "Time",
      "type": "temporal",
      "axis": { "title": "时间" }
    },
    "y": {
      "field": "Value",
      "type": "quantitative",
      "axis": { "title": "请求/秒" }
    },
    "color": {
      "field": "Series",
      "type": "nominal"
    },
    "tooltip": [
      { "field": "Time", "type": "temporal" },
      { "field": "Series", "type": "nominal" },
      { "field": "Value", "type": "quantitative" }
    ]
  }
}
```
{% include copy.html %}

将 `my_prometheus_connection` 替换为您配置的 Prometheus 数据连接的名称。
{: .note}

### 限制

- Vega PromQL 查询仅支持本地集群上的 Prometheus 数据连接。不支持通过[多个数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)添加的远程集群上的数据连接。
- 如果查询返回超过 2,000 个系列，OpenSearch Dashboards 会显示警告并截断结果。缩小 PromQL 查询以减少返回的系列数。
- 如果 PromQL 结果超过 30,000 个数据点，OpenSearch Dashboards 会显示警告并在系列边界处截断结果。使用 `%maxdatapoints%` 或 `%step%` 减少返回的数据点数。

## 其他资源

以下资源提供有关 OpenSearch Dashboards 中 Vega 可视化的其他信息：

- [使用 Vega 可视化改进 OpenSearch Dashboards 的易用性](https://opensearch.org/blog/Improving-Dashboards-usability-with-Vega/)

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
