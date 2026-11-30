---
layout: default
title: Nested
parent: 连接查询
nav_order: 5
---

# Nested 查询

`nested` 查询作为其他查询的包装器来搜索 [nested]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/nested/) 字段。嵌套字段对象被搜索时就像它们是作为单独的文档索引的一样。如果对象匹配搜索，`nested` 查询将在根级别返回父文档。

## 示例

在运行 `nested` 查询之前，您的索引必须包含 [nested]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/nested/) 字段。

要配置包含嵌套字段的示例索引，请发送以下请求：

```json
PUT /testindex 
{
  "mappings": {
    "properties": {
      "patient": {
        "type": "nested",
        "properties": {
          "name": {
            "type": "text"
          },
          "age": {
            "type": "integer"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

接下来，将文档索引到示例索引中：

```json
PUT /testindex/_doc/1
{
  "patient": {
    "name": "John Doe",
    "age": 56
  }
}
```
{% include copy-curl.html %}

要搜索嵌套的 `patient` 字段，请将您的查询包装在 `nested` 查询中并提供嵌套字段的 `path`：

```json
GET /testindex/_search
{
  "query": {
    "nested": {
      "path": "patient",
      "query": {
        "match": {
          "patient.name": "John"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

查询返回匹配的文档：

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "testindex",
        "_id": "1",
        "_score": 0.13076457,
        "_source": {
          "patient": {
            "name": "John Doe",
            "age": 56
          }
        }
      }
    ]
  }
}
```

## 检索内部命中

要返回匹配查询的内部命中，请提供 `inner_hits` 参数：

```json
GET /testindex/_search
{
  "query": {
    "nested": {
      "path": "patient",
      "query": {
        "match": {
          "patient.name": "John"
        }
      },
      "inner_hits": {}
    }
  }
}
```
{% include copy-curl.html %}

响应包含额外的 `inner_hits` 字段。`_nested` 字段标识内部命中来源的特定内部对象。它包含嵌套命中及其相对于 `_source` 中位置的偏移量。由于排序和评分，`inner_hits` 中命中对象的位置通常与它们在嵌套对象中的原始位置不同。

默认情况下，`inner_hits` 中命中对象的 `_source` 相对于 `_nested` 字段返回。在此示例中，`inner_hits` 中的 `_source` 包含 `name` 和 `age` 字段，而不是包含整个 `patient` 对象的顶级 `_source`：

```json
{
  "took": 38,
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
    "max_score": 0.13076457,
    "hits": [
      {
        "_index": "testindex",
        "_id": "1",
        "_score": 0.13076457,
        "_source": {
          "patient": {
            "name": "John Doe",
            "age": 56
          }
        },
        "inner_hits": {
          "patient": {
            "hits": {
              "total": {
                "value": 1,
                "relation": "eq"
              },
              "max_score": 0.13076457,
              "hits": [
                {
                  "_index": "testindex",
                  "_id": "1",
                  "_nested": {
                    "field": "patient",
                    "offset": 0
                  },
                  "_score": 0.13076457,
                  "_source": {
                    "name": "John Doe",
                    "age": 56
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

您可以通过在映射中配置 `_source` 字段来禁用返回 `_source`。有关更多信息，请参阅 [Source]({{site.url}}{{site.baseurl}}/mappings/metadata-fields/source/)。
{: .tip}

有关检索内部命中的更多信息，请参阅 [Inner hits]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。

## 多级嵌套查询

您可以使用多级嵌套查询搜索嵌套对象内部包含其他嵌套对象的文档。在此示例中，您将通过为层次结构的每个级别指定嵌套查询来查询多层嵌套字段。

首先，创建一个具有多级嵌套字段的索引：

```json
PUT /patients
{
  "mappings": {
    "properties": {
      "patient": {
        "type": "nested",
        "properties": {
          "name": {
            "type": "text"
          },
          "contacts": {
            "type": "nested",
            "properties": {
              "name": {
                "type": "text"
              },
              "relationship": {
                "type": "text"
              },
              "phone": {
                "type": "keyword"
              }
            }
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

接下来，将两个文档索引到示例索引中：

```json
PUT /patients/_doc/1
{
  "patient": {
    "name": "John Doe",
    "contacts": [
      {
        "name": "Jane Doe",
        "relationship": "mother",
        "phone": "5551111"
      },
      {
        "name": "Joe Doe",
        "relationship": "father",
        "phone": "5552222"
      }
    ]
  }
}
```
{% include copy-curl.html %}

```json
PUT /patients/_doc/2?refresh
{
  "patient": {
    "name": "Mary Major",
    "contacts": [
      {
        "name": "Jane Major",
        "relationship": "sister",
        "phone": "5553333"
      },
      {
        "name": "Paula Major",
        "relationship": "mother",
        "phone": "5554444"
      }
    ]
  }
}
```
{% include copy-curl.html %}

要搜索嵌套的 `patient` 字段，请使用多级 `nested` 查询。以下查询搜索联系人信息包含名为 `Jane` 且关系为 `mother` 的人的患者：

```json
GET /patients/_search
{
  "query": {
    "nested": {
      "path": "patient",
      "query": {
        "nested": {
          "path": "patient.contacts",
          "query": {
            "bool": {
              "must": [
                { "match": { "patient.contacts.relationship": "mother" } },
                { "match": { "patient.contacts.name": "Jane" } }
              ]
            }
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

内部 `bool` 查询中的两个条件必须匹配同一个联系人对象。文档 2 有一个名为 `Jane` 的联系人和一个关系为 `mother` 的联系人，但它们是不同的联系人，因此只返回文档 1。如果 `contacts` 被映射为 `object` 字段而不是 `nested`，联系人值将被展平为数组，相同的条件将匹配两个文档。

查询返回具有匹配这些详细信息的联系人条目的患者：

```json
{
  "took": 9,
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
    "max_score": 0.63013375,
    "hits": [
      {
        "_index": "patients",
        "_id": "1",
        "_score": 0.63013375,
        "_source": {
          "patient": {
            "name": "John Doe",
            "contacts": [
              {
                "name": "Jane Doe",
                "relationship": "mother",
                "phone": "5551111"
              },
              {
                "name": "Joe Doe",
                "relationship": "father",
                "phone": "5552222"
              }
            ]
          }
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `nested` 查询支持的所有顶级参数。

| 参数  | 必需/可选 | 描述  |
|:---|:---|:---|
| `path` | 必需 | 指定要搜索的嵌套对象的路径。 |
| `query` | 必需 | 要在指定 `path` 内的嵌套对象上运行的查询。如果嵌套对象匹配查询，则返回根父文档。您可以使用点表示法搜索嵌套字段，例如 `nested_object.subfield`。支持多级嵌套并自动检测。因此，另一个嵌套查询中的内部 `nested` 查询会自动匹配正确的嵌套级别，而不是根。 |
| `ignore_unmapped` | 可选 | 指示是否忽略未映射的 `path` 字段并不返回文档而不是抛出错误。当查询多个索引时可以提供此参数，其中一些可能不包含 `path` 字段。默认值为 `false`。 |
| `score_mode` | 可选 | 定义匹配内部文档的分数如何影响父文档的分数。有效值为：<br> - `avg`：使用所有匹配内部文档的平均相关性分数。<br> - `max`：将匹配内部文档的最高相关性分数分配给父文档。<br> - `min`：将匹配内部文档的最低相关性分数分配给父文档。<br> - `sum`：对所有匹配内部文档的相关性分数求和。<br> - `none`：忽略内部文档的相关性分数，并为父文档分配 `0` 分。<br> 默认值为 `avg`。 |
| `inner_hits` | 可选 | 如果提供，则返回匹配查询的底层命中。 |

## 后续步骤

- 了解更多关于 [检索内部命中]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/inner-hits/)。
