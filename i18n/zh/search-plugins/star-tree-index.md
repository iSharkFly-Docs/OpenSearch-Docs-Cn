---
layout: default
title: 星树索引
parent: 改进搜索性能
nav_order: 50
---

# 星树索引

_星树索引_是一种专门的索引结构，旨在通过在不同粒度级别预计算和存储聚合值来提高聚合性能。这种索引技术可以更快地执行聚合，特别是对于多字段聚合。

一旦启用星树索引，OpenSearch 会自动构建和使用星树索引来优化支持的聚合，前提是过滤字段与定义的维度匹配，聚合字段与星树映射配置中定义的指标匹配。无需更改查询语法或请求参数。

在以下情况下使用星树索引加速聚合：

- 星树索引原生支持多字段聚合。
- 星树索引在索引过程中实时创建，因此星树中的数据始终是最新的。
- 星树索引聚合数据以提高分页效率并减少搜索查询期间的磁盘 I/O。

## 星树索引结构

星树索引组织和聚合跨维度字段组合的数据，并在每次在摄取期间刷新或刷新段时为所有维度组合预计算指标值。这种结构使 OpenSearch 能够快速处理聚合查询，而无需扫描每个文档。

以下是星树配置示例：

```json
"ordered_dimensions": [
  {
    "name": "status"
  },
  {
    "name": "port"
  }
],
"metrics": [
  {
    "name": "size",
    "stats": [
      "sum"
    ]
  },
  {
    "name": "latency",
    "stats": [
      "avg"
    ]
  }
]
```

此配置定义了以下内容：

* 两个维度字段：`status` 和 `port`。`ordered_dimension` 字段指定数据的排序方式（首先按 `status`，然后按 `port`）。
* 两个指标字段：`size` 和 `latency` 及其相应的聚合（`sum` 和 `avg`）。对于每个唯一的维度组合，指标值（`Sum(size)` 和 `Avg(latency)`）会被预聚合并存储在星树结构中。

OpenSearch 根据此配置创建星树索引结构。树中的每个节点对应于维度的值（或通配符 `*`）。在查询时，OpenSearch 根据查询中提供的维度值遍历树。

### 叶节点

叶节点包含特定维度组合的预计算指标聚合。这些存储为 doc 值，并由星树节点引用。

`max_leaf_docs` 设置控制每个叶节点可以引用多少文档，这有助于通过限制为任何给定节点扫描的文档数量来保持查询延迟的可预测性。

### 星节点

_星节点_（在下图中标记为 `*`）聚合特定维度的所有值。如果查询没有为该维度指定过滤器，OpenSearch 会从星节点检索预计算的聚合，而不是迭代多个叶节点。例如，如果查询过滤 `port` 但不过滤 `status`，OpenSearch 可以使用聚合所有状态值的数据的星节点。

### 查询如何使用星树

下图显示了为此示例创建的星树索引和三个示例查询路径。在图中，请注意每个分支对应一个维度（`status` 和 `port`）。某些节点包含预计算的聚合值（例如 `Sum(size)`），允许 OpenSearch 在查询时跳过不必要的计算。

![包含两个维度和两个指标的星树索引]({{site.url}}{{site.baseurl}}/images/star-tree-index.png)

彩色箭头显示了三个查询示例：

* **蓝色箭头**：带指标聚合的多术语查询
  查询过滤 `status = 200` 和 `port = 5600`，并计算请求大小的总和。

  * OpenSearch 遵循此路径：`Root → 200 → 5600`
  * 它从 Doc ID 1 检索指标，其中 `Sum(size) = 988`

* **绿色箭头**：带指标聚合的单术语查询
  查询仅过滤 `status = 200` 并计算平均请求延迟。

  * OpenSearch 遵循此路径：`Root → 200 → *`
  * 它从 Doc ID 5 检索指标，其中 `Avg(latency) = 70`

* **红色箭头**：带指标聚合的单术语查询
  查询仅过滤 `port = 8443` 并计算请求大小的总和。

  * OpenSearch 遵循此路径：`Root → * → 8443`
  * 它从 Doc ID 7 检索指标，其中 `Sum(size) = 1111`

这些示例显示了 OpenSearch 如何在星树中选择最短路径并使用预聚合值来高效处理查询。

## 限制

请注意星树索引的以下限制：

- 星树索引不支持更新或删除。要使用星树索引，数据应该是仅追加的。请参阅[启用星树索引](#启用星树索引)。
- 星树索引仅适用于过滤索引星树配置中定义的维度字段并聚合指标字段的聚合查询。
- 对星树配置的任何更改都需要重新索引。
- 不支持[数组值]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/index/#arrays)。
- 仅支持[特定查询和聚合](#支持的查询和聚合)。
- 避免使用像 `_id` 这样的高基数字段作为维度，因为它们会显著增加存储使用和查询延迟。

## 启用星树索引

星树索引行为由以下集群级和索引级设置控制。索引级设置优先于集群设置。

| 设置                                     | 范围   | 默认值 | 目的                                                                                                                              |
| ------------------------------------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `indices.composite_index.star_tree.enabled` | 集群 | `true`  | 在整个集群中启用或禁用星树搜索优化。  |
| `index.composite_index`                     | 索引   | None       | 为特定索引启用星树索引。必须在创建索引时设置。                                                |
| `index.append_only.enabled`                 | 索引   | None      | 星树索引所必需的。防止更新和删除。必须为 `true`。                                                      |
| `index.search.star_tree_index.enabled`      | 索引   | `true`  | 为索引上的搜索查询启用或禁用星树索引的使用。                                                 |

将 `indices.composite_index.star_tree.enabled` 设置为 `false` 会阻止 OpenSearch 在搜索期间使用星树优化，但星树索引结构仍会创建。要完全删除星树结构，您必须在没有星树映射的情况下重新索引数据。
{: .note}

## 高级星树索引设置

以下索引级设置提供了对星树索引行为的细粒度控制。这些设置是静态的，意味着它们必须在创建索引时配置，之后无法更改。

| 设置                                                    | 默认值 | 范围      | 目的                                                                                                                              |
| ---------------------------------------------------------- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `index.composite_index.star_tree.default.max_leaf_docs`   | `10000` | 最小值：`1`   | 设置叶节点中允许的最大文档数。较低的值可提高查询延迟，但会增加存储要求。  |
| `index.composite_index.star_tree.field.default.metrics`   | `["value_count", "sum"]` | N/A | 定义为星树聚合计算的默认指标。这些指标会被预先计算以加速聚合查询。 |
| `index.composite_index.star_tree.field.max_base_metrics`  | `100`   | `4` 到 `100` | 控制可以为星树字段配置的最大基本指标数。更多指标提供更多聚合选项，但会增加索引大小。 |
| `index.composite_index.star_tree.field.max_dimensions`    | `10`    | `2` 到 `10`  | 设置可以作为星树索引字段一部分的最大维度数。影响星树索引大小和查询性能。 |
| `index.composite_index.star_tree.field.max_date_intervals` | `3`     | `1` 到 `3`   | 指定可以为星树日期字段配置的最大日期间隔数。控制时间粒度选项。 |
| `index.composite_index.star_tree.max_fields`              | `1`     | `1` 到 `1`   | 控制每个索引的最大星树字段数。每个索引仅支持一个星树字段。            |


要创建使用星树索引的索引，请发送以下请求：

```json
PUT /logs
{
  "settings": {
    "index.composite_index": true,
    "index.append_only.enabled": true
  }
}
```
{% include copy-curl.html %}

确保为星树映射中使用的维度和指标字段启用 `doc_values` 参数。对于大多数字段类型，这是默认启用的。有关更多信息，请参阅 [Doc values]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/doc-values/)。

### 禁用星树使用

默认情况下，`indices.composite_index.star_tree.enabled` 集群设置和 `index.search.star_tree_index.enabled` 索引设置都设置为 `true`。要禁用使用星树索引的搜索，请将这两个设置都设置为 `false`。请注意，索引设置优先于集群设置。

## 示例映射

以下示例显示如何创建在 `logs` 索引中预计算聚合的星树索引。`sum` 和 `average` 聚合分别在 `size` 和 `latency` 字段上计算，用于维度字段中的所有值组合。维度按 `status`、然后 `port`，最后 `method` 排序，这决定了数据在树结构中的组织方式：

```json
PUT /logs
{
  "settings": {
    "index.number_of_shards": 1,
    "index.number_of_replicas": 0,
    "index.composite_index": true,
    "index.append_only.enabled": true
  },
  "mappings": {
    "composite": {
      "request_aggs": {
        "type": "star_tree",
        "config": {
          "date_dimension" : {
            "name": "@timestamp",
            "calendar_intervals": [
              "month",
              "day"
            ]
          },
          "ordered_dimensions": [
            {
              "name": "status"
            },
            {
              "name": "port"
            },
            {
              "name": "method"
            }
          ],
          "metrics": [
            {
              "name": "size",
              "stats": [
                "sum"
              ]
            },
            {
              "name": "latency",
              "stats": [
                "avg"
              ]
            }
          ]
        }
      }
    },
    "properties": {
      "status": {
        "type": "integer"
      },
      "port": {
        "type": "integer"
      },
      "size": {
        "type": "integer"
      },
      "method" : {
        "type": "keyword"
      },
      "latency": {
        "type": "scaled_float",
        "scaling_factor": 10
      }
    }
  }
}
```
{% include copy.html %}

有关星树索引映射和参数的更多信息，请参阅[星树字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/star-tree/)。

## 支持的查询和聚合

星树索引优化聚合。每个查询必须至少包含一个受支持的聚合才能使用星树优化。

### 支持的查询

没有聚合的查询不能使用星树优化。查询的字段必须存在于星树配置的 `ordered_dimensions` 部分。支持以下查询：

- [Term 查询]({{site.url}}{{site.baseurl}}/query-dsl/term/term/)
- [Terms 查询]({{site.url}}{{site.baseurl}}/query-dsl/term/terms/)
- [Match all docs 查询]({{site.url}}{{site.baseurl}}/query-dsl/match-all/)
- [Range 查询]({{site.url}}{{site.baseurl}}/query-dsl/term/range/)
- [Boolean 查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/bool/)

#### 布尔查询限制

星树索引中的布尔查询遵循每种子句类型的特定规则：

* `must` 和 `filter` 子句：
  - 两者都受支持，并且以相同方式处理，因为 `filter` 不影响评分。
  - 可以跨不同维度操作。
  - 在所有 `must`/`filter` 子句（包括嵌套子句）中，每个维度仅允许一个条件。
  - 支持 term、terms 和 range 查询。

* `should` 子句：
  - 必须在同一维度上操作，不能跨不同维度操作
  - 只能使用 term、terms 和 range 查询。

* `must` 子句内的 `should` 子句：
  - 作为必需条件。
  - 当与外部 `must` 在同一维度上操作时：`should` 条件的并集与外部 `must` 条件相交。
  - 当在不同维度上操作时：作为必需条件正常处理。

* 不支持 `must_not` 子句。
* 不支持带有 `minimum_should_match` 参数的查询。

以下布尔查询**受支持**，因为它遵循这些限制：

```json
{
  "bool": {
    "must": [
      {"term": {"method": "GET"}}
    ],
    "filter": [
      {"range": {"status": {"gte": 200, "lt": 300}}}
    ],
    "should": [
      {"term": {"port": 443}},
      {"term": {"port": 8443}}
    ]
  }
}
```
{% include copy.html %}

以下布尔查询**不受支持**，因为它们违反了这些限制：

```json
{
  "bool": {
    "should": [
      {"term": {"status": 200}},
      {"term": {"method": "GET"}}  // SHOULD 跨不同维度
    ]
  }
}
```

```json
{
  "bool": {
    "must": [
      {"term": {"status": 200}}
    ],
    "must_not": [  // 不支持 MUST_NOT
      {"term": {"method": "DELETE"}}
    ]
  }
}
```

### 支持的聚合

星树索引支持以下聚合。

#### 指标聚合
 
支持以下指标聚合：

- [Sum]({{site.url}}{{site.baseurl}}/aggregations/metric/sum/)
- [Minimum]({{site.url}}{{site.baseurl}}/aggregations/metric/minimum/)
- [Maximum]({{site.url}}{{site.baseurl}}/aggregations/metric/maximum/)
- [Value count]({{site.url}}{{site.baseurl}}/aggregations/metric/value-count/)
- [Average]({{site.url}}{{site.baseurl}}/aggregations/metric/average/)

要在星树索引中使用可搜索聚合，请确保满足以下先决条件：

- 字段必须存在于星树配置的 `metrics` 部分。
- 指标聚合类型必须是 `stats` 参数的一部分。

以下示例使用[示例映射](#示例映射)获取所有带有 `status=500` 的错误日志的 `size` 字段中所有值的总和：

```json
POST /logs/_search
{
  "query": {
    "term": {
      "status": "500"
    }
  },
  "aggs": {
    "sum_size": {
      "sum": {
        "field": "size"
      }
    }
  }
}
```
{% include copy.html %}

使用星树索引，结果将从单个聚合文档中检索，因为它遍历 `status=500` 节点，而不是扫描所有匹配的文档。这会降低查询延迟。

#### 带指标聚合的日期直方图

您可以在日历间隔上使用带有指标子聚合的[日期直方图]({{site.url}}{{site.baseurl}}/aggregations/bucket/date-histogram/)。

要使用日期直方图聚合并使其在星树索引中可搜索，请记住以下要求：

- 星树映射配置中的日历间隔可以使用请求的日历字段或比请求字段粒度更低的字段。例如，如果聚合使用 `month` 字段，星树搜索仍然可以使用较低粒度的字段，例如 `day`。
- 指标子聚合必须是聚合请求的一部分。

以下示例过滤日志以仅包括状态码在 `200` 和 `400` 之间的日志，并将响应的 `size` 设置为 `0`，以便仅返回聚合结果。然后，它按日历月聚合过滤的日志，并计算每个月请求的总 `size`：

```json
POST /logs/_search
{
    "size": 0,
    "query": {
        "range": {
            "status": {
                "gte": "200",
                "lte": "400"
            }
        }
    },
    "aggs": {
        "by_month": {
            "date_histogram": {
                "field": "@timestamp",
                "calendar_interval": "month"
            },
            "aggs": {
                "sum_size": {
                    "sum": {
                        "field": "size"
                    }
                }
            }
        }
    }
}
```
{% include copy-curl.html %}

#### 关键字和数字术语聚合

您可以在关键字和数字字段上使用[术语聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms/)与星树索引搜索。

对于与术语聚合的星树搜索兼容性，请记住以下行为：

- 术语聚合中使用的字段应该是星树索引中定义的维度的一部分。
- 指标子聚合是可选的，只要相关指标是星树配置的一部分。

以下示例按 `user_id` 字段聚合日志并返回每个唯一用户的计数：

```json
POST /logs/_search
{
    "size": 0,
    "aggs": {
        "users": {
            "terms": {
                "field": "user_id"
            }
        }
    }
}
```
{% include copy-curl.html %}

以下示例按 `order_quantity` 聚合订单并计算每个数量的平均 `total_price`：

```json
POST /orders/_search
{
    "size": 0,
    "aggs": {
        "quantities": {
            "terms": {
                "field": "order_quantity"
            },
            "aggs": {
                "avg_total_price": {
                    "avg": {
                        "field": "total_price"
                    }
                }
            }
        }
    }
}
```
{% include copy-curl.html %}

#### 范围聚合

您可以在数字字段上使用[范围聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/range/)与星树索引搜索。

要使范围聚合有效地与星树索引一起工作，请记住以下行为：

- 范围聚合中使用的字段应该是星树索引中定义的维度的一部分。
- 您可以包含指标子聚合以计算每个定义范围内的指标，只要相关指标是星树配置的一部分。

以下示例根据 `temperature` 字段的预定义范围聚合文档：

```json
POST /sensors/_search
{
    "size": 0,
    "aggs": {
        "temperature_ranges": {
            "range": {
                "field": "temperature",
                "ranges": [
                    { "to": 20 },
                    { "from": 20, "to": 30 },
                    { "from": 30 }
                ]
            }
        }
    }
}
```
{% include copy-curl.html %}

以下示例按价格范围聚合销售数据并计算每个范围内销售的总 `quantity`：

```json
POST /sales/_search
{
    "size": 0,
    "aggs": {
        "price_ranges": {
            "range": {
                "field": "price",
                "ranges": [
                    { "to": 100 },
                    { "from": 100, "to": 500 },
                    { "from": 500 }
                ]
            },
            "aggs": {
                "total_quantity": {
                    "sum": {
                        "field": "quantity"
                    }
                }
            }
        }
    }
}
```
{% include copy-curl.html %}

#### 嵌套聚合

您可以在嵌套结构中组合多个支持的桶聚合（例如 `terms` 和 `range`），星树索引将优化这些嵌套聚合。有关嵌套聚合的更多信息，请参阅[嵌套聚合]({{site.url}}{{site.baseurl}}/aggregations/#nested-aggregations)。

#### 多术语聚合

当聚合字段定义为星树配置中的维度时，星树索引会优化 `multi_terms` 聚合。有关多术语聚合的更多信息，请参阅[多术语聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/multi-terms/)。

## 后续步骤

- [星树字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/star-tree/)
