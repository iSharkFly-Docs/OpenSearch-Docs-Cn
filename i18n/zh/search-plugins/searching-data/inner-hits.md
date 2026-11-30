---
layout: default
title: 检索内部命中
parent: 自定义搜索结果
has_children: false
nav_order: 60
---

# 检索内部命中

在 OpenSearch 中，当您使用[嵌套对象]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/nested/)或[父子连接]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/)执行搜索时，默认情况下会隐藏底层命中（嵌套内部对象或子文档）。您可以通过在搜索查询中使用 `inner_hits` 参数来检索内部命中。

在以下场景中使用内部命中：

- 识别哪些嵌套对象或子文档导致文档匹配，例如，包含搜索词的博客文章评论或与查询匹配的支持工单更新。
- 在一次请求中检索文档及其匹配的嵌套对象或子文档，例如，产品及其匹配的评论或职位发布及其匹配的申请。这避免了为相关文档发送单独的查询。

您还可以将 `inner_hits` 与以下功能一起使用：

  - [高亮查询匹配]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/highlight/)
  - [解释]({{site.url}}{{site.baseurl}}/api-reference/explain/)

## 嵌套对象的内部命中

嵌套对象允许您索引对象数组并在同一文档内维护它们的关系。以下示例请求使用 `inner_hits` 参数检索底层内部命中。

1. 创建带有嵌套对象的索引映射：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "user": {
            "type": "nested",
            "properties": {
              "name": { "type": "text" },
              "age": { "type": "integer" }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引数据：

    ```json
    POST /my_index/_doc/1
    {
      "group": "fans",
      "user": [
        {
          "name": "John Doe",
          "age": 28
        },
        {
          "name": "Jane Smith",
          "age": 34
        }
      ]
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 进行查询：

    ```json
    GET /my_index/_search
    {
      "query": {
        "nested": {
          "path": "user",
          "query": {
            "bool": {
              "must": [
                { "match": { "user.name": "John" } }
              ]
            }
          },
          "inner_hits": {}
        }
      }
    }
    ```
    {% include copy-curl.html %}

前面的查询搜索包含名称 John 的嵌套用户对象，并在响应的 `inner_hits` 部分返回匹配的嵌套文档：

```json
{
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 0.6931471,
    "hits" : [
      {
        "_index" : "my_index",
        "_id" : "1",
        "_score" : 0.6931471,
        "_source" : {
          "group" : "fans",
          "user" : [
            {
              "name" : "John Doe",
              "age" : 28
            },
            {
              "name" : "Jane Smith",
              "age" : 34
            }
          ]
        },
        "inner_hits" : {
          "user" : {
            "hits" : {
              "total" : {
                "value" : 1,
                "relation" : "eq"
              },
              "max_score" : 0.6931471,
              "hits" : [
                {
                  "_index" : "my_index",
                  "_id" : "1",
                  "_nested" : {
                    "field" : "user",
                    "offset" : 0
                  },
                  "_score" : 0.6931471,
                  "_source" : {
                    "name" : "John Doe",
                    "age" : 28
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
### 识别匹配的嵌套对象

嵌套对象的每个内部命中都包含一个 `_nested` 对象，用于标识匹配的嵌套对象。`field` 属性包含嵌套字段的名称，`offset` 属性包含对象在原始文档中该字段数组中的位置，从 `0` 开始。在前面的响应中，`offset` 为 `0` 表示内部命中是 `user` 数组中的第一个对象。由于内部命中按分数或您指定的排序顺序排序，内部命中的顺序通常与文档中对象的顺序不同，因此使用 `offset` 来识别原始对象。

默认情况下，每个内部命中的 `_source` 仅包含匹配的嵌套对象，而不是整个源文档。您可以使用[源过滤]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#using-source-filtering)更改返回的字段，禁用内部命中的 `_source`，或通过在 `inner_hits` 中指定 `stored_fields` 来返回嵌套对象的[存储字段]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/store/)。

### 不带源检索嵌套内部命中

嵌套对象不会单独存储：它们的源是父文档源的一部分。要返回嵌套内部命中的 `_source`，OpenSearch 会解析父文档的源并提取匹配的对象。对每个内部命中执行此操作会增加搜索时间，特别是如果您增加搜索或 `inner_hits` 的 `size`。为了避免此成本，请禁用内部命中的 `_source`，改为从 doc values 检索字段值。

以下示例使用包含嵌套 `comments` 的 `articles` 索引。创建索引并添加文档：

```json
PUT /articles
{
  "mappings": {
    "properties": {
      "comments": {
        "type": "nested",
        "properties": {
          "author": { "type": "keyword" },
          "text": { "type": "text" },
          "reactions": {
            "type": "nested",
            "properties": {
              "user": { "type": "keyword" },
              "emoji": { "type": "keyword" }
            }
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

```json
PUT /articles/_doc/1?refresh=true
{
  "title": "Choosing a backpacking tent",
  "comments": [
    {
      "author": "ana",
      "text": "Great overview of tent weights",
      "reactions": []
    },
    {
      "author": "ben",
      "text": "Which tent survives strong wind?",
      "reactions": [
        { "user": "ana", "emoji": "thumbs_up" },
        { "user": "chen", "emoji": "heart" }
      ]
    }
  ]
}
```
{% include copy-curl.html %}

以下请求查找提到 `wind` 的评论，并仅从 doc values 返回每个匹配评论的 `author`：

```json
GET /articles/_search
{
  "_source": false,
  "query": {
    "nested": {
      "path": "comments",
      "query": {
        "match": { "comments.text": "wind" }
      },
      "inner_hits": {
        "_source": false,
        "docvalue_fields": ["comments.author"]
      }
    }
  }
}
```
{% include copy-curl.html %}

内部命中包含 `fields` 对象而不是 `_source`：

```json
"inner_hits": {
  "comments": {
    "hits": {
      "total": {
        "value": 1,
        "relation": "eq"
      },
      "max_score": 0.31506687,
      "hits": [
        {
          "_index": "articles",
          "_id": "1",
          "_nested": {
            "field": "comments",
            "offset": 1
          },
          "_score": 0.31506687,
          "fields": {
            "comments.author": [
              "ben"
            ]
          }
        }
      ]
    }
  }
}
```

### 多级嵌套对象的内部命中

如果嵌套对象包含其他嵌套对象，您可以通过在 `nested` 查询中指定完整的点分路径来返回任何级别的内部命中。以下请求返回用户 `ana` 的反应，这些反应嵌套在 `comments.reactions` 中：

```json
GET /articles/_search
{
  "_source": false,
  "query": {
    "nested": {
      "path": "comments.reactions",
      "query": {
        "term": { "comments.reactions.user": "ana" }
      },
      "inner_hits": {}
    }
  }
}
```
{% include copy-curl.html %}

内部命中以完整路径命名。每个内部命中的 `_nested` 对象包含每一级的另一个 `_nested` 对象。在此响应中，反应是第二条评论（`offset` 为 `1`）的 `reactions` 数组中的第一个对象（`offset` 为 `0`）：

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
    "max_score": 1,
    "hits": [
      {
        "_index": "articles",
        "_id": "1",
        "_score": 1,
        "inner_hits": {
          "comments.reactions": {
            "hits": {
              "total": {
                "value": 1,
                "relation": "eq"
              },
              "max_score": 1,
              "hits": [
                {
                  "_index": "articles",
                  "_id": "1",
                  "_nested": {
                    "field": "comments",
                    "offset": 1,
                    "_nested": {
                      "field": "reactions",
                      "offset": 0
                    }
                  },
                  "_score": 1,
                  "_source": {
                    "emoji": "thumbs_up",
                    "user": "ana"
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

## 父子对象的内部命中

父子连接关系允许您在同一索引内创建不同类型文档之间的关系。以下示例请求使用父子对象进行带 `inner_hits` 的搜索。

1. 创建带有父子连接字段的索引：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "my_join_field": {
            "type": "join",
            "relations": {
              "parent": "child"
            }
          },
          "text": {
            "type": "text"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引数据：

    ```json
    # 索引父文档
    PUT /my_index/_doc/1
    {
      "text": "This is a parent document",
      "my_join_field": "parent"
    }
    
    # 索引子文档
    PUT /my_index/_doc/2?routing=1
    {
      "text": "This is a child document",
      "my_join_field": {
        "name": "child",
        "parent": "1"
      }
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 进行搜索：

    ```json
    GET /my_index/_search
    {
      "query": {
        "has_child": {
          "type": "child",
          "query": {
            "match": {
              "text": "child"
            }
          },
          "inner_hits": {}
        }
      }
    }
    ```
    {% include copy-curl.html %}

前面的查询搜索具有匹配查询条件（在本例中，包含词 `"child"`）的子文档的父文档。它在响应的 `inner_hits` 部分返回匹配的子文档：

```json
{
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "my_index",
        "_id" : "1",
        "_score" : 1.0,
        "_source" : {
          "text" : "This is a parent document",
          "my_join_field" : "parent"
        },
        "inner_hits" : {
          "child" : {
            "hits" : {
              "total" : {
                "value" : 1,
                "relation" : "eq"
              },
              "max_score" : 0.6931471,
              "hits" : [
                {
                  "_index" : "my_index",
                  "_id" : "2",
                  "_score" : 0.6931471,
                  "_routing" : "1",
                  "_source" : {
                    "text" : "This is a child document",
                    "my_join_field" : {
                      "name" : "child",
                      "parent" : "1"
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

您还可以在 [`has_parent`]({{site.url}}{{site.baseurl}}/query-dsl/joining/has-parent/) 查询中指定 `inner_hits`。在这种情况下，查询返回子文档，每个子文档的内部命中包含其匹配的父文档。

## 同时使用父子连接和嵌套对象的内部命中

以下示例演示同时使用父子连接和嵌套对象与 `inner_hits`。

1. 创建具有以下映射的索引：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "my_join_field": {
            "type": "join",
            "relations": {
              "parent": "child"
            }
          },
          "text": {
            "type": "text"
          },
          "comments": {
            "type": "nested",
            "properties": {
              "user": { "type": "text" },
              "message": { "type": "text" }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引数据：

    ```json
    # 索引父文档
    PUT /my_index/_doc/1
    {
      "text": "This is a parent document",
      "my_join_field": "parent"
    }
    
    # 索引带有嵌套评论的子文档
    PUT /my_index/_doc/2?routing=1
    {
      "text": "This is a child document",
      "my_join_field": {
        "name": "child",
        "parent": "1"
      },
      "comments": [
        {
          "user": "John",
          "message": "This is a comment"
        },
        {
          "user": "Jane",
          "message": "Another comment"
        }
      ]
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 进行查询：

    ```json
    GET /my_index/_search
    {
      "query": {
        "has_child": {
          "type": "child",
          "query": {
            "nested": {
              "path": "comments",
              "query": {
                "bool": {
                  "must": [
                    { "match": { "comments.user": "John" } }
                  ]
                }
              },
              "inner_hits": {}
            }
          },
          "inner_hits": {}
        }
      }
    }
    ```
    {% include copy-curl.html %}

前面的查询搜索具有包含 John 发表的评论的子文档的父文档。指定 `inner_hits` 确保返回匹配的子文档及其嵌套评论：

```json
{
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "my_index",
        "_id" : "1",
        "_score" : 1.0,
        "_source" : {
          "text" : "This is a parent document",
          "my_join_field" : "parent"
        },
        "inner_hits" : {
          "child" : {
            "hits" : {
              "total" : {
                "value" : 1,
                "relation" : "eq"
              },
              "max_score" : 0.6931471,
              "hits" : [
                {
                  "_index" : "my_index",
                  "_id" : "2",
                  "_score" : 0.6931471,
                  "_routing" : "1",
                  "_source" : {
                    "text" : "This is a child document",
                    "my_join_field" : {
                      "name" : "child",
                      "parent" : "1"
                    },
                    "comments" : [
                      {
                        "user" : "John",
                        "message" : "This is a comment"
                      },
                      {
                        "user" : "Jane",
                        "message" : "Another comment"
                      }
                    ]
                  },
                  "inner_hits" : {
                    "comments" : {
                      "hits" : {
                        "total" : {
                          "value" : 1,
                          "relation" : "eq"
                        },
                        "max_score" : 0.6931471,
                        "hits" : [
                          {
                            "_index" : "my_index",
                            "_id" : "2",
                            "_nested" : {
                              "field" : "comments",
                              "offset" : 0
                            },
                            "_score" : 0.6931471,
                            "_source" : {
                              "message" : "This is a comment",
                              "user" : "John"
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
        }
      }
    ]
  }
}
```

## 内部命中参数

下表列出了您可以在 `inner_hits` 中为嵌套对象和父子连接关系指定的参数。

参数 | 描述
:--- | :---
`from` | 开始返回内部命中的偏移量。默认为 `0`。
`size` | 要返回的最大内部命中数。默认为 `3`。
`sort` | 内部命中的排序顺序。默认情况下，内部命中按相关性分数排序。
`name` | 响应中内部命中的自定义名称。对于区分单个查询中的多个内部命中很有用。默认情况下，名称是 `nested` 查询的嵌套 `path`、`has_child` 查询的子关系名称和 `has_parent` 查询的父关系名称。

内部命中还接受许多可以为搜索请求的命中指定的选项，包括 [`highlight`]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/highlight/)、`explain`、[源过滤]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#using-source-filtering)、[`script_fields`]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#using-scripted-fields)、[`docvalue_fields`]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-doc-value-fields)、`version` 和 `seq_no_primary_term`。嵌套对象没有分配序列号，因此 OpenSearch 会拒绝 `nested` 查询内部命中中的 `seq_no_primary_term`。

### 示例：嵌套对象的内部命中参数

1. 创建具有以下映射的索引：

    ```json
    PUT /products
    {
      "mappings": {
        "properties": {
          "product_name": { "type": "text" },
          "reviews": {
            "type": "nested",
            "properties": {
              "user": { "type": "text" },
              "comment": { "type": "text" },
              "rating": { "type": "integer" }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引数据：

    ```json
    POST /products/_doc/1
    {
      "product_name": "Smartphone",
      "reviews": [
        { "user": "Alice", "comment": "Great phone", "rating": 5 },
        { "user": "Bob", "comment": "Not bad", "rating": 3 },
        { "user": "Charlie", "comment": "Excellent", "rating": 4 }
      ]
    }
    ```
    {% include copy-curl.html %}

    ```json
    POST /products/_doc/2
    {
      "product_name": "Laptop",
      "reviews": [
        { "user": "Dave", "comment": "Very good", "rating": 5 },
        { "user": "Eve", "comment": "Good value", "rating": 4 }
      ]
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 查询并提供额外参数：

    ```json
    GET /products/_search
    {
      "query": {
        "nested": {
          "path": "reviews",
          "query": {
            "match": { "reviews.comment": "Good" }
          },
          "inner_hits": {
            "from": 0,
            "size": 2,
            "sort": [
              { "reviews.rating": { "order": "desc" } }
            ],
            "name": "top_reviews"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期结果：

```json
{
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 0.83740485,
    "hits" : [
      {
        "_index" : "products",
        "_id" : "2",
        "_score" : 0.83740485,
        "_source" : {
          "product_name" : "Laptop",
          "reviews" : [
            {
              "user" : "Dave",
              "comment" : "Very good",
              "rating" : 5
            },
            {
              "user" : "Eve",
              "comment" : "Good value",
              "rating" : 4
            }
          ]
        },
        "inner_hits" : {
          "top_reviews" : {
            "hits" : {
              "total" : {
                "value" : 2,
                "relation" : "eq"
              },
              "max_score" : null,
              "hits" : [
                {
                  "_index" : "products",
                  "_id" : "2",
                  "_nested" : {
                    "field" : "reviews",
                    "offset" : 0
                  },
                  "_score" : null,
                  "_source" : {
                    "rating" : 5,
                    "comment" : "Very good",
                    "user" : "Dave"
                  },
                  "sort" : [
                    5
                  ]
                },
                {
                  "_index" : "products",
                  "_id" : "2",
                  "_nested" : {
                    "field" : "reviews",
                    "offset" : 1
                  },
                  "_score" : null,
                  "_source" : {
                    "rating" : 4,
                    "comment" : "Good value",
                    "user" : "Eve"
                  },
                  "sort" : [
                    4
                  ]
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

### 示例：父子连接关系的内部命中参数

1. 创建具有以下映射的索引：

    ```json
    PUT /company
    {
      "mappings": {
        "properties": {
          "my_join_field": {
            "type": "join",
            "relations": {
              "employee": "task"
            }
          },
          "name": { "type": "text" },
          "description": {
            "type": "text",
            "fields": {
              "keyword": { "type": "keyword" }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引数据：

    ```json
    # 索引父文档
    PUT /company/_doc/1
    {
      "name": "Alice",
      "my_join_field": "employee"
    }
    ```
    {% include copy-curl.html %}
    
    ```json
    # 索引子文档
    PUT /company/_doc/2?routing=1
    {
      "description": "Complete the project",
      "my_join_field": {
        "name": "task",
        "parent": "1"
      }
    }
    ```
    {% include copy-curl.html %}
    
    ```json
    PUT /company/_doc/3?routing=1
    {
      "description": "Prepare the report",
      "my_join_field": {
        "name": "task",
        "parent": "1"
      }
    }
    ```
    {% include copy-curl.html %}

    ```json
    PUT /company/_doc/4?routing=1
    {
      "description": "Update project",
      "my_join_field": {
        "name": "task",
        "parent": "1"
      }
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 参数查询：

    ```json
    GET /company/_search
    {
      "query": {
        "has_child": {
          "type": "task",
          "query": {
            "match": { "description": "project" }
          },
          "inner_hits": {
            "from": 0,
            "size": 10,
            "sort": [
              { "description.keyword": { "order": "asc" } }
            ],
            "name": "related_tasks"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期结果：

```json
{
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits": [
      {
        "_index": "company",
        "_id": "1",
        "_score": 1,
        "_source": {
          "name": "Alice",
          "my_join_field": "employee"
        },
        "inner_hits": {
          "related_tasks": {
            "hits": {
              "total": {
                "value": 2,
                "relation": "eq"
              },
              "max_score": null,
              "hits": [
                {
                  "_index": "company",
                  "_id": "2",
                  "_score": null,
                  "_routing": "1",
                  "_source": {
                    "description": "Complete the project",
                    "my_join_field": {
                      "name": "task",
                      "parent": "1"
                    }
                  },
                  "sort": [
                    "Complete the project"
                  ]
                },
                {
                  "_index": "company",
                  "_id": "4",
                  "_score": null,
                  "_routing": "1",
                  "_source": {
                    "description": "Update project",
                    "my_join_field": {
                      "name": "task",
                      "parent": "1"
                    }
                  },
                  "sort": [
                    "Update project"
                  ]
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
## 下一步

- 了解[嵌套]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/nested/)或[连接]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/)字段上的[连接查询]({{site.url}}{{site.baseurl}}/query-dsl/joining/)。
