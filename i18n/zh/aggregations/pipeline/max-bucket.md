---
layout: default
title: 最大桶
parent: 管道聚合
nav_order: 100
---

# 最大桶聚合

`max_bucket` 聚合是一种同级聚合，用于计算先前聚合的每个桶中指标的最大值。

指定的指标必须是数值类型，并且同级聚合必须是多桶聚合。

## 参数

`max_bucket` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `buckets_path`        | 必需          | String          | 要聚合的聚合桶的路径。请参阅[桶路径]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#buckets-path)。 |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#data-gaps)。|
| `format`              | 可选          | String          | [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 属性中返回格式化输出。 |

## 示例

以下示例使用 OpenSearch Dashboards 电子商务示例数据创建一个间隔为一个月的日期直方图。`sum` 子聚合计算每个月的字节总和。最后，`max_bucket` 聚合找到最大值——这些桶中最大的一个：

```json
POST opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "visits_per_month": {
      "date_histogram": {
        "field": "@timestamp",
        "interval": "month"
      },
      "aggs": {
        "sum_of_bytes": {
          "sum": {
            "field": "bytes"
          }
        }
      }
    },
    "max_monthly_bytes": {
      "max_bucket": {
        "buckets_path": "visits_per_month>sum_of_bytes"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

`max_bucket` 聚合返回多个桶中指定指标的最大值。在此示例中，它从 `visits_per_month` 内的 `sum_of_bytes` 指标计算每月的最大字节数。`value` 字段显示在所有桶中找到的最大值。`keys` 数组包含观察到此最大值的桶的键。它是一个数组，因为多个桶可能具有相同的最大值。在这种情况下，包含所有匹配的桶键。这确保即使多个时间段（或术语）具有相同的最大值，结果也是准确的：

```json
{
  "took": 6,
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
    "visits_per_month": {
      "buckets": [
        {
          "key_as_string": "2025-03-01T00:00:00.000Z",
          "key": 1740787200000,
          "doc_count": 480,
          "sum_of_bytes": {
            "value": 2804103
          }
        },
        {
          "key_as_string": "2025-04-01T00:00:00.000Z",
          "key": 1743465600000,
          "doc_count": 6849,
          "sum_of_bytes": {
            "value": 39103067
          }
        },
        {
          "key_as_string": "2025-05-01T00:00:00.000Z",
          "key": 1746057600000,
          "doc_count": 6745,
          "sum_of_bytes": {
            "value": 37818519
          }
        }
      ]
    },
    "max_monthly_bytes": {
      "value": 39103067,
      "keys": [
        "2025-04-01T00:00:00.000Z"
      ]
    }
  }
}
```

