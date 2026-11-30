---
layout: default
title: Has child
parent: 连接查询
nav_order: 10
---

# Has child 查询

`has_child` 查询返回其子文档匹配特定查询的父文档。您可以使用 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型在同一索引中的文档之间建立父/子关系。

`has_child` 查询由于执行连接操作而比其他查询慢。随着指向不同父文档的匹配子文档数量增加，性能会下降。搜索中的每个 `has_child` 查询都可能显著影响查询性能。如果您优先考虑速度，请避免使用此查询或尽可能限制其使用。
{: .warning}

## 示例

在运行 `has_child` 查询之前，您的索引必须包含 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段以建立父/子关系。索引映射请求使用以下格式：

```json
PUT /example_index
{
  "mappings": {
    "properties": {
      "relationship_field": {
        "type": "join",
        "relations": {
          "parent_doc": "child_doc"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

在此示例中，您将配置一个包含代表产品及其品牌的文档的索引。

首先，创建索引并在 `brand` 和 `product` 之间建立父/子关系：

```json
PUT testindex1
{
  "mappings": {
    "properties": {
      "product_to_brand": { 
        "type": "join",
        "relations": {
          "brand": "product" 
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

索引两个父（品牌）文档：

```json
PUT testindex1/_doc/1
{
  "name": "Luxury brand",
  "product_to_brand" : "brand" 
}
```
{% include copy-curl.html %}

```json
PUT testindex1/_doc/2
{
  "name": "Economy brand",
  "product_to_brand" : "brand" 
}
```
{% include copy-curl.html %}

索引三个子（产品）文档：

```json
PUT testindex1/_doc/3?routing=1
{
  "name": "Mechanical watch",
  "sales_count": 150,
  "product_to_brand": {
    "name": "product", 
    "parent": "1" 
  }
}
```
{% include copy-curl.html %}

```json
PUT testindex1/_doc/4?routing=2
{
  "name": "Electronic watch",
  "sales_count": 300,
  "product_to_brand": {
    "name": "product", 
    "parent": "2" 
  }
}
```
{% include copy-curl.html %}

```json
PUT testindex1/_doc/5?routing=2
{
  "name": "Digital watch",
  "sales_count": 100,
  "product_to_brand": {
    "name": "product", 
    "parent": "2" 
  }
}
```
{% include copy-curl.html %}

要搜索子文档的父文档，请使用 `has_child` 查询。以下查询返回生产手表的父文档（品牌）：

```json
GET testindex1/_search
{
  "query" : {
    "has_child": {
      "type":"product",
      "query": {
        "match" : {
            "name": "watch"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应返回两个品牌：

```json
{
  "took": 15,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "1",
        "_score": 1,
        "_source": {
          "name": "Luxury brand",
          "product_to_brand": "brand"
        }
      },
      {
        "_index": "testindex1",
        "_id": "2",
        "_score": 1,
        "_source": {
          "name": "Economy brand",
          "product_to_brand": "brand"
        }
      }
    ]
  }
}
```

## 检索内部命中

要返回匹配查询的子文档，请提供 `inner_hits` 参数：

```json
GET testindex1/_search
{
  "query" : {
    "has_child": {
      "type":"product",
      "query": {
        "match" : {
            "name": "watch"
        }
      },
      "inner_hits": {}
    }
  }
}
```
{% include copy-curl.html %}

响应在 `inner_hits` 字段中包含子文档：

```json
{
  "took": 52,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "1",
        "_score": 1,
        "_source": {
          "name": "Luxury brand",
          "product_to_brand": "brand"
        },
        "inner_hits": {
          "product": {
            "hits": {
              "total": {
                "value": 1,
                "relation": "eq"
              },
              "max_score": 0.53899646,
              "hits": [
                {
                  "_index": "testindex1",
                  "_id": "3",
                  "_score": 0.53899646,
                  "_routing": "1",
                  "_source": {
                    "name": "Mechanical watch",
                    "sales_count": 150,
                    "product_to_brand": {
                      "name": "product",
                      "parent": "1"
                    }
                  }
                }
              ]
            }
          }
        }
      },
      {
        "_index": "testindex1",
        "_id": "2",
        "_score": 1,
        "_source": {
          "name": "Economy brand",
          "product_to_brand": "brand"
        },
        "inner_hits": {
          "product": {
            "hits": {
              "total": {
                "value": 2,
                "relation": "eq"
              },
              "max_score": 0.53899646,
              "hits": [
                {
                  "_index": "testindex1",
                  "_id": "4",
                  "_score": 0.53899646,
                  "_routing": "2",
                  "_source": {
                    "name": "Electronic watch",
                    "sales_count": 300,
                    "product_to_brand": {
                      "name": "product",
                      "parent": "2"
                    }
                  }
                },
                {
                  "_index": "testindex1",
                  "_id": "5",
                  "_score": 0.53899646,
                  "_routing": "2",
                  "_source": {
                    "name": "Digital watch",
                    "sales_count": 100,
                    "product_to_brand": {
                      "name": "product",
                      "parent": "2"
                    }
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

有关检索内部命中的更多信息，请参阅 [Inner hits]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。

## 参数

下表列出了 `has_child` 查询支持的所有顶级参数。

| 参数  | 必需/可选 | 描述  |
|:---|:---|:---|
| `type` | 必需 | 指定 `join` 字段映射中定义的子关系名称。 |
| `query` | 必需 | 要在子文档上运行的查询。如果子文档匹配查询，则返回父文档。 |
| `ignore_unmapped` | 可选 | 指示是否忽略未映射的 `type` 字段并不返回文档而不是抛出错误。当查询多个索引时可以提供此参数，其中一些可能不包含 `type` 字段。默认值为 `false`。 |
| `max_children` | 可选 | 父文档的最大匹配子文档数。如果超过，父文档将从搜索结果中排除。 |
| `min_children` | 可选 | 父文档包含在结果中所需的最小匹配子文档数。如果不满足，父文档将被排除。默认值为 `1`。|
| `score_mode` | 可选 | 定义匹配子文档的分数如何影响父文档的分数。有效值为：<br> - `none`：忽略子文档的相关性分数，并为父文档分配 `0` 分。<br> - `avg`：使用所有匹配子文档的平均相关性分数。<br> - `max`：将匹配子文档的最高相关性分数分配给父文档。<br> - `min`：将匹配子文档的最低相关性分数分配给父文档。<br> - `sum`：对所有匹配子文档的相关性分数求和。<br> 默认值为 `none`。 |
| `inner_hits` | 可选 | 如果提供，则返回匹配查询的底层命中（子文档）。 |


## 排序限制

`has_child` 查询不支持使用标准排序选项对[结果进行排序]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。如果您需要按子文档中的字段对父文档进行排序，可以使用 [`function_score` 查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/function-score/)并按父文档的分数进行排序。

在前面的示例中，您可以根据子产品的 `sales_count` 对父文档（品牌）进行排序。此查询将分数乘以子文档的 `sales_count` 字段，并将匹配子文档的最高相关性分数分配给父文档：

```json
GET testindex1/_search
{
  "query": {
    "has_child": {
      "type": "product",
      "query": {
        "function_score": {
          "script_score": {
            "script": "_score * doc['sales_count'].value"
          }
        }
      },
      "score_mode": "max"
    }
  }
}
```
{% include copy-curl.html %}

响应包含按最高子 `sales_count` 排序的品牌：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 300,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "2",
        "_score": 300,
        "_source": {
          "name": "Economy brand",
          "product_to_brand": "brand"
        }
      },
      {
        "_index": "testindex1",
        "_id": "1",
        "_score": 150,
        "_source": {
          "name": "Luxury brand",
          "product_to_brand": "brand"
        }
      }
    ]
  }
}
```

## 后续步骤

- 了解更多关于 [检索内部命中]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。
