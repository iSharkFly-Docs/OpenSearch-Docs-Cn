---
layout: default
title: 复合
parent: 桶聚合
nav_order: 17
redirect_from:
  - /query-dsl/aggregations/bucket/composite/
---

# 复合聚合

`composite` 聚合基于一个或多个文档字段或源创建桶。`composite` 聚合为各个源值的每种组合创建一个桶。默认情况下，结果中会省略一个或多个单独字段中具有缺失值的组合。

每个源具有以下四种聚合类型之一：

- `terms` 类型按唯一（通常是 `String`）值分组。
- `histogram` 类型按指定宽度的桶进行数值分组。
- `date_histogram` 类型按指定宽度的日期或时间范围分组。
- `geotile_grid` 类型将地理点分组到具有指定分辨率的网格中。

`composite` 聚合通过将其源键组合成桶来工作。生成的桶是有序的，包括跨源和源内：

- **跨源**：桶按聚合请求中源的顺序嵌套。
- **源内**：每个源中值的顺序决定该源的桶顺序。排序可以是字母、数字、日期时间或地理瓦片，具体取决于源类型。

考虑来自马拉松参赛者索引的这些字段：

```json
{... "city": "Albuquerque", "place": "Bronze" ...}
{... "city": "Boston",  ...}
{... "city": "Chicago", "place": "Bronze" ...}
{... "city": "Albuquerque", "place": "Gold" ...}
{... "city": "Chicago", "place": "Silver" ...}
{... "city": "Boston", "place": "Bronze" ...}
{... "city": "Chicago", "place": "Gold" ...}
```

假设请求指定源如下：

```json
    ...
    "sources": [
        { "marathon_city": { "terms": { "field": "city" }}},
        { "participant_medal": { "terms": { "field": "place" }}}
    ],
    ...
```

您必须为每个源分配一个唯一的键名。
{: .important}

生成的 `composite` 包含以下桶，按顺序排列：

```json
{ "city": "Albuquerque", "place": "Bronze" }
{ "city": "Albuquerque", "place": "Gold" }
{ "city": "Boston", "place": "Bronze" }
{ "city": "Boston", "place": "Silver" }
{ "city": "Chicago", "place": "Bronze" }
{ "city": "Chicago", "place": "Gold" }
{ "city": "Chicago", "place": "Silver" }
```

请注意，`city` 和 `place` 字段都按字母顺序排序。

## 参数

`composite` 聚合接受以下参数。

| 参数 | 必需/可选 | 数据类型  | 描述 |
| :--       | :--               | :--        | :--         |
| `sources` | 必需          | Array      | 源对象数组。有效类型为 [`terms`](#terms)、[`histogram`](#histogram)、[`date_histogram`](#date-histogram) 和 [`geotile_grid`](#geotile-grid)。 |
| `size`    | 可选          | Numeric    | 要在结果中返回的 `composite` 桶数量。默认值为 `10`。请参阅[分页复合结果](#分页复合结果)。 |
| `after` | 可选 | String | 一个键，指定从何处恢复显示分页的 `composite` 桶。请参阅[分页复合结果](#分页复合结果)。 |
| `order`   | 可选          | String     | 对于每个源，是按升序还是降序排列值。有效值为 `asc` 和 `desc`。默认值为 `asc`。 |
| `missing_bucket` | 可选    | Boolean   | 对于每个源，是否包含具有缺失值的文档。默认值为 `false`。如果设置为 `true`，OpenSearch 将包含这些文档，并提供 `null` 作为字段的键。空值在升序中排名第一。 |

有关聚合特定参数，请参阅相应的聚合文档。
{: .note}

## Terms

使用 `terms` 聚合来聚合字符串或布尔数据。有关更多信息，请参阅 [Terms 聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms/)。

您可以使用 `terms` 源为任何类型的数据创建复合桶。但是，由于 `terms` 源为每个唯一值创建桶，因此您通常会为数值数据使用 `histogram` 源。
{: .note}

以下示例请求返回 OpenSearch Dashboards 示例电子商务数据中星期几和客户性别的前 `4` 个复合桶：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "day": { "terms": { "field": "day_of_week" }}},
          { "gender": { "terms": { "field": "customer_gender" }}}
        ],
        "size": 4
      }
    }
  }
}
```
{% include copy-curl.html %}

由于此示例的数据集包含每个桶的有效数据，因此聚合为性别和星期几的每种组合生成一个桶，总共产生 14 个桶。

由于请求指定 `size` 为 `4`，因此响应包含前四个复合桶。由于源是 `terms`，桶按升序字母顺序排序，包括跨源和源内：

```json
{
  "took": 51,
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
    "composite_buckets": {
      "after_key": {
        "day": "Monday",
        "gender": "MALE"
      },
      "buckets": [
        {
          "key": {
            "day": "Friday",
            "gender": "FEMALE"
          },
          "doc_count": 399
        },
        {
          "key": {
            "day": "Friday",
            "gender": "MALE"
          },
          "doc_count": 371
        },
        {
          "key": {
            "day": "Monday",
            "gender": "FEMALE"
          },
          "doc_count": 320
        },
        {
          "key": {
            "day": "Monday",
            "gender": "MALE"
          },
          "doc_count": 259
        }
      ]
    }
  }
}
```

您可以使用响应中返回的 `after_key` 查看更多结果。请参阅下一节中的示例。

## Histogram

使用 `histogram` 源创建数值数据的复合聚合。有关更多信息，请参阅[直方图聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/histogram/)。

对于 `histogram` 源，每个 `composite` 桶键中使用的名称是键的直方图间隔中的最低值。每个源直方图间隔包含 `[lower_bound, lower_bound + interval)` 范围内的值。第一个间隔的名称是源字段中的最低值（对于升序值源）。

以下示例请求根据桶宽度分别为 `1` 和 `50`，返回 OpenSearch Dashboards 示例电子商务数据中数量和基本单价的前 `6` 个复合桶：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "quantity": { "histogram": { "field": "products.quantity", "interval": 1 }}},
          { "unit_price": { "histogram": { "field": "products.base_unit_price", "interval": 50 }}}
        ],
        "size": 6
      }
    }
  }
}
```
{% include copy-curl.html %}

聚合返回两个 `histogram` 源的前 `6` 个桶键和文档计数。与 `terms` 示例一样，桶在源字段内和跨源字段排序。但是，在这种情况下，顺序是数值的，并且基于每个直方图宽度的包含下界：

```json
{
  "took": 11,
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
    "composite_buckets": {
      "after_key": {
        "quantity": 2,
        "unit_price": 150
      },
      "buckets": [
        {
          "key": {
            "quantity": 1,
            "unit_price": 0
          },
          "doc_count": 17691
        },
        {
          "key": {
            "quantity": 1,
            "unit_price": 50
          },
          "doc_count": 5014
        },
        {
          "key": {
            "quantity": 1,
            "unit_price": 100
          },
          "doc_count": 482
        },
        {
          "key": {
            "quantity": 1,
            "unit_price": 150
          },
          "doc_count": 148
        },
        {
          "key": {
            "quantity": 1,
            "unit_price": 200
          },
          "doc_count": 32
        },
        {
          "key": {
            "quantity": 2,
            "unit_price": 150
          },
          "doc_count": 4
        }
      ]
    }
  }
}
```

每个字段的桶键是字段间隔的下界。例如，第一个 `composite` 桶的 `unit_price` 键为 `0`。

要检索接下来的 `6` 个桶，请使用响应中的 `after_key` 对象提供 `after` 参数，如下所示：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "quantity": { "histogram": { "field": "products.quantity", "interval": 1 }}},
          { "unit_price": { "histogram": { "field": "products.base_unit_price", "interval": 50 }}}
        ],
        "size": 6,
        "after": {
            "quantity": 2,
            "unit_price": 150
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

只剩下两个桶：

```json
{
  "took": 12,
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
    "composite_buckets": {
      "after_key": {
        "quantity": 2,
        "unit_price": 500
      },
      "buckets": [
        {
          "key": {
            "quantity": 2,
            "unit_price": 200
          },
          "doc_count": 8
        },
        {
          "key": {
            "quantity": 2,
            "unit_price": 500
          },
          "doc_count": 4
        }
      ]
    }
  }
}
```

## Date histogram

要创建日期范围的复合聚合，请使用 `date_histogram` 聚合。有关更多信息，请参阅[日期直方图聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/date-histogram/)。

OpenSearch 将日期（包括 `date_interval` 桶键）表示为 `long` 整数，表示 [Unix 时间](https://en.wikipedia.org/wiki/Unix_time)中自纪元以来的毫秒数。您可以使用 `format` 参数格式化日期输出。这不会改变键的顺序。

OpenSearch 以 UTC 存储日期时间。您可以使用 `time_zone` 参数在不同时区显示输出结果。

以下示例请求根据桶宽度分别为 1 年和 1 天，返回 OpenSearch Dashboards 示例电子商务数据中每个售出产品创建的年份和售出日期的前 `4` 个复合桶：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "product_creation_date": { "date_histogram": { "field": "products.created_on", "calendar_interval": "1y", "format": "yyyy" }}},
          { "order_date": { "date_histogram": { "field": "order_date", "calendar_interval": "1d", "format": "yyyy-MM-dd" }}}
        ],
        "size": 4
      }
    }
  }
}
```
{% include copy-curl.html %}

聚合返回格式化的基于日期的桶键和计数。对于 `date_interval` 复合聚合，字段排序按日期：

```json
{
  "took": 21,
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
    "composite_buckets": {
      "after_key": {
        "product_creation_date": "2016",
        "order_date": "2025-02-23"
      },
      "buckets": [
        {
          "key": {
            "product_creation_date": "2016",
            "order_date": "2025-02-20"
          },
          "doc_count": 146
        },
        {
          "key": {
            "product_creation_date": "2016",
            "order_date": "2025-02-21"
          },
          "doc_count": 153
        },
        {
          "key": {
            "product_creation_date": "2016",
            "order_date": "2025-02-22"
          },
          "doc_count": 143
        },
        {
          "key": {
            "product_creation_date": "2016",
            "order_date": "2025-02-23"
          },
          "doc_count": 140
        }
      ]
    }
  }
}
```

## Geotile grid

使用 `geotile_grid` 源将 `geo_point` 值聚合到表示地图瓦片的桶中。与其他复合聚合源一样，默认情况下，结果仅包含包含数据的桶。有关更多信息，请参阅[地理瓦片网格聚合]({{site.url}}{{site.baseurl}}/aggregations/bucket/geotile-grid/)。

每个单元对应一个[地图瓦片](https://en.wikipedia.org/wiki/Tiled_web_map)。单元标签使用 `{zoom}/{x}/{y}` 格式。

以下示例请求返回精度为 `8` 的 `geoip.location` 字段中包含位置的前 `6` 个瓦片：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "tile": { "geotile_grid": { "field": "geoip.location", "precision": 8 } } }
        ],
        "size": 6
      }
    }
  }
}
```
{% include copy-curl.html %}

聚合返回指定的 `geo_tiles` 和点计数：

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
    "composite_buckets": {
      "after_key": {
        "tile": "8/122/104"
      },
      "buckets": [
        {
          "key": {
            "tile": "8/43/102"
          },
          "doc_count": 310
        },
        {
          "key": {
            "tile": "8/75/96"
          },
          "doc_count": 896
        },
        {
          "key": {
            "tile": "8/75/124"
          },
          "doc_count": 178
        },
        {
          "key": {
            "tile": "8/122/104"
          },
          "doc_count": 408
        }
      ]
    }
  }
}
```

## 组合源

您可以组合两个或多个不同类型的源。

以下示例请求返回由三种不同源类型组成的桶：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "order_date": { "date_histogram": { "field": "order_date", "calendar_interval": "1M", "format": "yyyy-MM" }}},
          { "gender": { "terms": { "field": "customer_gender" }}},          
          { "unit_price": { "histogram": { "field": "products.base_unit_price", "interval": 200 }}}
        ],
        "size": 10
      }
    }
  }
}
```

聚合返回混合类型的 `composite` 桶和文档计数：

```json
{
  "took": 11,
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
    "composite_buckets": {
      "after_key": {
        "order_date": "2025-03",
        "gender": "MALE",
        "unit_price": 200
      },
      "buckets": [
        {
          "key": {
            "order_date": "2025-02",
            "gender": "FEMALE",
            "unit_price": 0
          },
          "doc_count": 1517
        },
        {
          "key": {
            "order_date": "2025-02",
            "gender": "MALE",
            "unit_price": 0
          },
          "doc_count": 1369
        },
        {
          "key": {
            "order_date": "2025-02",
            "gender": "MALE",
            "unit_price": 200
          },
          "doc_count": 6
        },
        {
          "key": {
            "order_date": "2025-02",
            "gender": "MALE",
            "unit_price": 400
          },
          "doc_count": 1
        },
        {
          "key": {
            "order_date": "2025-03",
            "gender": "FEMALE",
            "unit_price": 0
          },
          "doc_count": 3656
        },
        {
          "key": {
            "order_date": "2025-03",
            "gender": "FEMALE",
            "unit_price": 200
          },
          "doc_count": 1
        },
        {
          "key": {
            "order_date": "2025-03",
            "gender": "MALE",
            "unit_price": 0
          },
          "doc_count": 3530
        },
        {
          "key": {
            "order_date": "2025-03",
            "gender": "MALE",
            "unit_price": 200
          },
          "doc_count": 7
        }
      ]
    }
  }
}
```

## 子聚合

复合聚合与揭示 `composite` 桶中文档信息的子聚合结合使用时最有用。

以下示例请求比较 OpenSearch Dashboards 示例电子商务数据中每周每天基于性别的平均支出：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "composite_buckets": {
      "composite": {
        "sources": [
          { "weekday": { "terms": { "field": "day_of_week" }}},
          { "gender": { "terms": { "field": "customer_gender" }}}          
        ],
        "size": 6
      },
      "aggs": {
        "avg_spend": {
          "avg": { "field": "taxful_total_price" }
        }
      }
    }
  }
}
```

聚合返回前 `6` 个桶的平均 `taxful_total_price`：

```json
{
  "took": 30,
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
    "composite_buckets": {
      "after_key": {
        "weekday": "Saturday",
        "gender": "MALE"
      },
      "buckets": [
        {
          "key": {
            "weekday": "Friday",
            "gender": "FEMALE"
          },
          "doc_count": 399,
          "avg_spend": {
            "value": 71.7733395989975
          }
        },
        {
          "key": {
            "weekday": "Friday",
            "gender": "MALE"
          },
          "doc_count": 371,
          "avg_spend": {
            "value": 79.72514108827494
          }
        },
        {
          "key": {
            "weekday": "Monday",
            "gender": "FEMALE"
          },
          "doc_count": 320,
          "avg_spend": {
            "value": 72.1588623046875
          }
        },
        {
          "key": {
            "weekday": "Monday",
            "gender": "MALE"
          },
          "doc_count": 259,
          "avg_spend": {
            "value": 86.1754946911197
          }
        },
        {
          "key": {
            "weekday": "Saturday",
            "gender": "FEMALE"
          },
          "doc_count": 365,
          "avg_spend": {
            "value": 73.53236301369863
          }
        },
        {
          "key": {
            "weekday": "Saturday",
            "gender": "MALE"
          },
          "doc_count": 371,
          "avg_spend": {
            "value": 72.78092360175202
          }
        }
      ]
    }
  }
}
```

## 分页复合结果

如果请求产生的桶数量超过 `size`，则返回 `size` 个桶。在这种情况下，结果包含一个 `after_key` 对象，其中包含列表中下一个桶的键。要检索请求的接下来的 `size` 个桶，请再次发送请求，在 `after` 参数中提供 `after_key`。有关示例，请参阅 [Histogram](#histogram) 中的请求。

始终使用 `after_key` 而不是复制最后一个桶来继续分页响应。两者有时不同。
{: .important}

## 通过索引排序提高性能

要加速大型数据集上的复合聚合，您可以使用聚合源中使用的相同字段和顺序对索引进行排序。当 `index.sort.field` 和 `index.sort.order` 与复合聚合中使用的源字段和顺序匹配时，OpenSearch 可以更高效地返回结果，并使用更少的内存。虽然索引排序在索引期间会增加少量开销，但复合聚合的查询性能提升是显著的。

以下示例请求为 `my-sorted-index` 索引中的每个字段设置排序字段和排序顺序：

```json
PUT /my-sorted-index
{
  "settings": {
    "index": {
      "sort.field": ["customer_id", "timestamp"],
      "sort.order": ["asc", "desc"]
    }
  },
  "mappings": {
    "properties": {
      "customer_id": {
        "type": "keyword"
      },
      "timestamp": {
        "type": "date"
      },
      "price": {
        "type": "double"
      }
    }
  }
}
```
{% include copy-curl.html %}

以下请求在 `my-sorted-index` 索引上创建复合聚合。由于索引按 `customer_id` 升序和 `timestamp` 降序排序，并且聚合源与该排序顺序匹配，因此此查询运行更快，内存压力更小：

```json
GET /my-sorted-index/_search
{
  "size": 0,
  "aggs": {
    "my_buckets": {
      "composite": {
        "size": 1000,
        "sources": [
          { "customer": { "terms": { "field": "customer_id", "order": "asc" } } },
          { "time": { "date_histogram": { "field": "timestamp", "calendar_interval": "1d", "order": "desc" } } }
        ]
      }
    }
  }
}
```
{% include copy-curl.html %}
