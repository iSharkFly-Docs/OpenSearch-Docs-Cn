---
layout: default
title: 可变宽度直方图
parent: 桶聚合
nav_order: 210
---

# 可变宽度直方图聚合

`variable_width_histogram` 聚合将数值字段的值划分为目标数量的桶，其宽度适应数据。桶边界通过聚类值得出，因此值范围的密集部分被分成窄桶，而稀疏部分则由宽桶覆盖。对于分布不均匀的数据，使用此聚合，因为在 [`histogram`]({{site.url}}{{site.baseurl}}/aggregations/bucket/histogram/) 聚合中使用固定 `interval` 会产生许多几乎为空的桶或少数几个包含几乎所有文档的桶。

每个分片缓冲它收集的前 `initial_buffer` 个值，对它们进行排序，并将它们划分为等于 `shard_size` 四分之三的初始簇数。它将每个剩余值分配给最近的簇，除非该值距离所有簇的距离超过相邻簇质心之间平均距离的两倍，并且分片持有的簇数少于 `shard_size`，在这种情况下，分片开始一个新簇。协调节点从所有分片收集簇，并重复合并质心最近的两个簇，直到剩余 `buckets` 个。

## 参数

`variable_width_histogram` 聚合接受以下参数。

| 参数 | 必需/可选 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `field` | 必需 | String | 要聚合的数值字段。提供 `field` 或 `script` 之一。 |
| `buckets` | 可选 | Integer | 目标桶数量。必须大于 `0`，并且不能超过 `search.max_buckets` 设置。当值无法分成那么多簇时，响应可能包含比请求更少的桶。默认值为 `10`。 |
| `shard_size` | 可选 | Integer | 每个分片在将其结果发送到协调节点之前构建的簇数。必须大于 `1`。较大的值在每个分片上产生较小的簇，这减少了最终桶之间的重叠并更准确地放置它们的边界，但增加了分片上使用的内存和传输到协调节点的数据量。默认值为 `buckets` 乘以 `50`。 |
| `initial_buffer` | 可选 | Integer | 每个分片在计算初始簇边界之前缓冲的值数量。必须大于或等于 `buckets`。较大的缓冲区从更具代表性的数据样本中得出初始边界，但使用更多内存。默认值为 `shard_size` 乘以 `10` 和 `50000` 中的较小值。 |
| `script` | 可选 | Object | 生成要聚合的数值的脚本。提供 `field` 或 `script` 之一。 |
| `missing` | 可选 | Number | 分配给缺少目标字段的文档的值。默认情况下，忽略缺失的文档。 |
| `format` | 可选 | String | 应用于 `min`、`key` 和 `max` 的 [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在附加的 `min_as_string`、`key_as_string` 和 `max_as_string` 响应字段中返回格式化的输出。 |

## 示例

以下示例将电子商务订单总额分成五个可变宽度的桶：

```json
GET /opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "price_buckets": {
      "variable_width_histogram": {
        "field": "taxful_total_price",
        "buckets": 5
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "took": 17,
  "timed_out": false,
  "terminated_early": true,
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
    "price_buckets": {
      "buckets": [
        {
          "min": 6.98828125,
          "key": 59.14907207464146,
          "max": 105.46875,
          "doc_count": 3835
        },
        {
          "min": 105.46875,
          "key": 139.096796875,
          "max": 229.5,
          "doc_count": 800
        },
        {
          "min": 229.5,
          "key": 247.11111111111111,
          "max": 304.0,
          "doc_count": 27
        },
        {
          "min": 304.0,
          "key": 318.4,
          "max": 308.0,
          "doc_count": 5
        },
        {
          "min": 308.0,
          "key": 563.25,
          "max": 2250.0,
          "doc_count": 8
        }
      ]
    }
  }
}
```

覆盖价格范围拥挤低端的桶宽度为几十美元，而最后一个桶跨越近 $2,000 以覆盖少数最高订单。

## 示例：嵌套子聚合

与其他桶聚合一样，`variable_width_histogram` 接受子聚合。以下示例计算每个价格桶中订购的平均项数：

```json
GET /opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "price_buckets": {
      "variable_width_histogram": {
        "field": "taxful_total_price",
        "buckets": 3
      },
      "aggs": {
        "avg_quantity": {
          "avg": {
            "field": "total_quantity"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应在每个桶中包含子聚合结果：

```json
{
  "aggregations": {
    "price_buckets": {
      "buckets": [
        {
          "min": 6.98828125,
          "key": 73.45130757286513,
          "max": 246.0,
          "doc_count": 4649,
          "avg_quantity": {
            "value": 2.1559475155947516
          }
        },
        {
          "min": 246.0,
          "key": 281.9166666666667,
          "max": 370.0,
          "doc_count": 24,
          "avg_quantity": {
            "value": 2.7083333333333335
          }
        },
        {
          "min": 393.0,
          "key": 1321.5,
          "max": 2250.0,
          "doc_count": 2,
          "avg_quantity": {
            "value": 1.5
          }
        }
      ]
    }
  }
}
```

## 响应正文字段

下表列出了响应正文字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `buckets` | Array | 可变宽度桶，按 `key` 升序排序。 |
| `buckets.min` | Double | 桶的下界。 |
| `buckets.key` | Double | 桶中值的平均值。 |
| `buckets.max` | Double | 桶的上界。 |
| `buckets.doc_count` | Integer | 桶中的文档数量。 |
| `buckets.min_as_string` | String | 桶的下界，根据 `format` 格式化。仅在设置 `format` 时返回。 |
| `buckets.key_as_string` | String | 桶中值的平均值，根据 `format` 格式化。仅在设置 `format` 时返回。 |
| `buckets.max_as_string` | String | 桶的上界，根据 `format` 格式化。仅在设置 `format` 时返回。 |

## 限制

`variable_width_histogram` 聚合具有以下限制：

- 该聚合不能嵌套在收集多个桶的父聚合内部。[`terms`]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms/)、[`histogram`]({{site.url}}{{site.baseurl}}/aggregations/bucket/histogram/)、[`range`]({{site.url}}{{site.baseurl}}/aggregations/bucket/range/) 或 [`filters`]({{site.url}}{{site.baseurl}}/aggregations/bucket/filters/) 父级返回以下错误：

  ```
  [variable_width_histogram] cannot be nested inside an aggregation that collects more than a single bucket.
  ```

  支持单桶父级，例如 [`filter`]({{site.url}}{{site.baseurl}}/aggregations/bucket/filter/)、[`global`]({{site.url}}{{site.baseurl}}/aggregations/bucket/global/) 和 [`nested`]({{site.url}}{{site.baseurl}}/aggregations/bucket/nested/)。
- 当该聚合具有需要文档分数的子聚合（例如 [`top_hits`]({{site.url}}{{site.baseurl}}/aggregations/metric/top-hits/)）时，该聚合不能作为 [`nested`]({{site.url}}{{site.baseurl}}/aggregations/bucket/nested/) 聚合的子级运行。此组合返回错误。
- 不支持 `keyed` 参数，因此桶始终作为数组返回。
- `min` 和 `max` 界限是近似的。在合并簇时，如果两个簇的质心相距很远，OpenSearch 可以将边界重叠的两个簇保留为单独的桶。然后，它将两个桶之间的边界设置为重叠的中点，因此边界不一定是数据中存在的值，并且较低的桶包含的值多于其边界指示的值，而较高的桶包含的值较少。以这种方式降低桶的 `max` 可以将其置于桶自己的 `key` 之下，`key` 是桶中值的平均值。第一个示例响应中的第四个桶报告 `key` 为 `318.4`，而 `max` 为 `308.0`，原因就在于此。此合并步骤在单分片索引以及多分片索引上运行。
- 桶不是连续的。每个桶的边界是它持有的最小值和最大值，因此数据中的间隙显示为相邻桶之间的间隙。在子聚合示例响应中，一个桶在 `370.0` 结束，下一个桶在 `393.0` 开始。
- 桶边界对异常值敏感。少数极端值将桶延伸到很宽的数据范围：第一个示例响应中的最后一个桶跨越 `308.0` 到 `2250.0` 以保存 8 个订单。
- 桶边界取决于每个分片收集值的顺序，因此即使值分布保持不变，它们也可能随着段合并或添加文档而改变。
