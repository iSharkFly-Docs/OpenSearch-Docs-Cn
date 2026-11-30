---
layout: default
title: 使用交叉编码器模型重排序
parent: 重排序搜索结果
grand_parent: 优化搜索质量
has_children: false
nav_order: 10
---

# 使用交叉编码器模型重排序搜索结果
**2.12 版本引入**
{: .label .label-purple }

您可以使用交叉编码器模型重排序搜索结果以提高搜索相关性。要实现重排序，您需要配置一个在搜索时运行的[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)。搜索管道拦截搜索结果并对其应用 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)。`rerank` 处理器评估搜索结果并根据交叉编码器模型提供的新分数对其进行排序。

**先决条件**<br>
在配置重排序管道之前，您必须设置交叉编码器模型。有关使用 OpenSearch 提供的模型的信息，请参阅[交叉编码器模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#cross-encoder-models)。有关使用自定义模型的信息，请参阅[自定义本地模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/custom-local-models/)。
{: .note}

## 使用重排序运行搜索

要使用重排序运行搜索，请按照以下步骤操作：

1. [配置搜索管道](#步骤-1配置搜索管道)。
1. [创建用于摄取的索引](#步骤-2创建用于摄取的索引)。
1. [将文档摄取到索引中](#步骤-3将文档摄取到索引中)。
1. [使用重排序进行搜索](#步骤-4使用重排序进行搜索)。

## 步骤 1：配置搜索管道

接下来，配置带有 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)的搜索管道，并指定 `ml_opensearch` 重排序类型。在请求中，提供交叉编码器模型的模型 ID 和用作上下文的文档字段：

```json
PUT /_search/pipeline/my_pipeline
{
  "description": "Pipeline for reranking with a cross-encoder",
  "response_processors": [
    {
      "rerank": {
        "ml_opensearch": {
          "model_id": "gnDIbI0BfUsSoeNT_jAw"
        },
        "context": {
          "document_fields": [
            "passage_text"
          ]
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

有关请求字段的更多信息，请参阅[请求字段]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/#request-body-fields)。

## 步骤 2：创建用于摄取的索引

为了使用管道中定义的 `rerank` 处理器，请创建一个 OpenSearch 索引并将上一步创建的管道添加为默认管道：

```json
PUT /my-index
{
  "settings": {
    "index.search.default_pipeline" : "my_pipeline"
  },
  "mappings": {
    "properties": {
      "passage_text": {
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
{ "index": { "_index": "my-index" } }
{ "passage_text" : "I said welcome to them and we entered the house" }
{ "index": { "_index": "my-index" } }
{ "passage_text" : "I feel welcomed in their family" }
{ "index": { "_index": "my-index" } }
{ "passage_text" : "Welcoming gifts are great" }

```
{% include copy-curl.html %}

## 步骤 4：使用重排序进行搜索

要在索引上执行重排序搜索，请使用任何 OpenSearch 查询并提供额外的 `ext.rerank` 字段：

```json
POST /my-index/_search
{
  "query": {
    "match": {
      "passage_text": "how to welcome in family"
    }
  },
  "ext": {
    "rerank": {
      "query_context": {
         "query_text": "how to welcome in family"
      }
    }
  }
}
```
{% include copy-curl.html %}

或者，您可以提供包含上下文的字段的完整路径。有关更多信息，请参阅[重排序处理器示例]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/#example)。

## 后续步骤

- 了解更多关于 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)的信息。
- 查看[使用外部托管交叉编码器模型按字段重排序]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field-cross-encoder/)的完整示例。
- 有关使用托管在 Amazon SageMaker 中的交叉编码器模型的教程，请参阅[使用 Amazon SageMaker 中的交叉编码器重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-cross-encoder/)。
- 有关使用托管在 Amazon SageMaker 中的重排序器模型的教程，请参阅[使用 Amazon SageMaker 中的重排序器重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-sagemaker/)。
- 有关使用托管在 Amazon Bedrock 上的重排序模型的教程，请参阅[使用 Amazon Bedrock 模型重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-bedrock/)。
- 有关使用 Amazon Bedrock 上的 Cohere Rerank 的教程，请参阅[使用 Amazon Bedrock 上的 Cohere Rerank 重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-cohere-bedrock/)。
- 有关使用 Cohere Rerank API 的教程，请参阅[使用 Cohere Rerank 重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-cohere/)。
