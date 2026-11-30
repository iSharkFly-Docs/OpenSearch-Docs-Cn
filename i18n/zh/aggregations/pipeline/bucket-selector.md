---
layout: default
title: 桶选择器
parent: 管道聚合
nav_order: 30
---

# 桶选择器聚合

`bucket_selector` 聚合是一种父管道聚合，它评估脚本以确定 `histogram`（或 `date_histogram`）聚合返回的桶是否应包含在最终结果中。

与创建新值的管道聚合不同，`bucket_selector` 聚合充当过滤器，根据指定的标准保留或删除整个桶。使用此聚合根据桶的计算指标过滤桶。

## 参数

`bucket_selector` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `buckets_path`        | 必需          | Object          | 变量名称到分桶指标的映射，用于标识要在脚本中使用的指标。指标必须是数值。请参阅[脚本变量]({{site.url}}{{site.baseurl}}/aggregations/pipeline/bucket-script#脚本变量)。 |
| `script`              | 必需          | String 或 Object | 要执行的脚本。可以是内联脚本、存储脚本或脚本文件。脚本可以访问在 `buckets_path` 参数中定义的变量名称。必须返回布尔值。返回 `false` 的桶将从最终输出中删除。 |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/#数据间隙)。  |


## 示例

以下示例从 OpenSearch Dashboards 电子商务示例数据创建一个间隔为一周的日期直方图。`sum` 子聚合计算每周所有销售额的总和。最后，`bucket_selector` 聚合过滤生成的周桶，删除总和不超过 $75,000 的所有桶：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "sales_per_week": {
      "date_histogram": {
        "field": "order_date",
        "calendar_interval": "week"
      },
      "aggs": {
        "weekly_sales": {
          "sum": {
            "field": "taxful_total_price",
            "format": "$#,###.00"
          }
        },
        "avg_vendor_spend": {
          "bucket_selector": {
            "buckets_path": {
              "weekly_sales": "weekly_sales"
            },
            "script": "params.weekly_sales > 75000"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

聚合返回符合脚本标准的 `sales_per_week` 桶：

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 4675,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "sales_per_week": {
      "buckets": [
        {
          "key_as_string": "2025-03-31T00:00:00.000Z",
          "key": 1743379200000,
          "doc_count": 1048,
          "weekly_sales": {
            "value": 79448.60546875,
            "value_as_string": "$79,448.61"
          }
        },
        {
          "key_as_string": "2025-04-07T00:00:00.000Z",
          "key": 1743984000000,
          "doc_count": 1048,
          "weekly_sales": {
            "value": 78208.4296875,
            "value_as_string": "$78,208.43"
          }
        },
        {
          "key_as_string": "2025-04-14T00:00:00.000Z",
          "key": 1744588800000,
          "doc_count": 1073,
          "weekly_sales": {
            "value": 81277.296875,
            "value_as_string": "$81,277.30"
          }
        }
      ]
    }
  }
}
```

因为它返回布尔值而不是数值，`buckets_selector` 聚合不接受 `format` 参数。在此示例中，格式化的指标在 `sum` 子聚合的 `value_as_string` 结果中返回。将此与 [`bucket_script` 聚合中的示例]({{site.url}}{{site.baseurl}}/aggregations/pipeline/bucket-script/#示例)进行对比。
{: .note}
