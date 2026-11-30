---
layout: default
title: 桶排序
parent: 管道聚合
nav_order: 40
---

# 桶排序聚合

`bucket_sort` 聚合是一种父聚合，用于对其父级多桶聚合生成的桶进行排序或截断。

在 `bucket_sort` 聚合中，您可以按多个字段对桶进行排序，每个字段都有自己的排序顺序。桶可以按其键、文档计数或子聚合的值进行排序。您还可以使用 `from` 和 `size` 参数来截断结果，无论是否进行排序。

有关指定排序顺序的信息，请参阅[排序结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。

## 参数

`bucket_sort` 聚合接受以下参数。

| 参数        | 必需/可选 | 数据类型       | 描述 |
| :--              | :--               |  :--            | :--         |
| `gap_policy`     | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/#data-gaps)。 |
| `sort`           | 可选          | String          | 用于排序的字段列表。请参阅[排序结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。 |
| `from`           | 可选          | String          | 要返回的第一个结果的索引。必须是非负整数。默认值为 `0`。请参阅[`from` 和 `size` 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。 |
| `size`           | 可选          | String          | 要返回的最大结果数。必须是正整数。请参阅[`from` 和 `size` 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。|

您必须至少提供 `sort`、`from` 和 `size` 中的一个。
{: .note}

## 示例

以下示例使用 OpenSearch Dashboards 电子商务示例数据创建一个间隔为一个月的日期直方图。`sum` 子聚合计算每个月所有字节的总和。最后，聚合按字节数以降序对桶进行排序：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "month"
      },
      "aggs": {
        "total_bytes": {
          "sum": {
            "field": "bytes"
          }
        },
        "bytes_bucket_sort": {
          "bucket_sort": {
            "sort": [
              { "total_bytes": { "order": "desc" } }
            ]
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

聚合按总字节数以降序重新排列桶：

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
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2025-05-01T00:00:00.000Z",
          "key": 1746057600000,
          "doc_count": 7072,
          "total_bytes": {
            "value": 40124337
          }
        },
        {
          "key_as_string": "2025-06-01T00:00:00.000Z",
          "key": 1748736000000,
          "doc_count": 6056,
          "total_bytes": {
            "value": 34123131
          }
        },
        {
          "key_as_string": "2025-04-01T00:00:00.000Z",
          "key": 1743465600000,
          "doc_count": 946,
          "total_bytes": {
            "value": 5478221
          }
        }
      ]
    }
  }
}
```

## 示例：截断结果

要截断结果，请提供 `from` 和/或 `size` 参数。以下示例执行相同的排序，但返回两个桶，从第二个桶开始：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "month"
      },
      "aggs": {
        "total_bytes": {
          "sum": {
            "field": "bytes"
          }
        },
        "bytes_bucket_sort": {
          "bucket_sort": {
            "sort": [
              { "total_bytes": { "order": "desc" } }
            ],
            "from": 1,
            "size": 2
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

聚合返回两个已排序的桶：

```json
{
  "took": 2,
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
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2025-06-01T00:00:00.000Z",
          "key": 1748736000000,
          "doc_count": 6056,
          "total_bytes": {
            "value": 34123131
          }
        },
        {
          "key_as_string": "2025-04-01T00:00:00.000Z",
          "key": 1743465600000,
          "doc_count": 946,
          "total_bytes": {
            "value": 5478221
          }
        }
      ]
    }
  }
}
```

要在不排序的情况下截断结果，请省略 `sort` 参数：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "month"
      },
      "aggs": {
        "total_bytes": {
          "sum": {
            "field": "bytes"
          }
        },
        "bytes_bucket_sort": {
          "bucket_sort": {
            "from": 1,
            "size": 2
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}