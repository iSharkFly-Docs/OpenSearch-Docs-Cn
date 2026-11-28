---
layout: default
title: Text embedding
parent: 摄取处理器
nav_order: 260
redirect_from:
   - /api-reference/ingest-apis/processors/text-embedding/
---

# Text embedding 处理器

`text_embedding` 处理器用于从文本字段生成向量嵌入，以进行[语义搜索]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/)。

**前提条件**<br>
在使用 `text_embedding` 处理器之前，你必须设置机器学习（ML）模型。有关更多信息，请参阅[选择模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#choosing-a-model)。
{: .note}

以下是 `text_embedding` 处理器的语法：

```json
{
  "text_embedding": {
    "model_id": "<model_id>",
    "field_map": {
      "<input_field>": "<vector_field>"
    }
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `text_embedding` 处理器的必需和可选参数。

| 参数  | 数据类型 | 必需/可选  | 描述  |
|:---|:---|:---|:---|
`model_id` | 字符串 | 必需 | 将用于生成嵌入的模型 ID。模型必须在 OpenSearch 中部署才能用于神经搜索。有关更多信息，请参阅[在 OpenSearch 中使用自定义模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)和[语义搜索]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/)。
`field_map` | 对象 | 必需 | 包含指定文本字段到向量字段映射的键值对。
`field_map.<input_field>` | 字符串 | 必需 | 用于获取文本以生成文本嵌入的字段名称。
`field_map.<vector_field>`  | 字符串 | 必需 | 用于存储生成的文本嵌入的向量字段名称。
`description`  | 字符串 | 可选  | 处理器的简要描述。
`tag` | 字符串 | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。创建处理器时必须提供模型 ID。有关更多信息，请参阅[在 OpenSearch 中使用自定义模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。

**步骤 1：创建管道**

以下示例请求创建一个摄取管道，其中 `passage_text` 中的文本将被转换为文本嵌入，嵌入将存储在 `passage_embedding` 中：

```json
PUT /_ingest/pipeline/nlp-ingest-pipeline
{
  "description": "文本嵌入管道",
  "processors": [
    {
      "text_embedding": {
        "model_id": "bQ1J8ooBpBj3wT4HVUsb",
        "field_map": {
          "passage_text": "passage_embedding"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 2（可选）：测试管道**

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/nlp-ingest-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source":{
         "passage_text": "hello world"
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 响应

响应确认除了 `passage_text` 字段外，处理器还在 `passage_embedding` 字段中生成了文本嵌入：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "passage_embedding": [
            -0.048237972,
            -0.07612712,
            0.3262124,
            ...
            -0.16352308
          ],
          "passage_text": "hello world"
        },
        "_ingest": {
          "timestamp": "2023-10-05T15:15:19.691345393Z"
        }
      }
    }
  ]
}
```

创建摄取管道后，你需要为摄取创建索引并将文档摄取到索引中。要了解更多信息，请参阅[语义搜索]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/)中的[步骤 2：为摄取创建索引]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/#step-2-create-an-index-for-ingestion)和[步骤 3：将文档摄取到索引]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/#step-3-ingest-documents-into-the-index)。

## 后续步骤

- 要了解如何使用 `neural` 查询进行文本搜索，请参阅[神经查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural/)。
- 要了解有关语义搜索的更多信息，请参阅[语义搜索]({{site.url}}{{site.baseurl}}/search-plugins/semantic-search/)。
- 要了解有关在 OpenSearch 中使用模型的更多信息，请参阅[选择模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#choosing-a-model)。
- 有关完整示例，请参阅[神经搜索教程]({{site.url}}{{site.baseurl}}/search-plugins/neural-search-tutorial/)。
