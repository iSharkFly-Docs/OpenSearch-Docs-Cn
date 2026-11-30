---
layout: default
title: 中位数绝对偏差
parent: 指标聚合
nav_order: 65
redirect_from:
  - /query-dsl/aggregations/metric/median-absolute-deviation/
---

# 中位数绝对偏差聚合

`median_absolute_deviation` 聚合是一种单值指标聚合。中位数绝对偏差是一种可变性指标，用于测量与中位数的离散程度。

中位数绝对偏差受异常值的影响比标准差小，标准差依赖于平方误差项，适用于描述非正态分布的数据。

中位数绝对偏差的计算公式如下：

```
median_absolute_deviation = median( | x<sub>i</sub> - median(x<sub>i</sub>) | )
```


由于内存限制，OpenSearch 估计 `median_absolute_deviation`，而不是直接计算它。这种估计的计算成本很高。您可以调整估计准确性和性能之间的权衡。有关更多信息，请参阅[调整估计准确性](#调整估计准确性)。

## 参数

`median_absolute_deviation` 聚合接受以下参数。

| 参数 | 必需/可选 | 数据类型      | 描述 |
| :--       | :--               | :--            | :--         |
| `field`   | 必需          | String         | 要计算中位数绝对偏差的数值字段的名称。 |
| `missing` | 可选          | Numeric        | 分配给字段缺失实例的值。如果未提供，则从估计中省略缺失值的文档。 |
| `compression` | 可选          | Numeric        | [调整估计准确性和性能之间平衡](#调整估计准确性)的参数。`compression` 的值必须大于 `0`。默认值为 `1000`。 |

## 示例

以下示例计算 `opensearch_dashboards_sample_data_flights` 数据集中 `DistanceMiles` 字段的中位数绝对偏差：

```json
GET opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "median_absolute_deviation_DistanceMiles": {
      "median_absolute_deviation": {
        "field": "DistanceMiles"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

如以下示例响应所示，聚合在 `median_absolute_deviation_DistanceMiles` 变量中返回中位数绝对偏差的估计值：

```json
{
  "took": 490,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "median_absolute_deviation_DistanceMiles": {
      "value": 1830.917892238693
    }
  }
}
```

## 缺失值

OpenSearch 在计算 `median_absolute_deviation` 时会忽略缺失值和空值。

您可以为聚合字段的缺失实例分配一个值。有关更多信息，请参阅[缺失聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/missing/)。

## 调整估计准确性

中位数绝对偏差使用 [t-digest](https://github.com/tdunning/t-digest/tree/main) 数据结构计算，该数据结构采用 `compression` 参数来平衡性能和估计准确性。较低的 `compression` 值可以提高性能，但可能会降低估计准确性，如以下请求所示：

```json
GET opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "median_absolute_deviation_DistanceMiles": {
      "median_absolute_deviation": {
        "field": "DistanceMiles",
        "compression": 10
      }
    }
  }
}
```
{% include copy-curl.html %}

估计误差取决于数据集，但即使对于低至 `100` 的 `compression` 值，通常也低于 5%。（此处使用的低示例值 `10` 是为了说明权衡效果，不建议使用。）

请注意以下响应中减少的计算时间（`took` 时间）和估计参数的略低准确性值。

作为参考，OpenSearch 对 `DistanceMiles` 中位数绝对偏差的最佳估计（将 `compression` 设置为任意高值）为 `1831.076904296875`：


```json
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "median_absolute_deviation_DistanceMiles": {
      "value": 1836.265614211182
    }
  }
}
```
