---
layout: default
title: Percolate
parent: 专用查询
nav_order: 55
---

# Percolate 查询

使用 `percolate` 查询查找与给定文档匹配的已保存查询。这个操作与常规搜索相反：不是查找与查询匹配的文档，而是查找与文档匹配的查询。`percolate` 查询通常用于警报、通知和反向搜索用例。

使用 `percolate` 查询时，请考虑以下关键点：

- 您可以渗透内联提供的文档或从索引中获取现有文档。
- 文档和存储的查询必须使用相同的字段名称和类型。
- 您可以将渗透与过滤和评分结合使用来构建复杂的匹配系统。
- `percolate` 查询被视为[昂贵查询]({{site.url}}{{site.baseurl}}/query-dsl/#expensive-queries)，仅在集群设置 `search.allow_expensive_queries` 设置为 `true`（默认）时才会运行。如果此设置为 `false`，OpenSearch 会拒绝 `percolate` 查询。

`percolate` 查询在各种实时匹配场景中非常有用。一些常见用例包括：

- 用户注册对产品的兴趣，例如"当有新的 Apple 笔记本电脑时通知我"。当新产品文档被索引时，系统会找到所有具有匹配已保存查询的用户并向他们发送通知。
- 求职者根据首选职位或地点保存查询，新的职位发布会与这些查询匹配以触发警报。
- 传入的日志或事件数据会根据保存的安全规则或异常模式进行渗透。
- 传入的新闻文章会与保存的主题配置文件进行匹配，以对其进行分类或将其传递给感兴趣的读者。

已保存的查询存储在 [`percolator` 字段]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/percolator/)中。当您运行 `percolate` 查询时，OpenSearch 将文档与已保存的查询进行比较，并返回每个匹配的查询，由其 `_id` 标识。如果启用了高亮显示，响应还包含文档中匹配的文本。如果渗透多个文档，`_percolator_document_slot` 字段标识每个查询匹配的文档。

## 示例

以下示例演示如何使用不同方法保存查询并针对它们测试文档。

### 创建用于存储已保存查询的索引

首先，创建一个索引并配置其 `mappings`，使用 [`percolator` 字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/percolator/)来存储已保存的查询：

```json
PUT /my_percolator_index
{
  "mappings": {
    "properties": {
      "query": {
        "type": "percolator"
      },
      "title": {
        "type": "text"
      }
    }
  }
}
```
{% include copy-curl.html %}

索引还必须映射已保存查询搜索的每个字段——在此示例中为 `title`。OpenSearch 使用这些映射来解析每个已保存的查询和渗透的文档。如果字段未映射，保存搜索该字段的查询将失败，并显示 `No field mapping can be found for the field with name [title]` 错误。

添加一个在 `title` 字段中匹配"apple"的查询：

```json
POST /my_percolator_index/_doc/1
{
  "query": {
    "match": {
      "title": "apple"
    }
  }
}
```
{% include copy-curl.html %}

添加一个在 `title` 字段中匹配"banana"的查询：

```json
POST /my_percolator_index/_doc/2
{
  "query": {
    "match": {
      "title": "banana"
    }
  }
}
```
{% include copy-curl.html %}

### 渗透内联文档

针对已保存的查询测试内联文档：

```json
POST /my_percolator_index/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "document": {
        "title": "Fresh Apple Harvest"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应提供在 `title` 字段中搜索包含单词"apple"的文档的已保存查询，由 `_id`: `1` 标识：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        }
      }
    ]
  }
}
```

### 在过滤器上下文中渗透

默认情况下，OpenSearch 为每个匹配的查询计算相关性分数。是否保存的查询匹配通常可以仅从其提取的词项中决定，但评分需要对每个候选查询针对文档进行完整评估。如果不需要分数，请将 `percolate` 查询包装在 `constant_score` 查询中或 `bool` 查询的 `filter` 子句中：

```json
POST /my_percolator_index/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "percolate": {
          "field": "query",
          "document": {
            "title": "Fresh Apple Harvest"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

相同的查询匹配，但每个命中都获得 `1.0` 的常量分数：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        }
      }
    ]
  }
}
```

查询缓存永远不会存储 `percolate` 查询或任何包含它的复合查询，因为这些查询使用大量内存。
{: .note}

### 渗透多个文档

要在同一查询中测试多个文档，请使用以下请求：

```json
POST /my_percolator_index/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "documents": [
        { "title": "Banana flavoured ice-cream" },
        { "title": "Apple pie recipe" },
        { "title": "Banana bread instructions" },
        { "title": "Cherry tart" }
      ]
    }
  }
}
```
{% include copy-curl.html %}

`_percolator_document_slot` 字段通过文档在 `documents` 数组中的位置（从 `0` 开始）标识已保存查询匹配的每个文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.54726034,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 0.54726034,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            1
          ]
        }
      },
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 0.31506687,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0,
            2
          ]
        }
      }
    ]
  }
}
```

### 渗透现有索引文档

您可以引用已存储在另一个索引中的现有文档来检查匹配的已保存查询。

为您的文档创建一个单独的索引：

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      }
    }
  }
}
```
{% include copy-curl.html %}

添加一个文档：

```json
POST /products/_doc/1
{
  "title": "Banana Smoothie Special"
}
```
{% include copy-curl.html %}

检查存储的查询是否与索引文档匹配：

```json
POST /my_percolator_index/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "index": "products",
      "id": "1"
    }
  }
}
```
{% include copy-curl.html %}

使用存储的文档时，必须同时提供 `index` 和 `id`。
{: .note}

返回相应的查询：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        }
      }
    ]
  }
}
```

为了确保渗透您期望的文档版本，请指定 `version` 参数。例如，要仅在文档仍为版本 `1` 时渗透文档，请在 `percolate` 查询中添加 `"version": 1`。如果文档此后已更新，请求将失败并显示 `version_conflict_engine_exception` 和 `409` 状态码。

### 在单独子句中渗透多个文档

要为每个文档使用单独的 `percolate` 子句渗透多个文档，请在 `bool` 查询中组合这些子句，并为每个子句指定 `name`：

```json
GET /my_percolator_index/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "percolate": {
            "field": "query",
            "document": {
              "title": "Apple pie recipe"
            },
            "name": "apple_doc"
          }
        },
        {
          "percolate": {
            "field": "query",
            "document": {
              "title": "Banana bread instructions"
            },
            "name": "banana_doc"
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

OpenSearch 将每个子句的 `name` 附加到 `_percolator_document_slot` 字段，因此字段名称显示每个已保存查询匹配了哪个子句，从而匹配了哪个文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot_apple_doc": [
            0
          ]
        }
      },
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot_banana_doc": [
            0
          ]
        }
      }
    ]
  }
}
```

如果从多个 `percolate` 子句中省略 `name`，OpenSearch 会将 `field` 值附加到槽字段名称。在此示例中，两个子句都会在同一个 `_percolator_document_slot_query` 字段中报告匹配，因此您无法分辨每个查询匹配了哪个文档。

由于每个文档都有自己的子句，您还可以对文档进行不同的加权。在以下示例中，每个 `percolate` 子句都包装在分配不同 `boost` 的 `constant_score` 查询中，因此第二个文档的匹配得分更高：

```json
GET /my_percolator_index/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "constant_score": {
            "filter": {
              "percolate": {
                "field": "query",
                "document": {
                  "title": "Apple pie recipe"
                },
                "name": "apple_doc"
              }
            },
            "boost": 1.0
          }
        },
        {
          "constant_score": {
            "filter": {
              "percolate": {
                "field": "query",
                "document": {
                  "title": "Banana bread with honey"
                },
                "name": "banana_doc"
              }
            },
            "boost": 3.0
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

匹配第二个文档的查询获得更高的分数：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 3.0,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 3.0,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot_banana_doc": [
            0
          ]
        }
      },
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 1.0,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot_apple_doc": [
            0
          ]
        }
      }
    ]
  }
}
```


## 批量渗透与单独子句的比较

批量渗透（使用 `documents`）和单独子句（使用 `bool` 加上每个文档的命名 `percolate` 子句）都可以渗透多个文档并返回相同的匹配。下表比较了每种方法如何构造请求、标识匹配的文档以及支持每个文档的评分。

| 功能                        | 批量 (`documents`)                            | 单独子句 (`bool` + `percolate` + `name`) |
|-------------------------------|------------------------------------------------|--------------------------------------------------|
| 输入格式                  | 一个包含文档数组的 `percolate` 子句 | 每个文档一个 `percolate` 子句     |
| 文档标识       | 通过 `documents` 数组中的位置 (`0`, `1`, ...) | 通过子句名称 (`apple_doc`, `banana_doc`) |
| 匹配槽的响应字段 | `_percolator_document_slot: [0]`              | `_percolator_document_slot_<name>: [0]`          |
| 高亮前缀              | `0_title`, `1_title`                           | `apple_doc_title`, `banana_doc_title`            |
| 提升                        | 整个子句一个提升，应用于所有文档 | 每个文档的子句有单独的提升 |
| 查询解析                 | 每个已保存的查询只解析和匹配一次所有文档 | 每个子句单独匹配其文档 |
| 用例                      | 批量匹配作业、大型事件流        | 每文档追踪、测试、每文档加权 |


## 高亮匹配

`percolate` 响应中的高亮标记您提交的文档中的词项。每个命中的高亮显示其已保存查询匹配的词项，因此匹配同一文档的两个已保存查询可以高亮显示文档的不同部分。

### 高亮单个文档

此示例使用 `my_percolator_index` 中保存的查询。使用以下请求高亮 `title` 字段中的匹配：

```json
POST /my_percolator_index/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "document": {
        "title": "Apple banana smoothie"
      }
    }
  },
  "highlight": {
    "fields": {
      "title": {}
    }
  }
}
```
{% include copy-curl.html %}

每个命中都高亮其已保存查询匹配的词项：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        },
        "highlight": {
          "title": [
            "<em>Apple</em> banana smoothie"
          ]
        }
      },
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 0.13076457,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        },
        "highlight": {
          "title": [
            "Apple <em>banana</em> smoothie"
          ]
        }
      }
    ]
  }
}
```

### 高亮多个文档

使用 `documents` 数组渗透多个文档时，高亮键采用以下形式，其中 `<slot>` 是文档在 `documents` 数组中的位置，从 `0` 开始：

```json
"<slot>_<fieldname>": [ ... ]
```

使用以下命令渗透带有高亮的两个文档：

```json
POST /my_percolator_index/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "documents": [
        { "title": "Apple pie recipe" },
        { "title": "Banana smoothie ideas" }
      ]
    }
  },
  "highlight": {
    "fields": {
      "title": {}
    }
  }
}
```
{% include copy-curl.html %}

响应包含以文档槽为前缀的高亮字段，如 `0_title` 和 `1_title`：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.31506687,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "1",
        "_score": 0.31506687,
        "_source": {
          "query": {
            "match": {
              "title": "apple"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            0
          ]
        },
        "highlight": {
          "0_title": [
            "<em>Apple</em> pie recipe"
          ]
        }
      },
      {
        "_index": "my_percolator_index",
        "_id": "2",
        "_score": 0.31506687,
        "_source": {
          "query": {
            "match": {
              "title": "banana"
            }
          }
        },
        "fields": {
          "_percolator_document_slot": [
            1
          ]
        },
        "highlight": {
          "1_title": [
            "<em>Banana</em> smoothie ideas"
          ]
        }
      }
    ]
  }
}
```

## 性能考虑

当您索引已保存的查询时，OpenSearch 会提取查询的词项并将它们与查询一起索引。在搜索时，OpenSearch 将渗透的文档放入临时内存索引中，并使用提取的词项选择候选查询。只有这些候选项才会针对文档运行，因此大多数已保存的查询永远不会被评估。

无法从某些查询类型中提取词项，例如 `wildcard` 和 `geo_shape` 查询。对于 `bool` 查询，如果不支持的查询是唯一的 `must` 或 `filter` 子句，或者如果它是在没有 `must` 或 `filter` 子句的查询中的 `should` 子句之一，则提取失败。如果另一个必需的子句（例如 `must` 或 `filter` 中的 `match` 查询）具有可提取的词项，OpenSearch 会使用这些词项来选择候选项。无法提取词项的已保存查询会针对每个渗透的文档进行评估，随着此类查询数量的增长，这会减慢渗透速度。这些查询仍然正确匹配。

要查找无法提取词项的已保存查询，请在 `percolator` 字段的 `extraction_result` 子字段中搜索 `failed` 值。以下示例添加了一个 `wildcard` 查询，然后搜索词项提取失败的查询：

```json
POST /my_percolator_index/_doc/3?refresh=true
{
  "query": {
    "wildcard": {
      "title": "cher*"
    }
  }
}
```
{% include copy-curl.html %}

```json
GET /my_percolator_index/_search
{
  "query": {
    "term": {
      "query.extraction_result": "failed"
    }
  }
}
```
{% include copy-curl.html %}

响应包含 `wildcard` 查询：

```json
{
  ...
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "my_percolator_index",
        "_id": "3",
        "_score": 1.0,
        "_source": {
          "query": {
            "wildcard": {
              "title": "cher*"
            }
          }
        }
      }
    ]
  }
}
```

如前面的示例所示，将已保存的查询和渗透的文档存储在单独的索引中。单独的索引具有以下优势：

- 每个索引中的文档共享相同的字段，因此 OpenSearch 存储它们更紧凑。
- 您可以独立于文档索引配置已保存查询索引的设置，例如主分片数量。这很重要，因为渗透性能的扩展方式与常规搜索性能不同。

## 参数

`percolate` 查询支持以下参数。以内联方式（使用 `document` 或 `documents`）或通过引用（使用 `index` 和 `id`）提供要渗透的文档。

| 参数 | 必需/可选 | 描述 |
|-----------|-------------------|-------------|
| `field` | 必需 | 包含已保存查询的 `percolator` 字段。 |
| `document` | 可选 | 要与已保存查询匹配的单个内联文档。 |
| `documents` | 可选 | 要与已保存查询匹配的内联文档数组。 |
| `index` | 可选 | 包含要渗透的存储文档的索引。如果指定了 `id`，则为必需。 |
| `id` | 可选 | 要渗透的存储文档的 ID。如果指定了 `index`，则为必需。 |
| `routing` | 可选 | 获取存储文档时使用的路由值。 |
| `preference` | 可选 | 获取存储文档时使用的分片首选项。 |
| `version` | 可选 | 存储文档的预期版本。如果文档的当前版本不同，请求将失败并显示版本冲突错误。 |
| `name` | 可选 | `percolate` 子句的名称。OpenSearch 将该名称附加到响应中的 `_percolator_document_slot` 字段。当搜索包含多个 `percolate` 子句时，使用 `name` 来区分匹配。 |
