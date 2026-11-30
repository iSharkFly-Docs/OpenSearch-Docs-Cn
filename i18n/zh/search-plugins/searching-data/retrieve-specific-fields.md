---
layout: default
parent: 自定义搜索结果
title: 检索特定字段
nav_order: 50
---

# 检索特定字段

当您在 OpenSearch 中运行基本搜索时，默认情况下，索引期间使用的原始 JSON 对象也会在响应中的 `_source` 对象中为每个命中返回。这可能导致大量数据通过网络传输，增加延迟和成本。有几种方法可以将响应限制为仅需要的信息。

<!-- vale off -->
## 禁用 _source
<!-- vale on -->
您可以在搜索请求中将 `_source` 设置为 `false` 以从响应中排除 `_source` 字段：

```json
GET /index1/_search
{
    "_source": false,
    "query": {
        "match_all": {}
  }
}
```
{% include copy-curl.html %}

由于在前面的搜索中没有选择任何字段，检索的命中将仅包含命中的 `_index`、`_id` 和 `_score`：

```json
{
  "hits" : {
    "total" : {
      "value" : 2,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "index1",
        "_id" : "41",
        "_score" : 1.0
      },
      {
        "_index" : "index1",
        "_id" : "51",
        "_score" : 1.0
      }
    ]
  }
}
```

也可以在索引映射中使用以下配置禁用 `_source`：

```json
"mappings": {
  "_source": {
    "enabled": false
  }
}
```

<!-- vale off -->
如果在索引映射中禁用了 `_source`，[使用 doc value 字段搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-doc-value-fields)和[使用存储字段搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-stored-fields)变得非常有用。
<!-- vale on -->

## 指定要检索的字段

您可以在 `fields` 参数中列出要检索的字段。也接受通配符模式：

```json
GET /index1/_search
{
    "_source": false,
    "fields": ["age", "nam*"],
    "query": {
        "match_all": {}
  }
}
```
{% include copy-curl.html %}

响应包含 `name` 和 `age` 字段：

```json
{
  "hits" : {
    "total" : {
      "value" : 2,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "index1",
        "_id" : "41",
        "_score" : 1.0,
        "fields" : {
          "name" : [
            "John Doe"
          ],
          "age" : [
            30
          ]
        }
      },
      {
        "_index" : "index1",
        "_id" : "51",
        "_score" : 1.0,
        "fields" : {
          "name" : [
            "Jane Smith"
          ],
          "age" : [
            25
          ]
        }
      }
    ]
  }
}
```

### 使用自定义格式提取字段

您还可以使用对象表示法对所选字段应用自定义格式。

如果您有以下文档：

```json
{
  "_index": "my_index",
  "_type": "_doc",
  "_id": "1",
  "_source": {
    "title": "Document 1",
    "date": "2023-07-04T12:34:56Z"
  }
}
```

那么您可以使用 `fields` 参数和自定义格式进行查询：

```json
GET /my_index/_search
{
  "query": {
    "match_all": {}
  },
  "fields": [
    {
      "field": "date",
      "format": "yyyy-MM-dd"
    }
  ],
  "_source": false
}
```
{% include copy-curl.html %}

此外，您可以在 `fields` 参数中使用[多字段]({{site.url}}{{site.baseurl}}/query-dsl/full-text/multi-match/#most-fields)和[字段别名]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/alias/)，因为它同时查询文档 `_source` 和索引的 `_mappings`。

## 使用 doc value 字段搜索

要从索引中检索特定字段，您还可以使用 `docvalue_fields` 参数。与 `fields` 参数相比，此参数的工作方式略有不同。它从 doc values 而不是 `_source` 字段检索信息，这对于未分析的字段（如 keyword、date 和 numeric 字段）更高效。Doc values 具有针对高效排序和聚合优化的列式存储格式。它以易于读取的方式将值存储在磁盘上。当您使用 `docvalue_fields` 时，OpenSearch 直接从这种优化的存储格式读取值。它对于检索主要用于排序、聚合和脚本中使用的字段值很有用。

因为 `text` 字段没有 doc values，OpenSearch 会拒绝对 `text` 字段的 `docvalue_fields` 请求，除非为该字段启用了[字段数据]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/field-data/)。如果启用了字段数据，OpenSearch 会将字段的词项加载到堆内存中的字段数据缓存中以返回它们，这会增加内存使用。返回的值是分析后的词项，例如 `["great", "tent"]`，而不是原始文本。要返回 `text` 字段的原始文本，请使用 `fields` 参数或 `_source`。
{: .warning}

以下示例演示如何使用 `docvalue_fields` 参数。


1. 创建具有以下映射的索引：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "title": { "type": "text" },
          "author": { "type": "keyword" },
          "publication_date": { "type": "date" },
          "price": { "type": "double" }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 将以下文档索引到新创建的索引中：

    ```json
    POST /my_index/_doc/1
    {
      "title": "OpenSearch Basics",
      "author": "John Doe",
      "publication_date": "2021-01-01",
      "price": 29.99
    }
    ```
    {% include copy-curl.html %}
    
    ```json
    POST /my_index/_doc/2
    {
      "title": "Advanced OpenSearch",
      "author": "Jane Smith",
      "publication_date": "2022-01-01",
      "price": 39.99
    }
    ```
    {% include copy-curl.html %}

3. 仅使用 `docvalue_fields` 检索 `author` 和 `publication_date` 字段：

    ```json
    POST /my_index/_search
    {
      "_source": false,
      "docvalue_fields": ["author", "publication_date"],
      "query": {
        "match_all": {}
      }
    }
    ```
    {% include copy-curl.html %}

响应包含 `author` 和 `publication_date` 字段：

```json
{
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "fields": {
          "author": ["John Doe"],
          "publication_date": ["2021-01-01T00:00:00.000Z"]
        }
      },
      {
        "_index": "my_index",
        "_id": "2",
        "_score": 1.0,
        "fields": {
          "author": ["Jane Smith"],
          "publication_date": ["2022-01-01T00:00:00.000Z"]
        }
      }
    ]
  }
}
```
### 使用通配符和自定义格式与 doc value 字段

`docvalue_fields` 参数接受通配符模式，如 `*_date`，可匹配多个字段。要格式化返回的值，请指定包含 `field` 和 `format` 的对象。对于 `date` 字段，格式是[日期格式]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/#formats)。对于数字字段，格式是 [Java `DecimalFormat`](https://docs.oracle.com/javase/8/docs/api/java/text/DecimalFormat.html) 模式，如 `#.00`。

例如，创建一个包含订单的索引，其中包含两个日期字段和一个数字总计：

```json
PUT /orders-dv
{
  "mappings": {
    "properties": {
      "order_date": { "type": "date" },
      "ship_date": { "type": "date" },
      "total": { "type": "double" }
    }
  }
}
```
{% include copy-curl.html %}

```json
PUT /orders-dv/_doc/1?refresh=true
{
  "order_date": "2026-10-01T09:30:00Z",
  "ship_date": "2026-10-03",
  "total": 42.5
}
```
{% include copy-curl.html %}

以下请求返回两个日期字段，格式化为 `yyyy-MM-dd`，以及带两位小数的总计：

```json
GET /orders-dv/_search
{
  "_source": false,
  "docvalue_fields": [
    {
      "field": "*_date",
      "format": "yyyy-MM-dd"
    },
    {
      "field": "total",
      "format": "#.00"
    }
  ]
}
```
{% include copy-curl.html %}

响应包含格式化的值：

```json
{
  ...
  "hits": {
    ...
    "hits": [
      {
        "_index": "orders-dv",
        "_id": "1",
        "_score": 1,
        "fields": {
          "order_date": [
            "2026-10-01"
          ],
          "total": [
            "42.50"
          ],
          "ship_date": [
            "2026-10-03"
          ]
        }
      }
    ]
  }
}
```

<!-- vale off -->
### 使用 docvalue_fields 检索向量字段
<!-- vale on -->
**3.7 版本引入**
{: .label .label-purple }

您可以使用 `docvalue_fields` 而不是 `_source` 来检索 `knn_vector` 字段。这更快，因为 OpenSearch 直接从 `doc_values` 读取向量，而不是解析完整的 `_source` 文档。

从 `doc_values` 检索 `knn_vector` 字段支持所有向量数据类型（`float`、`byte` 和 `binary`）、所有压缩级别和所有 k-NN 引擎（Lucene、Faiss 和 NMSLIB）。您可以在现有索引上使用它，无需重新索引。

有关性能调优指南，请参阅[使用 doc values 检索向量]({{site.url}}{{site.baseurl}}/vector-search/performance-tuning-search/#retrieve-vectors-using-doc-values)。

支持以下输出格式。

| 格式 | 描述 |
| :--- | :--- |
| `binary`（默认） | 将向量作为 Base64 编码的小端字节字符串返回。与 `array` 格式相比，JSON 传输的吞吐量提高约 2 倍，响应负载大小减少 30-40%。 |
| `array` | 将向量作为 JSON 数字数组返回。 |

要使用 `docvalue_fields` 检索向量字段，请按照以下步骤操作：

1. 创建带有 `knn_vector` 字段的索引：

    ```json
    PUT /my_vector_index
    {
      "settings": {
        "index.knn": true
      },
      "mappings": {
        "properties": {
          "my_vector": {
            "type": "knn_vector",
            "dimension": 4
          },
          "title": {
            "type": "text"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引文档：

    ```json
    POST /my_vector_index/_doc/1
    {
      "my_vector": [1.0, 2.0, 3.0, 4.0],
      "title": "Sample document"
    }
    ```
    {% include copy-curl.html %}

3. 使用 `docvalue_fields` 检索向量，使用默认的 `binary` 格式：

    ```json
    POST /my_vector_index/_search
    {
      "_source": false,
      "docvalue_fields": ["my_vector"],
      "query": {
        "knn": {
          "my_vector": {
            "vector": [1.0, 2.0, 3.0, 4.0],
            "k": 5
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

    响应将向量作为 Base64 编码字符串返回：

    ```json
    {
      "hits": {
        "hits": [
          {
            "_id": "1",
            "_score": 1.0,
            "fields": {
              "my_vector": ["AACAPwAAAEAAAEBAAACAQA=="]
            }
          }
        ]
      }
    }
    ```

4. 要将向量作为 JSON 数字数组检索，请指定 `array` 格式：

    ```json
    POST /my_vector_index/_search
    {
      "_source": false,
      "docvalue_fields": [{"field": "my_vector", "format": "array"}],
      "query": {
        "knn": {
          "my_vector": {
            "vector": [1.0, 2.0, 3.0, 4.0],
            "k": 5
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

    响应将向量作为数字数组返回：

    ```json
    {
      "hits": {
        "hits": [
          {
            "_id": "1",
            "_score": 1.0,
            "fields": {
              "my_vector": [[1.0, 2.0, 3.0, 4.0]]
            }
          }
        ]
      }
    }
    ```

要在使用 `doc_values` 检索向量的同时从 `_source` 检索其他文档字段，请从 `_source` 中排除向量字段：

```json
POST /my_vector_index/_search
{
  "_source": {
    "excludes": ["my_vector"]
  },
  "docvalue_fields": [{"field": "my_vector", "format": "array"}],
  "query": {
    "knn": {
      "my_vector": {
        "vector": [1.0, 2.0, 3.0, 4.0],
        "k": 5
      }
    }
  }
}
```
{% include copy-curl.html %}

<!-- vale off -->
### 使用 docvalue_fields 与嵌套对象
<!-- vale on -->

在 OpenSearch 中，如果您想检索嵌套对象的 doc values，不能直接使用 `docvalue_fields` 参数，因为它会返回空数组。相反，您应该使用带有自己的 `docvalue_fields` 属性的 `inner_hits` 参数，如以下示例所示。

1. 定义索引映射：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "title": { "type": "text" },
          "author": { "type": "keyword" },
          "comments": {
            "type": "nested",
            "properties": {
              "username": { "type": "keyword" },
              "content": { "type": "text" },
              "created_at": { "type": "date" }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引您的数据：

    ```json
    POST /my_index/_doc/1
    {
      "title": "OpenSearch Basics",
      "author": "John Doe",
      "comments": [
        {
          "username": "alice",
          "content": "Great article!",
          "created_at": "2023-01-01T12:00:00Z"
        },
        {
          "username": "bob",
          "content": "Very informative.",
          "created_at": "2023-01-02T12:00:00Z"
        }
      ]
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 和 `docvalue_fields` 执行搜索：

    ```json
    POST /my_index/_search
    {
      "query": {
        "nested": {
          "path": "comments",
          "query": {
            "match_all": {}
          },
          "inner_hits": {
            "docvalue_fields": ["username", "created_at"]
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "title": "OpenSearch Basics",
          "author": "John Doe",
          "comments": [
            {
              "username": "alice",
              "content": "Great article!",
              "created_at": "2023-01-01T12:00:00Z"
            },
            {
              "username": "bob",
              "content": "Very informative.",
              "created_at": "2023-01-02T12:00:00Z"
            }
          ]
        },
        "inner_hits": {
          "comments": {
            "hits": {
              "total": {
                "value": 2,
                "relation": "eq"
              },
              "max_score": 1.0,
              "hits": [
                {
                  "_index": "my_index",
                  "_id": "1",
                  "_nested": {
                    "field": "comments",
                    "offset": 0
                  },
                  "docvalue_fields": {
                    "username": ["alice"],
                    "created_at": ["2023-01-01T12:00:00Z"]
                  }
                },
                {
                  "_index": "my_index",
                  "_id": "1",
                  "_nested": {
                    "field": "comments",
                    "offset": 1
                  },
                  "docvalue_fields": {
                    "username": ["bob"],
                    "created_at": ["2023-01-02T12:00:00Z"]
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

## 使用存储字段搜索

默认情况下，OpenSearch 将整个文档存储在 `_source` 字段中，并使用它在搜索结果中返回文档内容。但是，您可能还希望单独存储某些字段以更高效地检索。您可以使用 `stored_fields` 显式存储和检索与 `_source` 字段分开的特定文档字段。

与 `_source` 不同，`stored_fields` 必须在映射中为要单独存储的字段显式定义。如果您经常只需要检索一小部分字段并希望避免检索整个 `_source` 字段，这会很有用。以下示例演示如何使用 `stored_fields` 参数。

1. 创建具有以下映射的索引：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "title": {
            "type": "text",
            "store": true  // 单独存储 title 字段
          },
          "author": {
            "type": "keyword",
            "store": true  // 单独存储 author 字段
          },
          "publication_date": {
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

2. 索引您的数据：

    ```json
    POST /my_index/_doc/1
    {
      "title": "OpenSearch Basics",
      "author": "John Doe",
      "publication_date": "2022-01-01",
      "price": 29.99
    }
    ```
    {% include copy-curl.html %}
    
    ```json
    POST my_index/_doc/2
    {
      "title": "Advanced OpenSearch",
      "author": "Jane Smith",
      "publication_date": "2023-01-01",
      "price": 39.99
    }
    ```
    {% include copy-curl.html %}

3. 使用 `stored_fields` 执行搜索：

    ```json
    POST /my_index/_search
    {
      "_source": false,
      "stored_fields": ["title", "author"],
      "query": {
        "match_all": {}
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "fields": {
          "title": ["OpenSearch Basics"],
          "author": ["John Doe"]
        }
      },
      {
        "_index": "my_index",
        "_id": "2",
        "_score": 1.0,
        "fields": {
          "title": ["Advanced OpenSearch"],
          "author": ["Jane Smith"]
        }
      }
    ]
  }
}
```

请注意 `stored_fields` 参数的以下行为：

- 要返回所有存储字段，请将 `stored_fields` 设置为 `"*"`。
- 要仅返回命中元数据（如 `_index` 和 `_id`），而不返回 `_source` 或任何存储字段，请将 `stored_fields` 设置为空数组（`[]`）。
- 如果您请求未存储的字段，OpenSearch 会在响应中省略它，而不会出错。
- 存储字段值作为数组返回。元数据字段（如 `_routing`）作为单个值返回。
- 您只能请求叶字段，如 `address.city`。OpenSearch 会拒绝指定对象字段（如 `address`）的请求。

要完全禁用存储字段，请将 `stored_fields` 设置为 `_none_`。这样每个命中将不包含存储字段、`_source` 和 `_id`。OpenSearch 会拒绝将 `stored_fields` 设置为 `_none_` 且同时请求 `_source` 的请求。
{: .note}
### 使用嵌套对象搜索存储字段

在 OpenSearch 中，如果您想检索嵌套对象的 `stored_fields`，不能直接使用 `stored_fields` 参数，因为不会返回数据。相反，您应该使用带有自己的 `stored_fields` 属性的 `inner_hits` 参数，如以下示例所示。

1. 创建具有以下映射的索引：

    ```json
    PUT /my_index
    {
      "mappings": {
        "properties": {
          "title": { "type": "text" },
          "author": { "type": "keyword" },
          "comments": {
            "type": "nested",
            "properties": {
              "username": { "type": "keyword", "store": true },
              "content": { "type": "text", "store": true },
              "created_at": { "type": "date", "store": true }
            }
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 索引您的数据：

    ```json
    POST /my_index/_doc/1
    {
      "title": "OpenSearch Basics",
      "author": "John Doe",
      "comments": [
        {
          "username": "alice",
          "content": "Great article!",
          "created_at": "2023-01-01T12:00:00Z"
        },
        {
          "username": "bob",
          "content": "Very informative.",
          "created_at": "2023-01-02T12:00:00Z"
        }
      ]
    }
    ```
    {% include copy-curl.html %}

3. 使用 `inner_hits` 和 `stored_fields` 执行搜索：

    ```json
    POST /my_index/_search
    {
      "_source": false,
      "query": {
        "nested": {
          "path": "comments",
          "query": {
            "match_all": {}
          },
          "inner_hits": {
            "stored_fields": ["comments.username", "comments.content", "comments.created_at"]
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "inner_hits": {
          "comments": {
            "hits": {
              "total": {
                "value": 2,
                "relation": "eq"
              },
              "max_score": 1.0,
              "hits": [
                {
                  "_index": "my_index",
                  "_id": "1",
                  "_nested": {
                    "field": "comments",
                    "offset": 0
                  },
                  "fields": {
                    "comments.username": ["alice"],
                    "comments.content": ["Great article!"],
                    "comments.created_at": ["2023-01-01T12:00:00.000Z"]
                  }
                },
                {
                  "_index": "my_index",
                  "_id": "1",
                  "_nested": {
                    "field": "comments",
                    "offset": 1
                  },
                  "fields": {
                    "comments.username": ["bob"],
                    "comments.content": ["Very informative."],
                    "comments.created_at": ["2023-01-02T12:00:00.000Z"]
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

## 使用源过滤

源过滤是一种控制在搜索响应中包含 `_source` 字段的哪些部分的方式。在响应中仅包含必要的字段可以帮助减少通过网络传输的数据量并提高性能。

您可以使用完整字段名称或简单通配符模式在搜索响应中包含或排除 `_source` 字段中的特定字段。以下示例演示如何包含特定字段。

1. 索引您的数据：

    ```json
    PUT /my_index/_doc/1
    {
      "title": "OpenSearch Basics",
      "author": "John Doe",
      "publication_date": "2021-01-01",
      "price": 29.99
    }
    ```
    {% include copy-curl.html %}

2. 使用源过滤执行搜索：

    ```json
    POST /my_index/_search
    {
      "_source": ["title", "author"],
      "query": {
        "match_all": {}
      }
    }
    ```
    {% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "title": "OpenSearch Basics",
          "author": "John Doe"
        }
      }
    ]
  }
}
```

### 使用源过滤排除字段

您可以通过在搜索请求中使用 `"excludes"` 参数来选择排除字段，如以下示例所示：

```json
POST /my_index/_search
{
  "_source": {
    "excludes": ["price"]
  },
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "title": "OpenSearch Basics",
          "author": "John Doe",
          "publication_date": "2021-01-01"
        }
      }
    ]
  }
}
```

### 在同一搜索中包含和排除字段

在某些情况下，可能需要同时使用 `include` 和 `exclude` 参数。当字段同时匹配两个列表中的模式时，OpenSearch 会省略该字段，因为 `excludes` 优先于 `includes`。以下示例演示如何在同一搜索中包含和排除字段。

考虑一个包含以下文档的 `products` 索引：

```json
{
  "product_id": "123",
  "name": "Smartphone",
  "category": "Electronics",
  "price": 699.99,
  "description": "A powerful smartphone with a sleek design.",
  "reviews": [
    {
      "user": "john_doe",
      "rating": 5,
      "comment": "Great phone!",
      "date": "2023-01-01"
    },
    {
      "user": "jane_doe",
      "rating": 4,
      "comment": "Good value for money.",
      "date": "2023-02-15"
    }
  ],
  "supplier": {
    "name": "TechCorp",
    "contact_email": "support@techcorp.com",
    "address": {
      "street": "123 Tech St",
      "city": "Techville",
      "zipcode": "12345"
    }
  },
  "inventory": {
    "stock": 50,
    "warehouse_location": "A1"
  }
}
```

要对此索引执行搜索，同时仅在响应中包含 `name`、`price`、`reviews` 和 `supplier` 字段，并排除 `supplier` 对象中的 `contact_email` 字段和 `reviews` 对象中的 `comment` 字段，请执行以下搜索：

```json
GET /products/_search
{
  "_source": {
    "includes": ["name", "price", "reviews.*", "supplier.*"],
    "excludes": ["reviews.comment", "supplier.contact_email"]
  },
  "query": {
    "match": {
      "category": "Electronics"
    }
  }
}
```
{% include copy-curl.html %}

以下是预期响应：

```json
{
  "hits": {
    "hits": [
      {
        "_source": {
          "name": "Smartphone",
          "price": 699.99,
          "reviews": [
            {
              "user": "john_doe",
              "rating": 5,
              "date": "2023-01-01"
            },
            {
              "user": "jane_doe",
              "rating": 4,
              "date": "2023-02-15"
            }
          ],
          "supplier": {
            "name": "TechCorp",
            "address": {
              "street": "123 Tech St",
              "city": "Techville",
              "zipcode": "12345"
            }
          }
        }
      }
    ]
  }
}
```

### 源过滤限制

源过滤匹配原始 JSON 文档中的字段名称，因此它无法返回 OpenSearch 在索引期间派生的值。多字段、[字段别名]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/alias/)和由 `copy_to` 填充的字段不是源的一部分，对这些字段的请求将返回空的 `_source` 对象。

即使请求只要求几个字段，OpenSearch 也会加载和解析整个源文档，因此源过滤减少了网络传输但不减少磁盘读取。要直接从索引读取单个字段，请使用 [`docvalue_fields`](#使用-doc-value-字段搜索) 或 [`stored_fields`](#使用存储字段搜索)。

## 使用脚本字段

`script_fields` 参数允许您在搜索结果中包含使用脚本计算值的自定义字段。这对于根据文档数据动态计算值很有用。您还可以使用类似的方法检索 `derived fields`。有关更多信息，请参阅[检索字段]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/derived/#retrieving-fields)。

如果您有一个产品索引，其中每个产品文档都包含 `price` 和 `discount_percentage` 字段。您可以使用 `script_fields` 参数在搜索结果中包含一个自定义字段，显示每个产品的折扣价格。以下示例演示如何使用 `script_fields` 参数：


1. 索引数据：

    ```json
    PUT /products/_doc/123
    {
      "product_id": "123",
      "name": "Smartphone",
      "price": 699.99,
      "discount_percentage": 10,
      "category": "Electronics",
      "description": "A powerful smartphone with a sleek design."
    }
    ```
    {% include copy-curl.html %}

2. 使用 `script_fields` 参数在搜索结果中包含一个名为 `discounted_price` 的自定义字段。此字段将使用脚本根据 `price` 和 `discount_percentage` 字段计算：

    ```json
    GET /products/_search
    {
      "_source": ["product_id", "name", "price", "discount_percentage"],
      "query": {
        "match": {
          "category": "Electronics"
        }
      },
      "script_fields": {
        "discounted_price": {
          "script": {
            "lang": "painless",
            "source": "doc[\"price\"].value * (1 - doc[\"discount_percentage\"].value / 100)"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

您应该收到以下响应：

```json
{
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "products",
        "_id": "123",
        "_score": 1.0,
        "_source": {
          "product_id": "123",
          "name": "Smartphone",
          "price": 699.99,
          "discount_percentage": 10
        },
        "fields": {
          "discounted_price": [629.991]
        }
      }
    ]
  }
}
```

脚本可以通过两种方式访问字段值：

- `doc['<field>'].value` 从 doc values 读取值。这很快，但仅适用于具有 doc values 的字段，如 `keyword`、数字和 `date` 字段，或启用了字段数据的 `text` 字段。
- `params['_source']['<field>']` 从文档 `_source` 读取值。这适用于任何字段，包括 `text` 字段，但速度较慢，因为 OpenSearch 必须加载和解析每个文档的源。

例如，前面示例中的 `name` 字段映射为 `text`，因此 `doc['name']` 不可用。以下请求使用 `params['_source']` 计算产品名称的长度：

```json
GET /products/_search
{
  "_source": false,
  "script_fields": {
    "name_length": {
      "script": {
        "source": "params['_source']['name'].length()"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含 `Smartphone` 的长度：

```json
"fields": {
  "name_length": [10]
}
```
