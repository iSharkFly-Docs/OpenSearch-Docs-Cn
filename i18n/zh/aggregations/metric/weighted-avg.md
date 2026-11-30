---
layout: default
title: 加权平均
parent: 指标聚合
nav_order: 150
has_math: true
---

# 加权平均聚合

`weighted_avg` 聚合计算从文档中提取的数值的加权平均值。与每个数据点贡献相等的常规平均值不同，加权平均值根据相应的权重值为每个数据点分配不同的重要性。

加权平均值使用公式 $$ \frac{\sum_{i=1}^n \text{value}_i \cdot \text{weight}_i}{\sum_{i=1}^n \text{weight}_i} $$ 计算。

在常规平均值中，每个数据点贡献相等，这相当于为所有值分配权重 `1`。

## 参数

`weighted_avg` 聚合接受以下参数。

| 参数     | 必需/可选  | 描述 |
|---------------|----------|-------------|
| `value`       | 必需      | 定义如何获取要平均的数值。需要 `field` 或 `script`。 |
| `weight`      | 必需      | 定义如何获取每个值的权重。需要 `field` 或 `script`。 |
| `format`      | 可选       | 一个 [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 属性中返回格式化的输出。 |
| `value_type`  | 可选       | 使用脚本或未映射字段时值的类型提示。 |

您可以在 `value` 或 `weight` 中指定以下参数。

| 参数  | 必需/可选 |  描述 |
|------------|----------|-------------|
| `field`    | 可选 | 用于值或权重的文档字段。 |
| `missing`  | 可选 | 字段缺失时使用的默认值或权重。请参阅[缺失值](#缺失值)。|
| `script`   | 可选 | 提供值或权重的脚本。与 `field` 互斥。 |


## 示例

首先，创建一个索引并添加一些数据。产品 C 缺少 `rating` 和 `num_reviews` 字段：

```json
POST _bulk
{ "index": { "_index": "products" } }
{ "name": "Product A", "rating": 4.5, "num_reviews": 100 }
{ "index": { "_index": "products" } }
{ "name": "Product B", "rating": 3.8, "num_reviews": 50 }
{ "index": { "_index": "products" } }
{ "name": "Product C"}
```
{% include copy-curl.html %}

以下请求计算加权平均产品评分，其中每个产品的评分由其 `num_reviews` 加权。评论数量较多的产品对最终平均值的影响更大：

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "weighted_rating": {
      "weighted_avg": {
        "value": {
          "field": "rating"
        },
        "weight": {
          "field": "num_reviews"
        },
        "format": "#.##"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

响应包含 `weighted_rating`，计算为 `(4.5 * 100 + 3.8 * 50) / (100 + 50) = 4.27`。只有包含 `rating` 和 `num_reviews` 值的文档才包含在计算中：

```json
{
  "took": 21,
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
      "value": 3,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "weighted_rating": {
      "value": 4.266666650772095,
      "value_as_string": "4.27"
    }
  }
}
```

## 多值字段

`value` 字段可以包含每个文档的多个值，但 `weight` 字段必须恰好解析为一个值。具有多个权重的文档会导致错误。要处理多值权重字段，请使用将它们减少为单个数字的 `script`。

当文档包含多个值时，单个权重独立应用于每个值。以下示例索引 `rating` 为多值字段的文档，然后运行聚合：

```json
POST /products/_doc?refresh=true
{
  "name": "Product D",
  "rating": [1, 2, 3],
  "num_reviews": 2
}
```
{% include copy-curl.html %}

```json
GET /products/_search
{
  "size": 0,
  "query": {
    "term": { "name.keyword": "Product D" }
  },
  "aggs": {
    "weighted_rating": {
      "weighted_avg": {
        "value": {
          "field": "rating"
        },
        "weight": {
          "field": "num_reviews"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

三个值（`1`、`2` 和 `3`）每个都由 `2` 加权，结果为 `((1*2) + (2*2) + (3*2)) / (2+2+2) = 2.0`：

```json
{
  ...
  "aggregations": {
    "weighted_rating": {
      "value": 2.0
    }
  }
}
```

## 使用脚本

您可以为值、权重或两者提供脚本，以动态计算派生量。以下示例在计算加权平均值之前为每个评分和权重添加 `1`：

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "weighted_rating": {
      "weighted_avg": {
        "value": {
          "script": "if (doc['rating'].size() == 0) return 0; return doc['rating'].value + 1"
        },
        "weight": {
          "script": "if (doc['num_reviews'].size() == 0) return 0; return doc['num_reviews'].value + 1"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 缺失值

默认情况下，缺少 `value` 字段的文档将从计算中排除。缺少 `weight` 字段的文档仍然包括在内，隐式权重为 `1`。

`missing` 参数通过为缺少字段的文档指定替代值来覆盖这些默认值。以下示例为缺少这些字段的文档分配默认评分 `3.0` 和默认评论计数 `1`：

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "weighted_rating": {
      "weighted_avg": {
        "value": {
          "field": "rating",
          "missing": 3.0
        },
        "weight": {
          "field": "num_reviews",
          "missing": 1
        },
        "format": "#.##"
      }
    }
  }
}
```
{% include copy-curl.html %}

应用缺失值后，加权平均值计算为 `(4.5 * 100 + 3.8 * 50 + 3.0 * 1) / (100 + 50 + 1) = 4.26`：

```json
{
  ...
  "aggregations": {
    "weighted_rating": {
      "value": 4.258278129906055,
      "value_as_string": "4.26"
    }
  }
}
```
