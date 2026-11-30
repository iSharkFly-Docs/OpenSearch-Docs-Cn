---
layout: default
title: 过滤结果
parent: 自定义搜索结果
nav_order: 36
---

# 过滤搜索结果

您可以使用不同的方法过滤搜索，每种方法都适用于特定场景。您可以在查询级别应用过滤器，使用 `boolean` 查询子句以及 `post_filter` 和 `aggregation` 级别过滤器，如下所示：

- **查询级别过滤：**应用 `boolean` 查询过滤子句来过滤搜索命中和聚合，例如将结果缩小到特定类别或品牌。
- **后置过滤：**使用 `post_filter` 根据用户选择优化搜索命中，同时保留所有聚合选项。
- **聚合级别过滤：**根据选定的过滤器调整特定聚合，而不影响其他聚合。

## 使用布尔查询进行查询级别过滤

使用带有过滤子句的 `boolean` 查询将过滤器应用于搜索命中和聚合。例如，如果购物者从 `BrandA` 搜索 `smartphones`，布尔查询可以将结果限制为仅来自 `BrandA` 的智能手机。以下步骤指导您完成查询级别过滤。

1. 创建索引 `electronics` 并使用以下请求提供映射：

```json
PUT /electronics
{
  "mappings": {
    "properties": {
      "brand": { "type": "keyword" },
      "category": { "type": "keyword" },
      "price": { "type": "float" },
      "features": { "type": "keyword" }
    }
  }
}
```
{% include copy-curl.html %}

2. 使用以下请求向 `electronics` 索引添加文档：

```json
POST /_bulk?refresh
{ "index": { "_index": "electronics", "_id": "1" } }
{ "brand": "BrandA", "category": "Smartphone", "price": 699.99, "features": ["5G", "Dual Camera"] }
{ "index": { "_index": "electronics", "_id": "2" } }
{ "brand": "BrandA", "category": "Laptop", "price": 1199.99, "features": ["Touchscreen", "16GB RAM"] }
{ "index": { "_index": "electronics", "_id": "3" } }
{ "brand": "BrandB", "category": "Smartphone", "price": 799.99, "features": ["5G", "Triple Camera"] }
```
{% include copy-curl.html %}

3. 应用 `boolean` 过滤查询以使用以下请求仅显示来自 `BrandA` 的 `smartphones`：

```json
GET /electronics/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "brand": "BrandA" }},
        { "term": { "category": "Smartphone" }}
      ]
    }
  }
}
```
{% include copy-curl.html %}

## 使用 `post-filter` 缩小结果范围同时保留聚合可见性

使用 `post_filter` 限制搜索命中，同时保留所有聚合选项。例如，如果购物者选择 `BrandA`，结果会被过滤为仅显示 `BrandA` 产品，同时在聚合中保持所有品牌选项的可见性，如以下示例请求所示：

```json
GET /electronics/_search
{
  "query": {
    "bool": {
      "filter": { "term": { "category": "Smartphone" }}
    }
  },
  "aggs": {
    "brands": {
      "terms": { "field": "brand" }
    }
  },
  "post_filter": {
    "term": { "brand": "BrandA" }
  }
}
```
{% include copy-curl.html %}

结果应在搜索命中中显示 `BrandA` 智能手机，在聚合中显示所有品牌。

要在用户应用过滤器时保持分面选项可见，请将 `post_filter` 与过滤聚合结合使用。有关更多信息，请参阅[在过滤期间维护分面选项]({{site.url}}{{site.baseurl}}/tutorials/faceted-search/#maintaining-facet-options-during-filtering)。

## 使用聚合级别过滤优化聚合

您可以使用聚合级别过滤将过滤器应用于特定聚合，而不影响它们所属的主聚合。

例如，您可以使用聚合级别过滤根据选定的品牌 `BrandA` 和 `BrandB` 过滤 `price_ranges` 聚合，而不影响主 `price_ranges` 聚合，如以下示例请求所示。这会显示与所选品牌相关的价格范围，同时还显示所有产品的总体价格范围。

```json
GET /electronics/_search
{
  "query": {
    "bool": {
      "filter": { "term": { "category": "Smartphone" }}
    }
  },
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 500 },
          { "from": 500, "to": 1000 },
          { "from": 1000 }
        ]
      }
    },
    "filtered_brands": {
      "filter": {
        "terms": { "brand": ["BrandA", "BrandB"] }
      },
      "aggs": {
        "price_ranges": {
          "range": {
            "field": "price",
            "ranges": [
              { "to": 500 },
              { "from": 500, "to": 1000 },
              { "from": 1000 }
            ]
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}
