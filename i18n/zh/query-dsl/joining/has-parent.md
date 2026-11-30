---
layout: default
title: Has parent
parent: 连接查询
nav_order: 20
---

# Has parent 查询

`has_parent` 查询返回其父文档匹配特定查询的子文档。您可以使用 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型在同一索引中的文档之间建立父/子关系。

`has_parent` 查询由于执行连接操作而比其他查询慢。随着匹配父文档数量的增加，性能会下降。搜索中的每个 `has_parent` 查询都可能显著影响查询性能。如果您优先考虑速度，请避免使用此查询或尽可能限制其使用。
{: .warning}

## 示例

在运行 `has_parent` 查询之前，您的索引必须包含 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段以建立父/子关系。索引映射请求使用以下格式：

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

对于此示例，首先按照 [`has_child` 查询示例]({{site.url}}{{site.baseurl}}/query-dsl/joining/has-child/)中所述配置一个包含代表产品及其品牌的文档的索引。

要搜索父文档的子文档，请使用 `has_parent` 查询。以下查询返回由匹配查询 `economy` 的品牌制造的子文档（产品）：

```json
GET testindex1/_search
{
  "query" : {
    "has_parent": {
      "parent_type":"brand",
      "query": {
        "match" : {
          "name": "economy"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应返回该品牌制造的所有产品：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "4",
        "_score": 1,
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
        "_score": 1,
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
```

## 检索内部命中

要返回匹配查询的父文档，请提供 `inner_hits` 参数：

```json
GET testindex1/_search
{
  "query" : {
    "has_parent": {
      "parent_type":"brand",
      "query": {
        "match" : {
          "name": "economy"
        }
      },
      "inner_hits": {}
    }
  }
}
```
{% include copy-curl.html %}

响应在 `inner_hits` 字段中包含父文档：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "4",
        "_score": 1,
        "_routing": "2",
        "_source": {
          "name": "Electronic watch",
          "sales_count": 300,
          "product_to_brand": {
            "name": "product",
            "parent": "2"
          }
        },
        "inner_hits": {
          "brand": {
            "hits": {
              "total": {
                "value": 1,
                "relation": "eq"
              },
              "max_score": 1.3862942,
              "hits": [
                {
                  "_index": "testindex1",
                  "_id": "2",
                  "_score": 1.3862942,
                  "_source": {
                    "name": "Economy brand",
                    "product_to_brand": "brand"
                  }
                }
              ]
            }
          }
        }
      },
      {
        "_index": "testindex1",
        "_id": "5",
        "_score": 1,
        "_routing": "2",
        "_source": {
          "name": "Digital watch",
          "sales_count": 100,
          "product_to_brand": {
            "name": "product",
            "parent": "2"
          }
        },
        "inner_hits": {
          "brand": {
            "hits": {
              "total": {
                "value": 1,
                "relation": "eq"
              },
              "max_score": 1.3862942,
              "hits": [
                {
                  "_index": "testindex1",
                  "_id": "2",
                  "_score": 1.3862942,
                  "_source": {
                    "name": "Economy brand",
                    "product_to_brand": "brand"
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

下表列出了 `has_parent` 查询支持的所有顶级参数。

| 参数  | 必需/可选 | 描述  |
|:---|:---|:---|
| `parent_type` | 必需 | 指定 `join` 字段映射中定义的父关系名称。 |
| `query` | 必需 | 要在父文档上运行的查询。如果父文档匹配查询，则返回子文档。 |
| `ignore_unmapped` | 可选 | 指示是否忽略未映射的 `parent_type` 字段并不返回文档而不是抛出错误。当查询多个索引时可以提供此参数，其中一些可能不包含 `parent_type` 字段。默认值为 `false`。 |
| `score` | 可选 | 指示匹配父文档的相关性分数是否聚合到其子文档中。如果为 `false`，则忽略父文档的相关性分数，并为每个子文档分配等于查询的 `boost` 的相关性分数，默认为 `1`。如果为 `true`，则匹配父文档的相关性分数会聚合到其子文档的相关性分数中。默认值为 `false`。 |
| `inner_hits` | 可选 | 如果提供，则返回匹配查询的底层命中（父文档）。 |


## 排序限制

`has_parent` 查询不支持使用标准排序选项对[结果进行排序]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。如果您需要按父文档中的字段对子文档进行排序，可以使用 [`function_score` 查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/function-score/)并按子文档的分数进行排序。

对于前面的示例，首先添加一个 `customer_satisfaction` 字段，您将按此字段对属于父（品牌）文档的子文档进行排序：

```json
PUT testindex1/_doc/1
{
  "name": "Luxury watch brand",
  "product_to_brand" : "brand",
  "customer_satisfaction": 4.5
}
```
{% include copy-curl.html %}

```json
PUT testindex1/_doc/2
{
  "name": "Economy watch brand",
  "product_to_brand" : "brand",
  "customer_satisfaction": 3.9
}
```
{% include copy-curl.html %}

现在您可以根据父品牌的 `customer_satisfaction` 字段对子文档（产品）进行排序。此查询将分数乘以父文档的 `customer_satisfaction` 字段：

```json
GET testindex1/_search
{
  "query": {
    "has_parent": {
      "parent_type": "brand",
      "score": true,
      "query": {
        "function_score": {
          "script_score": {
            "script": "_score * doc['customer_satisfaction'].value"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含按最高父 `customer_satisfaction` 排序的产品：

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
      "value": 3,
      "relation": "eq"
    },
    "max_score": 4.5,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "3",
        "_score": 4.5,
        "_routing": "1",
        "_source": {
          "name": "Mechanical watch",
          "sales_count": 150,
          "product_to_brand": {
            "name": "product",
            "parent": "1"
          }
        }
      },
      {
        "_index": "testindex1",
        "_id": "4",
        "_score": 3.9,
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
        "_score": 3.9,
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
```

## 后续步骤

- 了解更多关于 [检索内部命中]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。
