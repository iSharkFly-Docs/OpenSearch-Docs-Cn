---
layout: default
title: 管道聚合
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /opensearch/pipeline-agg/
  - /query-dsl/aggregations/pipeline-agg/
  - /aggregations/pipeline/
  - /aggregations/pipeline-agg/
---

# 管道聚合

管道聚合通过使用一个聚合的输出作为另一个聚合的输入，将多个聚合链接在一起。它们计算复杂的统计和数学度量，如导数、移动平均和累积求和。一些管道聚合复制了指标和桶聚合的功能，但在许多情况下，使用起来更直观。

管道聚合在所有其他同级聚合之后执行。这会对性能产生影响。例如，使用 `bucket_selector` 管道聚合缩小桶列表不会减少对省略桶执行的计算数量。
{: .note}

管道聚合不能是子聚合，但可以链接到其他管道聚合。例如，您可以通过链接两个连续的 `derivative` 聚合来计算二阶导数。请记住，管道聚合会附加到现有输出。例如，通过链接 `derivative` 聚合计算二阶导数会同时输出一阶导数和二阶导数。

## 管道聚合类型

管道聚合有两种类型：[同级](#同级聚合)和[父级](#父级聚合)。

### 同级聚合

_同级_管道聚合获取嵌套聚合的输出，并在与嵌套桶相同的级别上生成新桶或新聚合。

同级聚合必须是多桶聚合（对某个字段具有多个分组值），并且指标必须是数值。

### 父级聚合

_父级_聚合获取外部聚合的输出，并在与现有桶相同的级别上生成新桶或新聚合。与跨所有桶操作并产生单个输出的同级管道聚合不同，父级管道聚合单独处理每个桶，并将结果写回每个桶。

父级聚合的指定指标必须是数值。

我们强烈建议为父级聚合将 `min_doc_count` 设置为 `0`（`histogram` 聚合的默认值）。如果 `min_doc_count` 大于 `0`，则聚合会省略桶，这可能导致结果不正确。
{: .important}

## 支持的管道聚合

OpenSearch 支持以下管道聚合。

| 名称 | 类型 | 描述 |
|------|------|-------------|
| [`avg_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/avg-bucket/) | 同级 | 计算前一个聚合的每个桶中指标的平均值。 |
| [`bucket_script`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/bucket-script/) | 父级 | 执行脚本以跨一组桶执行每桶数值计算。 |
| [`bucket_selector`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/bucket-selector/) | 父级 | 评估脚本以确定 `histogram`（或 `date_histogram`）聚合返回的桶是否应包含在最终结果中。 |
| [`bucket_sort`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/bucket-selector/) | 父级 | 对其父多桶聚合生成的桶进行排序或截断。 |
| [`cumulative_sum`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/cumulative-sum/) | 父级 | 计算前一个聚合的桶的累积求和。 |
| [`derivative`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/derivative/) | 父级 | 计算聚合的每个桶的一阶导数和二阶导数。 |
| [`extended_stats`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/extended-stats/) | 同级 | `stats_bucket` 聚合的更全面版本，提供额外的指标。 |
| [`max_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/max-bucket/) | 同级 | 计算前一个聚合的每个桶中指标的最大值。 |
| [`min_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/min-bucket/) | 同级 | 计算前一个聚合的每个桶中指标的最小值。 |
| [`moving_avg`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/moving-avg/) *（已弃用）* | 父级 | 计算有序数据集的窗口（相邻子集）中包含的指标的平均值序列。 |
| [`moving_fn`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/moving-function/) | 父级 | 在滑动窗口上执行脚本。 |
| [`percentiles_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/percentiles-bucket/) | 同级 | 计算分桶指标的百分位数放置。 |
| [`serial_diff`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/serial-diff/) | 父级 | 计算当前桶和前一个桶中指标值之间的差异。它将结果存储在当前桶中。 |
| [`stats_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/stats-bucket/) | 同级 | 返回前一个聚合的桶的各种统计信息（`count`、`min`、`max`、`avg` 和 `sum`）。 |
| [`sum_bucket`]({{site.url}}{{site.baseurl}}/aggregations/pipeline/sum-bucket/) | 同级 | 计算前一个聚合的每个桶中指标的总和。 |


## 桶路径

管道聚合使用 `buckets_path` 参数引用其他聚合的输出。
`buckets_path` 参数具有以下语法：

```r
buckets_path = <agg_name>[ > <agg_name> ... ][ .<metric_name> ]
```

此语法使用以下元素。

| 元素 | 描述 |
| :-- | :-- |
| `<agg_name>` | 聚合的名称。 |
| `>` |  子选择器，用于从一个聚合（父）导航到另一个嵌套聚合（子）。  |
| `.<metric_name>` |  指定要从多值聚合中检索的指标。仅当目标聚合产生多个指标时才需要。 |

要可视化桶路径，假设您具有以下聚合结构：

```json
"aggs": {
  "parent_agg": {
    "terms": {
      "field": "category"
    },
    "aggs": {
      "child_agg": {
        "stats": {
          "field": "price"
        }
      }
    }
  }
}
```

要引用嵌套在 `parent_agg` 中的 `child_agg` 的平均价格，请使用 `parent_agg>child_agg.avg`。

示例：

- `my_sum.sum`：引用 `my_sum` 聚合的总和指标。

- `popular_tags>my_sum.sum`：引用嵌套在 `popular_tags` 聚合下的 `my_sum` 聚合的 `sum` 指标。

对于多值指标聚合（如 `stats` 或 `percentiles`），您必须在路径中包含指标名称（例如，`.min`）。对于单值指标（如 `sum` 或 `avg`），如果不会产生歧义，则指标名称是可选的。
{: .tip}


### 桶路径示例

以下示例对 OpenSearch Dashboards 日志示例数据进行操作。它创建 `bytes` 字段中值的直方图，对每个直方图桶中的 `phpmemory` 字段求和，最后使用 `sum_bucket` 管道聚合对桶求和。`buckets_path` 遵循从 `number_of_bytes` 父聚合到 `sum_total_memory` 子聚合的 `number_of_bytes>sum_total_memory` 路径：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "number_of_bytes": {
      "histogram": {
        "field": "bytes",
        "interval": 10000
      },
      "aggs": {
        "sum_total_memory": {
          "sum": {
            "field": "phpmemory"
          }
        }
      }
    },
    "sum_copies": {
      "sum_bucket": {
        "buckets_path": "number_of_bytes>sum_total_memory"
      }
    }
  }
}
```
{% include copy-curl.html %}

请注意，`buckets_path` 包含组件聚合的名称。路径是有向的，意味着它们以一种方式级联，从父级向下到子级。

管道聚合返回从所有桶求和的总内存：

```json
{
  ...
  "aggregations": {
    "number_of_bytes": {
      "buckets": [
        {
          "key": 0,
          "doc_count": 13372,
          "sum_total_memory": {
            "value": 91266400
          }
        },
        {
          "key": 10000,
          "doc_count": 702,
          "sum_total_memory": {
            "value": 0
          }
        }
      ]
    },
    "sum_copies": {
      "value": 91266400
    }
  }
}
```

### 计数路径

您可以指示 `buckets_path` 使用计数而不是值作为其输入。为此，请使用 `_count` 桶路径变量。

以下示例计算 OpenSearch Dashboards 日志示例数据中字节数直方图的基本统计信息。它创建 `bytes` 字段中值的直方图，然后计算直方图桶中计数的统计信息。

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "number_of_bytes": {
      "histogram": {
        "field": "bytes",
        "interval": 10000
      }
    },
    "count_stats": {
      "stats_bucket": {
        "buckets_path": "number_of_bytes>_count"
      }
    }
  }
}
```
{% include copy-curl.html %}

结果显示有关桶*文档计数*的统计信息：

```json
{
...
  "aggregations": {
    "number_of_bytes": {
      "buckets": [
        {
          "key": 0,
          "doc_count": 13372
        },
        {
          "key": 10000,
          "doc_count": 702
        }
      ]
    },
    "count_stats": {
      "count": 2,
      "min": 702,
      "max": 13372,
      "avg": 7037,
      "sum": 14074
    }
  }
}
```

## 数据间隙

由于多种原因，实际数据可能会从嵌套聚合中丢失，包括：

- 文档中的缺失值。
- 聚合链中任何位置的空桶。
- 计算桶值所需的缺失数据（例如，滚动函数（如 `derivative`）需要一个或多个先前的值才能开始）。

您可以使用 `gap_policy` 属性指定处理缺失数据的策略：跳过缺失数据或用零替换缺失数据。

`gap_policy` 参数对所有管道聚合都有效。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。 |
| `format`              | 可选          | String          | 一个 [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 属性中返回格式化的输出。 |
