---
layout: default
title: 按字段重排序
parent: 重排序搜索结果
grand_parent: 优化搜索质量
has_children: false
nav_order: 20
---

# 按字段重排序搜索结果
**2.18 版本引入**
{: .label .label-purple }

您可以使用 `by_field` 重排序类型按文档字段重排序搜索结果。如果模型已运行并为您的文档生成了数值分数，或者之前应用了搜索响应处理器并且您想根据聚合字段以不同方式重排序文档，则按字段重排序搜索结果非常有用。

要实现重排序，您需要配置一个在搜索时运行的[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)。搜索管道拦截搜索结果并对其应用 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)。`rerank` 处理器评估搜索结果并根据从文档字段获取的新分数对其进行排序。

## 使用重排序运行搜索

要使用重排序运行搜索，请按照以下步骤操作：

1. [配置搜索管道](#步骤-1配置搜索管道)。
1. [创建用于摄取的索引](#步骤-2创建用于摄取的索引)。
1. [将文档摄取到索引中](#步骤-3将文档摄取到索引中)。
1. [使用重排序进行搜索](#步骤-4使用重排序进行搜索)。

## 步骤 1：配置搜索管道

配置带有 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)的搜索管道，并指定 `by_field` 重排序类型。管道按 `reviews.stars` 字段（通过字段的完整点路径指定）排序，并返回所有文档的原始查询分数及其新分数：

```json
PUT /_search/pipeline/rerank_byfield_pipeline
{
  "response_processors": [
    {
      "rerank": {
        "by_field": {
          "target_field": "reviews.stars",
          "keep_previous_score" : true
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

有关请求字段的更多信息，请参阅[请求字段]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/#request-body-fields)。

当 `keep_previous_score` 为 `true` 时，重排序前的分数默认存储在 `previous_score` 中。如果您的文档中已存在 `previous_score`，请使用 `previous_score_field` 选择不同的字段名称。

## 步骤 2：创建用于摄取的索引

为了使用管道中定义的 `rerank` 处理器，请创建一个 OpenSearch 索引并将上一步创建的管道添加为默认管道：

```json
PUT /book-index
{
  "settings": {
    "index.search.default_pipeline" : "rerank_byfield_pipeline"
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "author": {
        "type": "text"
      },
      "genre": {
        "type": "keyword"
      },
      "reviews": {
        "properties": {
          "stars": {
            "type": "float"
          }
        }
      },
      "description": {
        "type": "text"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 步骤 3：将文档摄取到索引中

要将文档摄取到上一步创建的索引中，请发送以下批量请求：

```json
POST /_bulk
{ "index": { "_index": "book-index", "_id": "1" } }
{ "title": "The Lost City", "author": "Jane Doe", "genre": "Adventure Fiction", "reviews": { "stars": 4.2 }, "description": "An exhilarating journey through a hidden civilization in the Amazon rainforest." }
{ "index": { "_index": "book-index", "_id": "2" } }
{ "title": "Whispers of the Past", "author": "John Smith", "genre": "Historical Mystery", "reviews": { "stars": 4.7 }, "description": "A gripping tale set in Victorian England, unraveling a century-old mystery." }
{ "index": { "_index": "book-index", "_id": "3" } }
{ "title": "Starlit Dreams", "author": "Emily Clark", "genre": "Science Fiction", "reviews": { "stars": 4.5 }, "description": "In a future where dreams can be shared, one girl discovers her imaginations power." }
{ "index": { "_index": "book-index", "_id": "4" } }
{ "title": "The Enchanted Garden", "author": "Alice Green", "genre": "Fantasy", "reviews": { "stars": 4.8 }, "description": "A magical garden holds the key to a young girls destiny and friendship." }

```
{% include copy-curl.html %}

## 步骤 4：使用重排序进行搜索

作为示例，在索引上运行 `match_all` 查询：

```json
POST /book-index/_search
{
  "query": {
     "match_all": {}
  }
}
```
{% include copy-curl.html %}

响应包含根据 `reviews.stars` 字段按降序排序的文档。每个文档在 `previous_score` 字段中包含原始查询分数：

```json
{
  "took": 33,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 4,
      "relation": "eq"
    },
    "max_score": 4.8,
    "hits": [
      {
        "_index": "book-index",
        "_id": "4",
        "_score": 4.8,
        "_source": {
          "reviews": {
            "stars": 4.8
          },
          "author": "Alice Green",
          "genre": "Fantasy",
          "description": "A magical garden holds the key to a young girls destiny and friendship.",
          "previous_score": 1,
          "title": "The Enchanted Garden"
        }
      },
      {
        "_index": "book-index",
        "_id": "2",
        "_score": 4.7,
        "_source": {
          "reviews": {
            "stars": 4.7
          },
          "author": "John Smith",
          "genre": "Historical Mystery",
          "description": "A gripping tale set in Victorian England, unraveling a century-old mystery.",
          "previous_score": 1,
          "title": "Whispers of the Past"
        }
      },
      {
        "_index": "book-index",
        "_id": "3",
        "_score": 4.5,
        "_source": {
          "reviews": {
            "stars": 4.5
          },
          "author": "Emily Clark",
          "genre": "Science Fiction",
          "description": "In a future where dreams can be shared, one girl discovers her imaginations power.",
          "previous_score": 1,
          "title": "Starlit Dreams"
        }
      },
      {
        "_index": "book-index",
        "_id": "1",
        "_score": 4.2,
        "_source": {
          "reviews": {
            "stars": 4.2
          },
          "author": "Jane Doe",
          "genre": "Adventure Fiction",
          "description": "An exhilarating journey through a hidden civilization in the Amazon rainforest.",
          "previous_score": 1,
          "title": "The Lost City"
        }
      }
    ]
  },
  "profile": {
    "shards": []
  }
}
```

## 后续步骤

- 了解更多关于 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)的信息。
- 查看[使用外部托管交叉编码器模型按字段重排序]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field-cross-encoder/)的完整示例。
- 有关使用 Cohere Rerank 按字段重排序结果的教程，请参阅[使用 Cohere Rerank 按字段重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-by-field/)。
