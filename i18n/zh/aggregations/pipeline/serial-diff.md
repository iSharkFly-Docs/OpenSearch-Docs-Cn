---
layout: default
title: 序列差分
parent: 管道聚合
nav_order: 180
---

# 序列差分聚合

`serial_diff` 聚合是一种父管道聚合，用于计算当前桶和前一个桶中指标值之间的差异。它将结果存储在当前桶中。

使用 `serial_diff` 聚合来计算具有指定滞后的时间段之间的变化。`lag` 参数（正整数值）指定从当前桶减去哪个前一个桶的值。默认 `lag` 值为 `1`，这意味着 `serial_diff` 从当前桶的值中减去紧邻前一个桶的值。

## 参数

`serial_diff` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `buckets_path`        | 必需          | String          | 要聚合的聚合桶的路径。请参阅[桶路径]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#buckets-path)。 |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#data-gaps)。 |
| `format`              | 可选          | String          | [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 属性中返回格式化输出。 |
| `lag`                 | 可选          | Integer         | 要从当前桶减去的历史桶。必须是正整数。默认值为 `1`。 |

## 示例

以下示例使用 OpenSearch Dashboards 日志示例数据创建一个间隔为一个月的日期直方图。`sum` 子聚合计算每个月所有字节的总和。最后，`serial_diff` 聚合根据这些总和计算月度总字节数的月度差异：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
   "size": 0,
   "aggs": {
      "monthly_bytes": {                  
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
            "monthly_bytes_change": {
               "serial_diff": {                
                  "buckets_path": "total_bytes",
                  "lag": 1
               }
            }
         }
      }
   }
}
```
{% include copy-curl.html %}

响应包含第二个月和第三个月的月度差异。（第一个月的 `serial_diff` 无法计算，因为没有前一个月可以进行比较）：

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
    "monthly_bytes": {
      "buckets": [
        {
          "key_as_string": "2025-03-01T00:00:00.000Z",
          "key": 1740787200000,
          "doc_count": 480,
          "total_bytes": {
            "value": 2804103
          }
        },
        {
          "key_as_string": "2025-04-01T00:00:00.000Z",
          "key": 1743465600000,
          "doc_count": 6849,
          "total_bytes": {
            "value": 39103067
          },
          "monthly_bytes_change": {
            "value": 36298964
          }
        },
        {
          "key_as_string": "2025-05-01T00:00:00.000Z",
          "key": 1746057600000,
          "doc_count": 6745,
          "total_bytes": {
            "value": 37818519
          },
          "monthly_bytes_change": {
            "value": -1284548
          }
        }
      ]
    }
  }
}
```

以下折线图显示了 `serial_diff` 聚合的结果。x 轴表示时间，y 轴显示总传输字节数的月度变化。线上的每个数据点反映该月份总字节数与前一个月份之间的差异。例如，值为 5,000,000 意味着系统传输的字节数比上个月多 500 万；负值表示减少。第一个月从线上排除，因为没有前一个桶可以进行比较（差异未定义）。该线从第二个月开始，并在所有可用数据中继续。

![示例序列差分聚合可视化]({{site.url}}{{site.baseurl}}/images/serial-diff-agg-result.png)

此可视化有助于您快速发现随时间推移的数据量的峰值、下降或趋势。

## 示例：多周期差异

使用较大的 `lag` 值将每个桶与更早发生的桶进行比较。以下示例计算每周字节数据的差异，滞后为 4（这意味着每个桶与 4 周前的桶进行比较）。这样做的效果是消除任何周期为 4 周的变化：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
   "size": 0,
   "aggs": {
      "monthly_bytes": {                  
         "date_histogram": {
            "field": "@timestamp",
            "calendar_interval": "week"
         },
         "aggs": {
            "total_bytes": {
               "sum": {
                  "field": "bytes"     
               }
            },
            "monthly_bytes_change": {
               "serial_diff": {                
                  "buckets_path": "total_bytes",
                  "lag": 4
               }
            }
         }
      }
   }
}
```
{% include copy-curl.html %}

## 示例响应

响应包含每周桶的列表。请注意，`serial_diff` 聚合直到第五个桶才开始，此时具有 `4` 滞后的桶变得可用：

<details open markdown="block">
<summary>
  响应
</summary>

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
    "monthly_bytes": {
      "buckets": [
        {
          "key_as_string": "2025-03-24T00:00:00.000Z",
          "key": 1742774400000,
          "doc_count": 249,
          "total_bytes": {
            "value": 1531493
          }
        },
        {
          "key_as_string": "2025-03-31T00:00:00.000Z",
          "key": 1743379200000,
          "doc_count": 1617,
          "total_bytes": {
            "value": 9213161
          }
        },
        {
          "key_as_string": "2025-04-07T00:00:00.000Z",
          "key": 1743984000000,
          "doc_count": 1610,
          "total_bytes": {
            "value": 9188671
          }
        },
        {
          "key_as_string": "2025-04-14T00:00:00.000Z",
          "key": 1744588800000,
          "doc_count": 1610,
          "total_bytes": {
            "value": 9244851
          }
        },
        {
          "key_as_string": "2025-04-21T00:00:00.000Z",
          "key": 1745193600000,
          "doc_count": 1609,
          "total_bytes": {
            "value": 9061045
          },
          "monthly_bytes_change": {
            "value": 7529552
          }
        },
        {
          "key_as_string": "2025-04-28T00:00:00.000Z",
          "key": 1745798400000,
          "doc_count": 1554,
          "total_bytes": {
            "value": 8713507
          },
          "monthly_bytes_change": {
            "value": -499654
          }
        },
        {
          "key_as_string": "2025-05-05T00:00:00.000Z",
          "key": 1746403200000,
          "doc_count": 1710,
          "total_bytes": {
            "value": 9544718
          },
          "monthly_bytes_change": {
            "value": 356047
          }
        },
        {
          "key_as_string": "2025-05-12T00:00:00.000Z",
          "key": 1747008000000,
          "doc_count": 1610,
          "total_bytes": {
            "value": 9155820
          },
          "monthly_bytes_change": {
            "value": -89031
          }
        },
        {
          "key_as_string": "2025-05-19T00:00:00.000Z",
          "key": 1747612800000,
          "doc_count": 1610,
          "total_bytes": {
            "value": 9025078
          },
          "monthly_bytes_change": {
            "value": -35967
          }
        },
        {
          "key_as_string": "2025-05-26T00:00:00.000Z",
          "key": 1748217600000,
          "doc_count": 895,
          "total_bytes": {
            "value": 5047345
          },
          "monthly_bytes_change": {
            "value": -3666162
          }
        }
      ]
    }
  }
}
```
</details>
