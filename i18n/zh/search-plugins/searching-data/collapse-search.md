---
layout: default
title: 折叠搜索结果
parent: 自定义搜索结果
nav_order: 40
redirect_from:
  - /search-plugins/collapse-search/
---

# 折叠搜索结果

`collapse` 参数按特定字段值对搜索结果进行分组。这仅返回每个组内的顶部文档，有助于通过消除重复项来减少冗余。

`collapse` 参数要求被折叠的字段是 `keyword` 或 `numeric` 类型，启用了 [doc values]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/doc-values/)，并且每个文档中只包含单个值。如果任何匹配的文档在该字段中包含多个值，OpenSearch 会拒绝折叠搜索。

您不能在[滚动]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#scroll-search)搜索中使用 `collapse`，也不能与 [`rescore`]({{site.url}}{{site.baseurl}}/query-dsl/rescore/) 一起使用。OpenSearch 会拒绝这些请求。要对折叠结果进行分页，请使用 [`search_after`](#使用-search_after-折叠)。
{: .note}

---

## 折叠搜索结果

要向索引填充数据，请定义索引映射和一个作为 `keyword` 索引的 `item` 字段。以下示例请求向您展示如何定义索引映射、填充索引，然后搜索它。

#### 定义索引映射

```json
PUT /bakery-items
{
  "mappings": {
    "properties": {
      "item": {
        "type": "keyword"
      },
      "category": {
        "type": "keyword"
      },
      "price": {
        "type": "float"
      },
      "baked_date": {
        "type": "date"
      }
    }
  }
}
```

#### 填充索引

```json
POST /bakery-items/_bulk
{ "index": {} }
{ "item": "Chocolate Cake", "category": "cakes", "price": 15, "baked_date": "2023-07-01T00:00:00Z" }
{ "index": {} }
{ "item": "Chocolate Cake", "category": "cakes", "price": 18, "baked_date": "2023-07-04T00:00:00Z" }
{ "index": {} }
{ "item": "Vanilla Cake", "category": "cakes", "price": 12, "baked_date": "2023-07-02T00:00:00Z" }
```

#### 搜索索引，返回所有结果

```json
GET /bakery-items/_search
{
  "query": {
    "match": {
      "category": "cakes"
    }
  },
  "sort": ["price"]
}
```

此查询返回未折叠的搜索结果，显示所有文档，包括"Chocolate Cake"的两个条目。

#### 搜索索引并折叠结果

要按 `item` 字段对搜索结果进行分组并按 `price` 排序，可以使用以下查询：

**折叠的 `item` 字段搜索结果**

```json
GET /bakery-items/_search
{
  "query": {
    "match": {
      "category": "cakes"
    }
  },
  "collapse": {
    "field": "item"
  },
  "sort": ["price"]
}
```

**响应**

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
      "value": 3,
      "relation": "eq"
    },
    "max_score": null,
    "hits": [
      {
        "_index": "bakery-items",
        "_id": "mISga5EB2HLDXHkv9kAr",
        "_score": null,
        "_source": {
          "item": "Vanilla Cake",
          "category": "cakes",
          "price": 12,
          "baked_date": "2023-07-02T00:00:00Z"
        },
        "fields": {
          "item": [
            "Vanilla Cake"
          ]
        },
        "sort": [
          12
        ]
      },
      {
        "_index": "bakery-items",
        "_id": "loSga5EB2HLDXHkv9kAr",
        "_score": null,
        "_source": {
          "item": "Chocolate Cake",
          "category": "cakes",
          "price": 15,
          "baked_date": "2023-07-01T00:00:00Z"
        },
        "fields": {
          "item": [
            "Chocolate Cake"
          ]
        },
        "sort": [
          15
        ]
      }
    ]
  }
}
```

折叠的搜索结果将只显示一个"Chocolate Cake"条目，演示了 `collapse` 参数如何减少冗余。

`collapse` 参数仅影响顶部搜索结果，不会改变任何聚合结果。响应中显示的命中总数反映了应用参数之前的所有匹配文档，包括重复项。但是，响应不会指示操作形成的唯一组的确切数量。

---

## 使用 search_after 折叠

`from` 和 `size` 参数适用于折叠的组，因此您可以使用它们在组之间进行分页。例如，将 `from` 设置为 `1`，`size` 设置为 `2`，搜索将跳过第一组并返回第二组和第三组。您还可以使用 `search_after` 参数对折叠的搜索结果进行分页。折叠字段和排序字段必须相同，且只能指定一个排序字段。

以下示例展示如何将 `collapse` 与 `search_after` 一起使用：

```json
GET /bakery-items/_search
{
  "query": {
    "match": {
      "category": "cakes"
    }
  },
  "collapse": {
    "field": "item"
  },
  "sort": [
    {
      "item": "asc"
    }
  ],
  "search_after": ["Chocolate Cake"]
}
```
{% include copy-curl.html %}

## 展开折叠结果

您可以使用 `inner_hits` 属性展开每个折叠的顶部命中。有关可以在 `inner_hits` 中指定的所有选项，请参阅[内部命中]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。

以下示例请求应用 `inner_hits` 来检索每种蛋糕类型的最低价格和最新商品：

```json
GET /bakery-items/_search
{
  "query": {
    "match": {
      "category": "cakes"
    }
  },
  "collapse": {
    "field": "item",
    "inner_hits": [
      {
        "name": "cheapest_items",
        "size": 1,
        "sort": ["price"]
      },
      {
        "name": "newest_items",
        "size": 1,
        "sort": [{ "baked_date": "desc" }]
      }
    ]
  },
  "sort": ["price"]
}

```

### 每个折叠命中的多个内部命中

要为每个折叠结果获取多组内部命中，您可以为每组设置不同的条件。例如，让我们请求每个烘焙商品的三个最新商品：

```json
GET /bakery-items/_search
{
  "query": {
    "match": {
      "category": "cakes"
    }
  },
  "collapse": {
    "field": "item",
    "inner_hits": [
      {
        "name": "cheapest_items",
        "size": 1,
        "sort": ["price"]
      },
      {
        "name": "newest_items",
        "size": 3,
        "sort": [{ "baked_date": "desc" }]
      }
    ]
  },
  "sort": ["price"]
}
```

此查询搜索 `cakes` 类别中的文档，并按 `item_name` 字段对搜索结果进行分组。对于每个 `item_name`，它检索前三个最低价格的商品和前三个最新商品，按 `baked_date` 降序排序。

您可以通过为响应中每个折叠命中对应的每个内部命中请求发送额外查询来展开组。如果组或内部命中请求太多，这可能会显著减慢过程。可以使用 `max_concurrent_group_searches` 请求参数来控制此阶段允许的最大并发搜索数。默认值基于数据节点数和默认搜索线程池大小。

### 二级折叠

您还可以通过在 `inner_hits` 中指定 `collapse` 对象来折叠每个组的内部命中。这将返回两个字段每种组合的顶部文档。为了演示，向 `bakery-items` 索引添加两种饼干：

```json
POST /bakery-items/_bulk?refresh=true
{ "index": {} }
{ "item": "Oatmeal Cookie", "category": "cookies", "price": 3, "baked_date": "2023-07-03T00:00:00Z" }
{ "index": {} }
{ "item": "Oatmeal Cookie", "category": "cookies", "price": 4, "baked_date": "2023-07-05T00:00:00Z" }
{ "index": {} }
{ "item": "Sugar Cookie", "category": "cookies", "price": 2, "baked_date": "2023-07-05T00:00:00Z" }
```
{% include copy-curl.html %}

以下请求按 `category` 折叠结果，并在每个类别内按 `item` 折叠内部命中。结果是每个类别包含其每个商品的最便宜文档：

```json
GET /bakery-items/_search
{
  "_source": ["item", "price"],
  "sort": ["price"],
  "collapse": {
    "field": "category",
    "inner_hits": {
      "name": "cheapest_per_item",
      "size": 3,
      "_source": ["item", "price"],
      "sort": ["price"],
      "collapse": {
        "field": "item"
      }
    }
  }
}
```
{% include copy-curl.html %}

在响应中，`cookies` 组包含每种饼干的一个文档，`cakes` 组包含每种蛋糕的一个文档。更贵的 `Oatmeal Cookie` 和 `Chocolate Cake` 文档被省略：

```json
{
  ...
  "hits": {
    ...
    "hits": [
      {
        ...
        "_source": {
          "item": "Sugar Cookie",
          "price": 2
        },
        "fields": {
          "category": [
            "cookies"
          ]
        },
        "inner_hits": {
          "cheapest_per_item": {
            "hits": {
              ...
              "hits": [
                {
                  ...
                  "_source": {
                    "item": "Sugar Cookie",
                    "price": 2
                  },
                  "fields": {
                    "item": [
                      "Sugar Cookie"
                    ]
                  }
                },
                {
                  ...
                  "_source": {
                    "item": "Oatmeal Cookie",
                    "price": 3
                  },
                  "fields": {
                    "item": [
                      "Oatmeal Cookie"
                    ]
                  }
                }
              ]
            }
          }
        }
      },
      {
        ...
        "_source": {
          "item": "Vanilla Cake",
          "price": 12
        },
        "fields": {
          "category": [
            "cakes"
          ]
        },
        "inner_hits": {
          "cheapest_per_item": {
            "hits": {
              ...
              "hits": [
                {
                  ...
                  "_source": {
                    "item": "Vanilla Cake",
                    "price": 12
                  },
                  "fields": {
                    "item": [
                      "Vanilla Cake"
                    ]
                  }
                },
                {
                  ...
                  "_source": {
                    "item": "Chocolate Cake",
                    "price": 15
                  },
                  "fields": {
                    "item": [
                      "Chocolate Cake"
                    ]
                  }
                }
              ]
            }
          }
        }
      }
    ]
  }
}
```

二级 `collapse` 对象不能包含 `inner_hits`，因此您不能将结果折叠超过两级。
