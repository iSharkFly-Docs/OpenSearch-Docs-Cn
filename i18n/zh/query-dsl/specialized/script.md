---
layout: default
title: Script 查询
parent: 专用查询
nav_order: 58
---

# Script 查询

使用 `script` 查询根据使用 Painless 脚本语言编写的自定义条件过滤文档。此查询返回脚本计算结果为 `true` 的文档，从而实现无法使用标准查询表达的高级过滤逻辑。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。

`script` 查询计算成本高，应谨慎使用。仅在必要时使用，并确保启用了 `search.allow_expensive_queries`（默认为 `true`）。有关更多信息，请参阅[昂贵的查询]({{site.url}}{{site.baseurl}}/query-dsl/#expensive-queries)。
{: .important }

## 示例

创建一个名为 `products` 的索引，并具有以下映射：

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "price": { "type": "float" },
      "rating": { "type": "float" }
    }
  }
}
```
{% include copy-curl.html %}

使用以下请求索引示例文档：

```json
POST /products/_bulk
{ "index": { "_id": 1 } }
{ "title": "Wireless Earbuds", "price": 99.99, "rating": 4.5 }
{ "index": { "_id": 2 } }
{ "title": "Bluetooth Speaker", "price": 79.99, "rating": 4.8 }
{ "index": { "_id": 3 } }
{ "title": "Noise Cancelling Headphones", "price": 199.99, "rating": 4.7 }
```
{% include copy-curl.html %}

## 基本脚本查询

返回评分高于 `4.6` 的产品：

```json
POST /products/_search
{
  "query": {
    "script": {
      "script": {
        "source": "doc['rating'].value > 4.6"
      }
    }
  }
}
```
{% include copy-curl.html %}

返回的命中仅包含 `rating` 高于 `4.6` 的文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "products",
        "_id": "2",
        "_score": 1,
        "_source": {
          "title": "Bluetooth Speaker",
          "price": 79.99,
          "rating": 4.8
        }
      },
      {
        "_index": "products",
        "_id": "3",
        "_score": 1,
        "_source": {
          "title": "Noise Cancelling Headphones",
          "price": 199.99,
          "rating": 4.7
        }
      }
    ]
  }
}
```

## 参数

`script` 查询采用以下顶级参数。

| 参数       | 必需/可选 | 描述                                           |
| --------------- | ----------------- | ----------------------------------------------------- |
| `script.source` | 必需          | 计算结果为 `true` 或 `false` 的脚本代码。  |
| `script.params` | 可选          | 在脚本中引用的用户定义参数。 |

## 使用脚本参数

您可以使用 `params` 安全地注入值，利用脚本编译缓存：

```json
POST /products/_search
{
  "query": {
    "script": {
      "script": {
        "source": "doc['price'].value < params.max_price",
        "params": {
          "max_price": 100
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

返回的命中仅包含 `price` 小于 `100` 的文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "products",
        "_id": "1",
        "_score": 1,
        "_source": {
          "title": "Wireless Earbuds",
          "price": 99.99,
          "rating": 4.5
        }
      },
      {
        "_index": "products",
        "_id": "2",
        "_score": 1,
        "_source": {
          "title": "Bluetooth Speaker",
          "price": 79.99,
          "rating": 4.8
        }
      }
    ]
  }
}
```

## 组合多个条件

使用以下查询搜索 `rating` 高于 `4.5` 且 `price` 低于 `100` 的产品：

```json
POST /products/_search
{
  "query": {
    "script": {
      "script": {
        "source": "doc['rating'].value > 4.5 && doc['price'].value < 100"
      }
    }
  }
}
```
{% include copy-curl.html %}

仅返回符合要求的文档：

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "products",
        "_id": "2",
        "_score": 1,
        "_source": {
          "title": "Bluetooth Speaker",
          "price": 79.99,
          "rating": 4.8
        }
      }
    ]
  }
}
```
