---
layout: default
title: Distance feature
parent: 专用查询
nav_order: 5
has_math: true
---

# Distance feature 查询

使用 `distance_feature` 查询来提升更接近特定日期或地理点的文档的相关性。这可以帮助您在搜索结果中优先显示更新或更近的内容。例如，您可以为更近期制造的产品分配更多权重，或提升最接近用户指定位置的商品。

您可以将此查询应用于包含日期或位置数据的字段。它通常在 `bool` 查询的 `should` 子句中使用，以在不过滤结果的情况下提高相关性评分。

## 配置索引

在使用 `distance_feature` 查询之前，请确保您的索引包含以下字段类型之一：

- [`date`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/)
- [`date_nanos`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date-nanos/)
- [`geo_point`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-point/)

在此示例中，您将配置可用于运行 distance feature 查询的 `opening_date` 和 `coordinates` 字段：

```json
PUT /stores
{
  "mappings": {
    "properties": {
      "opening_date": {
        "type": "date"
      },
      "coordinates": {
        "type": "geo_point"
      }
    }
  }
}
```
{% include copy-curl.html %}

向索引添加示例文档：

```json
PUT /stores/_doc/1
{
  "store_name": "Green Market",
  "opening_date": "2025-03-10",
  "coordinates": [74.00, 40.70]
}
```
{% include copy-curl.html %}

```json
PUT /stores/_doc/2
{
  "store_name": "Fresh Foods",
  "opening_date": "2025-04-01",
  "coordinates": [73.98, 40.75]
}
```
{% include copy-curl.html %}

```json
PUT /stores/_doc/3
{
  "store_name": "City Organics",
  "opening_date": "2021-04-20",
  "coordinates": [74.02, 40.68]
}
```
{% include copy-curl.html %}

## 示例：基于新近度提升分数

以下查询搜索 `store_name` 匹配 `market` 的文档，并提升最近开业的商店：

```json
GET /stores/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "store_name": "market"
        }
      },
      "should": {
        "distance_feature": {
          "field": "opening_date",
          "origin": "2025-04-07",
          "pivot": "10d"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

```json
{
  "took": 4,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.2372394,
    "hits": [
      {
        "_index": "stores",
        "_id": "1",
        "_score": 1.2372394,
        "_source": {
          "store_name": "Green Market",
          "opening_date": "2025-03-10",
          "coordinates": [
            74,
            40.7
          ]
        }
      }
    ]
  }
}
```

### 示例：基于地理邻近度提升分数

以下查询搜索 `store_name` 匹配 `market` 的文档，并提升更接近给定原点的结果：

```json
GET /stores/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "store_name": "market"
        }
      },
      "should": {
        "distance_feature": {
          "field": "coordinates",
          "origin": [74.00, 40.71],
          "pivot": "500m"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.2910118,
    "hits": [
      {
        "_index": "stores",
        "_id": "1",
        "_score": 1.2910118,
        "_source": {
          "store_name": "Green Market",
          "opening_date": "2025-03-10",
          "coordinates": [
            74,
            40.7
          ]
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `distance_feature` 查询支持的所有顶级参数。

| 参数 | 必需/可选 | 描述 |
|-----------|-------------------|-------------|
| `field`   | 必需          | 用于计算距离的字段名称。必须是具有 `index: true`（默认）和 `doc_values: true`（默认）的 `date`、`date_nanos` 或 `geo_point` 字段。 |
| `origin`  | 必需          | 用于计算距离的原点。对于 `date` 字段使用[日期]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/)或[日期数学表达式]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/#date-math)（例如，`now-1h`），对于 `geo_point` 字段使用[地理点]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-point/)。 |
| `pivot`   | 必需          | 分数获得 `boost` 值一半的距原点的距离。对于日期字段使用时间单位（例如，`10d`），对于地理字段使用距离单位（例如，`1km`）。有关更多信息，请参阅 [Units]({{site.url}}{{site.baseurl}}/api-reference/units/)。|
| `boost`   | 可选          | 匹配文档相关性分数的乘数。必须是非负浮点数。默认值为 `1.0`。 |

## 分数计算方式

`distance_feature` 查询使用以下公式计算文档的相关性分数：

$$ \text{score} = \text{boost} \cdot \frac {\text{pivot}} {\text{pivot} + \text{distance}} $$

其中 $$\text{distance}$$ 是 `origin` 和字段值之间的绝对差。

## 跳过非竞争性命中

与其他分数修改查询（如 `function_score` 查询）不同，`distance_feature` 查询经过优化，可以在禁用总命中跟踪（`track_total_hits`）时高效地跳过非竞争性命中。
