---
layout: default
title: 代理查询翻译器
nav_order: 5
has_children: false
parent: 搜索处理器
grand_parent: 搜索管道
---

# 代理查询翻译器处理器
**3.2 版本引入**
{: .label .label-purple }

`agentic_query_translator` 搜索请求处理器通过使用机器学习（ML）代理将用户查询翻译为 OpenSearch 查询领域特定语言（DSL）查询来启用自然语言搜索。它与[代理搜索查询]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)配合使用，提供对话式搜索功能：

1. 处理器将用户的自然语言查询发送到指定的 ML 代理。
2. 代理将查询翻译为 OpenSearch DSL。
3. 原始查询被生成的 DSL 查询替换。

此处理器仅适用于作为顶级查询的 `agentic` 查询类型。
{: .note}

## 先决条件

在使用 `agentic_query_translator` 处理器之前，您必须配置对话代理或流程代理。有关更多信息，请参阅[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/index/)。

## 请求正文字段

下表列出了所有可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`agent_id` | 字符串 | 必需 | 将自然语言查询翻译为 DSL 查询的 ML 代理的 ID。
`embedding_model_id` | 字符串 | 可选 | 生成向量嵌入以使用 `neural` 查询进行语义搜索的嵌入模型的 ID。此参数优先于代理配置中指定的 `embedding_model_id`。有关更多信息，请参阅[配置代理进行语义搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/neural-search/)。


## 示例

以下示例请求创建一个带有 `agentic_query_translator` 处理器的搜索管道：

```json
PUT /_search/pipeline/agentic_search_pipeline
{
  "request_processors": [
    {
      "agentic_query_translator": {
        "agent_id": "your-agent-id-here"
      }
    }
  ]
}
```
{% include copy-curl.html %}

要启用语义搜索功能，您可以选择为将查询转换为向量嵌入的文本嵌入模型指定 `embedding_model_id`：

```json
PUT /_search/pipeline/agentic_search_pipeline
{
  "request_processors": [
    {
      "agentic_query_translator": {
        "agent_id": "your-agent-id-here",
        "embedding_model_id": "your-embedding-model-id"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 用法

要使用处理器，请运行 `agentic` 查询：

```json
POST /your-index/_search?search_pipeline=agentic_search_pipeline
{
    "query": {
        "agentic": {
            "query_text": "Show me shoes in white color"
        }
    }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

```json
{
    "took": 6031,
    "timed_out": false,
    "_shards": {
        "total": 8,
        "successful": 8,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 8,
            "relation": "eq"
        },
        "max_score": 0.0,
        "hits": [
            {
                "_index": "products-index",
                "_id": "43",
                "_score": 0.0,
                "_source": {
                    "product_name": "Nike Air Max white",
                    "description": "Red cushioned sneakers",
                    "price": 140.0,
                    "currency": "USD",
                    "in_stock": true,
                    "color": "white",
                    "size": "10",
                    "product_id": "P6001",
                    "category": "shoes",
                    "brand": "Nike"
                }
            },
            {
                "_index": "products-index",
                "_id": "45",
                "_score": 0.0,
                "_source": {
                    "product_name": "Adidas Superstar white",
                    "description": "Classic black sneakers",
                    "price": 100.0,
                    "currency": "USD",
                    "in_stock": true,
                    "color": "white",
                    "size": "8",
                    "product_id": "P6003",
                    "category": "shoes",
                    "brand": "Adidas"
                }
            }
        ]
    }
}
```

## 相关文档

- [代理搜索查询]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/index/)
- [代理查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/agentic/)
- [配置代理进行语义搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/neural-search/)
- [代理上下文处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/agentic-context-processor/)
