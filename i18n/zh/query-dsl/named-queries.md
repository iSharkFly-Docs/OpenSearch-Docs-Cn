---
layout: default
title: 命名查询
nav_order: 77
---

# 命名查询

任何查询子句都可以包含一个 `_name` 参数来为其分配标签。当文档匹配时，响应会包含一个 `matched_queries` 数组，列出所有对匹配有贡献的查询子句的名称。这对于识别复杂查询中匹配给定文档的部分非常有用。

## 示例

以下查询在 `bool` 查询中使用两个命名的 `match` 子句。每个子句都有一个 `_name` 来标识它：

```json
GET opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 2,
  "_source": ["products.product_name", "customer_full_name"],
  "query": {
    "bool": {
      "should": [
        {"match": {"products.product_name": {"query": "shirt", "_name": "shirt_query"}}},
        {"match": {"products.product_name": {"query": "dress", "_name": "dress_query"}}}
      ]
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

每个命中中的 `matched_queries` 数组显示哪些命名子句匹配了该文档：

```json
{
  "took": 16,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1746,
      "relation": "eq"
    },
    "max_score": 1.8150847,
    "hits": [
      {
        "_index": "opensearch_dashboards_sample_data_ecommerce",
        "_id": "aoN5u50BpPQaFxRehbyq",
        "_score": 1.8150847,
        "_source": {
          "customer_full_name": "Stephanie Reyes",
          "products": [
            {
              "product_name": "Shirt - black/white"
            },
            {
              "product_name": "Cocktail dress / Party dress - navy"
            }
          ]
        },
        "matched_queries": [
          "shirt_query",
          "dress_query"
        ]
      },
      {
        "_index": "opensearch_dashboards_sample_data_ecommerce",
        "_id": "fYN5u50BpPQaFxRehLqd",
        "_score": 1.6545942,
        "_source": {
          "customer_full_name": "Clarice Daniels",
          "products": [
            {
              "product_name": "Summer dress - grey"
            },
            {
              "product_name": "Shirt - black/white"
            }
          ]
        },
        "matched_queries": [
          "shirt_query",
          "dress_query"
        ]
      }
    ]
  }
}
```

## 响应正文字段

下表列出了命名查询特有的响应字段。

| 字段 | 描述 |
| :--- | :--- |
| `matched_queries` | 一个字符串数组，列出所有匹配此文档的查询子句的 `_name` 值。仅在至少有一个命名子句匹配时才存在。 |
