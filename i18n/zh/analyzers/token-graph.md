---
layout: default
title: 词元图
nav_order: 150
---

# 词元图

词元图显示在文本分析期间词元如何相互关联，特别是在处理多词同义词或复合词时。它们有助于确保准确的查询匹配和短语扩展。

每个词元都分配有以下元数据：

- `position` – 词元在文本中的位置

- `positionLength` – 词元跨越多少个位置（用于多词表达）

词元图使用此信息构建词元关系的图结构，该结构稍后在查询解析期间使用。图感知词元过滤器，例如 [`synonym_graph`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym-graph/) 和 [`word_delimiter_graph`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/word-delimiter-graph/)，使您能够更准确地匹配短语。

下图描述了使用 [`synonym_graph`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym-graph/) 时 `position` 和 `positionLength` 之间的关系。"NYC"词元被分配了 `position` 为 `0` 和 `positionLength` 为 `3`。

![token graph]({{site.url}}{{site.baseurl}}/images/nyc-token-graph.png){: width="700" }

## 在索引和查询期间使用词元图

在索引时，`positionLength` 被忽略，不使用词元图。

在查询执行期间，各种查询类型可以利用词元图，最常用的包括：

- [`match`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match/)
- [`match_phrase`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match-phrase/)

## 示例：同义词与同义词图的比较

为了更好地理解图感知词元过滤器和标准词元过滤器之间的区别，您可以使用以下步骤比较 [`synonym`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym/) 词元过滤器和 [`synonym_graph`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym-graph/) 词元过滤器：

1. 创建带有 [`synonym`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym/) 词元过滤器（非图感知）的索引：

    ```json
    PUT /synonym_index
    {
      "settings": {
        "analysis": {
          "filter": {
            "my_synonyms": {
              "type": "synonym",
              "synonyms": ["ssd => solid state drive"]
            }
          },
          "analyzer": {
            "my_analyzer": {
              "tokenizer": "standard",
              "filter": ["lowercase", "my_synonyms"]
            }
          }
        }
      },
      "mappings": {
        "properties": {
          "content": {
            "type": "text",
            "analyzer": "my_analyzer"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

2. 创建带有 [`synonym_graph`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/synonym-graph/) 词元过滤器（图感知）的索引：

    ```json
    PUT /synonym_graph_index
    {
      "settings": {
        "analysis": {
          "filter": {
            "my_synonyms": {
              "type": "synonym_graph",
              "synonyms": ["ssd => solid state drive"]
            }
          },
          "analyzer": {
            "my_analyzer": {
              "tokenizer": "standard",
              "filter": ["lowercase", "my_synonyms"]
            }
          }
        }
      },
      "mappings": {
        "properties": {
          "content": {
            "type": "text",
            "analyzer": "my_analyzer"
          }
        }
      }
    }
    ```
    {% include copy-curl.html %}

3. 在每个索引中创建相同的文档：

    ```json
    PUT /synonym_index/_doc/1
    { "content": "ssd is critical" }
    ```
    {% include copy-curl.html %}
    
    ```json
    PUT /synonym_graph_index/_doc/1
    { "content": "ssd is critical" }
    ```
    {% include copy-curl.html %}

4. 搜索非图感知索引：

    ```json
    POST /synonym_index/_search
    {
      "query": {
        "match_phrase": {
          "content": "solid state drive is critical"
        }
      }
    }
    ```
    {% include copy-curl.html %}
  
    响应不包含任何命中：
    
    ```json
    {
      "took": 13,
      "timed_out": false,
      "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
      },
      "hits": {
        "total": {
          "value": 0,
          "relation": "eq"
        },
        "max_score": null,
        "hits": []
      }
    }
    ```

5. 搜索图感知索引：

    ```json
    POST /synonym_graph_index/_search
    {
      "query": {
        "match_phrase": {
          "content": "solid state drive is critical"
        }
      }
    }
    ```
    {% include copy-curl.html %}
    
    响应包含一个命中：
    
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
        "max_score": 1.4384103,
        "hits": [
          {
            "_index": "synonym_graph_index",
            "_id": "1",
            "_score": 1.4384103,
            "_source": {
              "content": "ssd is critical"
            }
          }
        ]
      }
    }
    ```

使用图感知词元过滤器时会出现命中，因为在 [`match_phrase`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match-phrase/) 查询期间，使用词元图生成了一个额外的子查询。下图说明了图感知词元过滤器创建的词元图。

![token graph]({{site.url}}{{site.baseurl}}/images/ssd-token-graph.png){: width="700" }
