---
layout: default
title: 桶脚本
parent: 管道聚合
nav_order: 20
---

# 桶脚本聚合

`bucket_script` 聚合是一种父管道聚合，它执行脚本以跨一组桶执行每桶数值计算。使用 `bucket_script` 聚合对分桶聚合中的多个指标执行自定义数值计算。例如，您可以：

- 计算派生和复合指标。
- 使用 if/else 语句应用条件逻辑。
- 计算特定于业务的 KPI，例如自定义评分指标。

## 参数

`bucket_script` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `buckets_path`        | 必需          | Object          | 变量名称到分桶指标的映射，用于标识要在脚本中使用的指标。指标必须是数值。请参阅[脚本变量](#脚本变量)。 |
| `script`              | 必需          | String 或 Object | 要执行的脚本。可以是内联脚本、存储脚本或脚本文件。脚本可以访问在 `buckets_path` 参数中定义的变量名称。必须返回数值。 |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/#数据间隙)。 |
| `format`              | 可选          | String          | 一个 [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 参数中返回格式化的输出。 |

## 脚本变量

`buckets_path` 参数将脚本变量名称映射到父聚合的指标。然后可以在脚本中使用这些变量。

对于 `bucket_script` 和 `bucket_selector` 聚合，`buckets_path` 参数是对象而不是字符串，因为它必须引用多个桶指标。有关 `buckets_path` 的字符串版本的描述，请参阅[管道聚合]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#桶路径)页面。
{: .note}

以下 `buckets_path` 将 `sales_sum` 指标映射到 `total_sales` 脚本变量，并将 `item_count` 指标映射到 `item_count` 脚本变量：

```json
"buckets_path": {
  "total_sales": "sales_sum",
  "item_count": "item_count"
}
```

可以从 `params` 上下文访问映射的变量。例如：

- `params.total_sales`
- `params.item_count` 

## 启用内联脚本

使用 `script` 参数添加您的脚本。脚本可以是内联的、在文件中或在索引中。要启用内联脚本，`config` 文件夹中的 `opensearch.yml` 文件必须包含以下内容：

```yml
script.inline: on
```

## 示例

以下示例从 OpenSearch Dashboards 电子商务示例数据创建一个间隔为一个月的日期直方图。`total_sales` 子聚合对每个月销售的所有商品的含税价格求和。`vendor_count` 聚合计算每个月的唯一供应商总数。最后，`avg_vendor_spend` 聚合使用内联脚本计算每个月每个供应商的平均支出金额：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "sales_per_month": {
      "date_histogram": {
        "field": "order_date",
        "calendar_interval": "month"
      },
      "aggs": {
        "total_sales": {
          "sum": {
            "field": "taxful_total_price"
          }
        },
        "vendor_count": {
          "cardinality": {
            "field": "products.manufacturer.keyword"
          }
        },
        "avg_vendor_spend": {
          "bucket_script": {
            "buckets_path": {
              "sales": "total_sales",
              "vendors": "vendor_count"
            },
            "script": "params.sales / params.vendors",
            "format": "$#,###.00"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

聚合返回格式化的月度平均供应商支出：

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
      "value": 4675,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "sales_per_month": {
      "buckets": [
        {
          "key_as_string": "2025-03-01T00:00:00.000Z",
          "key": 1740787200000,
          "doc_count": 721,
          "vendor_count": {
            "value": 21
          },
          "total_sales": {
            "value": 53468.1484375
          },
          "avg_vendor_spend": {
            "value": 2546.1023065476193,
            "value_as_string": "$2,546.10"
          }
        },
        {
          "key_as_string": "2025-04-01T00:00:00.000Z",
          "key": 1743465600000,
          "doc_count": 3954,
          "vendor_count": {
            "value": 21
          },
          "total_sales": {
            "value": 297415.98046875
          },
          "avg_vendor_spend": {
            "value": 14162.665736607143,
            "value_as_string": "$14,162.67"
          }
        }
      ]
    }
  }
}
```
