---
layout: default
title: Combined fields
parent: 全文查询
nav_order: 60
---

# Combined fields 查询
**3.2 版本引入**
{: .label .label-purple }

`combined_fields` 查询使用 BM25F 算法将多个文本字段视为统一字段，以实现一致的相关性评分。与 `multi_match` 的 [`cross_fields`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/multi-match/#cross-fields) 类型不同，后者为每个字段执行单独的查询，而 `combined_fields` 将所有字段一起处理，从而实现更好的性能和更准确的评分。您可以应用不同的字段权重，同时在所有字段中保持统一的评分。

`combined_fields` 查询中的所有字段必须是 `text` 字段，并且必须使用相同的文本分析器。
{: .note }

## 设置

为了跟随示例，请索引一些示例文档：

```json
POST /books/_bulk
{"index":{"_id":"1"}}
{"title":"Database Systems","description":"A comprehensive guide to database design and implementation"}
{"index":{"_id":"2"}}
{"title":"Introduction to Systems","description":"This book covers database architectures and distributed systems"}
```
{% include copy-curl.html %}

## 示例

以下示例演示了 `combined_fields` 查询中的字段权重。该查询在 `title` 和 `description` 字段中搜索"database systems"，`title` 字段的权重是 `description` 字段的四倍：

```json
GET /books/_search
{
  "query": {
    "combined_fields": {
      "query": "database systems",
      "fields": ["title^4", "description"]
    }
  }
}
```
{% include copy-curl.html %}

响应显示"Database Systems"的分数明显高于"Introduction to Systems"，因为两个查询词项都出现在权重较高的 `title` 字段中：

```json
{
  "took": 1,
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
    "max_score": 0.2924412,
    "hits": [
      {
        "_index": "books",
        "_id": "1",
        "_score": 0.2924412,
        "_source": {
          "title": "Database Systems",
          "description": "A comprehensive guide to database design and implementation"
        }
      },
      {
        "_index": "books",
        "_id": "2",
        "_score": 0.2239699,
        "_source": {
          "title": "Introduction to Systems",
          "description": "This book covers database architectures and distributed systems"
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `combined_fields` 查询的参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `query` | String | 要搜索的查询字符串。必需。 |
| `fields` | Array of strings | 要搜索的字段。支持字段名称模式和使用 `^` 语法的字段权重（例如，`title^2`）。必需。 |
| `operator` | String | 用于解释查询字符串的布尔逻辑。有效值为 `OR`（默认）和 `AND`。可选。 |
| `minimum_should_match` | String | 文档返回所需匹配的最小词项数。可以是绝对数字、百分比或组合。有关更多信息，请参阅 [Minimum should match]({{site.url}}{{site.baseurl}}/query-dsl/minimum-should-match/)。可选。 |
| `boost` | Floating-point | 指定此字段对相关性分数权重的浮点值。大于 1.0 的值会增加字段的相关性。介于 0.0 和 1.0 之间的值会降低字段的相关性。默认值为 1.0。可选。 |
| `_name` | String | 可用于在响应中标识查询的名称。可选。 |

## 使用 AND 运算符

默认情况下，查询使用 `OR` 运算符，这意味着将返回匹配查询中任何词项的文档。您可以将其更改为 `AND` 以要求所有词项都匹配：

```json
GET /books/_search
{
  "query": {
    "combined_fields": {
      "query": "introduction systems",
      "fields": ["title", "description"],
      "operator": "AND"
    }
  }
}
```
{% include copy-curl.html %}

响应包含唯一一个在组合字段中同时出现两个词项（"introduction"和"systems"）的文档：

```json
{
  "took": 1,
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
    "max_score": 0.4214915,
    "hits": [
      {
        "_index": "books",
        "_id": "2",
        "_score": 0.4214915,
        "_source": {
          "title": "Introduction to Systems",
          "description": "This book covers database architectures and distributed systems"
        }
      }
    ]
  }
}
```

## 使用 minimum_should_match

`minimum_should_match` 参数允许您指定文档返回所需匹配的最小词项数。例如，以下查询要求至少 75% 的词项匹配：

```json
GET /books/_search
{
  "query": {
    "combined_fields": {
      "query": "comprehensive database architectures book",
      "fields": ["title", "description"],
      "minimum_should_match": "75%"
    }
  }
}
```
{% include copy-curl.html %}

响应包含唯一一个匹配 4 个查询词项中至少 3 个（75%）的文档：

```json
{
  "took": 2,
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
    "max_score": 0.6993829,
    "hits": [
      {
        "_index": "books",
        "_id": "2",
        "_score": 0.6993829,
        "_source": {
          "title": "Introduction to Systems",
          "description": "This book covers database architectures and distributed systems"
        }
      }
    ]
  }
}
```

## 与 multi_match cross_fields 的比较

`combined_fields` 查询与 `multi_match` 的 `type: cross_fields` 在计算相关性分数的方式上有所不同。虽然两种查询类型都跨多个字段搜索，但 `combined_fields` 使用 BM25F 算法将所有字段视为单个统一字段进行评分。这意味着逆文档频率 (IDF) 是在所有字段中全局计算的，而不是按字段计算，并且词项频率归一化考虑了所有字段的组合长度。当您具有长度差异很大的字段（例如短标题字段和长正文字段）时，这种方法特别有用，因为它可以防止较短的字段在相关性计算中被过度加权。此外，`combined_fields` 使用以词项为中心的匹配，其中查询词项可以在字段的任何组合中满足，而不需要所有词项在各个字段中匹配。

以下示例使用相同的查询比较两种方法。

**Combined fields 查询**：

```json
GET /books/_search
{
  "query": {
    "combined_fields": {
      "query": "database systems",
      "fields": ["title", "description"]
    }
  }
}
```
{% include copy-curl.html %}

`combined_fields` 查询将词项频率一起计算在所有字段中，提供更准确的 BM25F 评分：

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
    "max_score": 0.20001775,
    "hits": [
      {
        "_index": "books",
        "_id": "1",
        "_score": 0.20001775,
        "_source": {
          "title": "Database Systems",
          "description": "A comprehensive guide to database design and implementation"
        }
      },
      {
        "_index": "books",
        "_id": "2",
        "_score": 0.19373488,
        "_source": {
          "title": "Introduction to Systems",
          "description": "This book covers database architectures and distributed systems"
        }
      }
    ]
  }
}
```

**Multi_match cross_fields 查询**：

```json
GET /books/_search
{
  "query": {
    "multi_match": {
      "query": "database systems",
      "fields": ["title", "description"],
      "type": "cross_fields"
    }
  }
}
```
{% include copy-curl.html %}

`cross_fields` 方法为每个字段执行单独的查询，然后合并结果，这可能导致评分不够精确：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.18051638,
    "hits": [
      {
        "_index": "books",
        "_id": "1",
        "_score": 0.18051638,
        "_source": {
          "title": "Database Systems",
          "description": "A comprehensive guide to database design and implementation"
        }
      },
      {
        "_index": "books",
        "_id": "2",
        "_score": 0.16574687,
        "_source": {
          "title": "Introduction to Systems",
          "description": "This book covers database architectures and distributed systems"
        }
      }
    ]
  }
}
```

请注意，`combined_fields` 查询产生更高的相关性分数（顶部结果的 0.20001775 相比 0.18051638）。

## 限制

请注意 `combined_fields` 查询的以下限制：

- 所有字段必须具有相同的文本分析器。
- 该查询仅适用于 `text` 字段。
- 该查询不支持与 `multi_match` 相同方式的按字段提升；而是使用字段权重。
