---
layout: default
title: Text/image embedding
parent: 摄取处理器
nav_order: 270
redirect_from:
   - /api-reference/ingest-apis/processors/text-image-embedding/
---

# Text/image embedding 处理器

`text_image_embedding` 处理器用于从文本和图像字段生成组合向量嵌入，以进行[多模态神经搜索]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/)。

**前提条件**<br>
在使用 `text_image_embedding` 处理器之前，你必须设置机器学习（ML）模型。有关更多信息，请参阅[选择模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#choosing-a-model)。
{: .note}

以下是 `text_image_embedding` 处理器的语法：

```json
{
  "text_image_embedding": {
    "model_id": "<model_id>",
    "embedding": "<vector_field>",
    "field_map": {
      "text": "<input_text_field>",
      "image": "<input_image_field>"
    }
  }
}
```
{% include copy-curl.html %}

## 参数

下表列出了 `text_image_embedding` 处理器的必需和可选参数。

| 参数  | 数据类型 | 必需/可选  | 描述  |
|:---|:---|:---|:---|
`model_id` | 字符串 | 必需 | 将用于生成嵌入的模型 ID。模型必须在 OpenSearch 中部署才能用于神经搜索。有关更多信息，请参阅[在 OpenSearch 中使用自定义模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)和[多模态搜索]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/)。
`embedding` | 字符串 | 必需 | 用于存储生成的嵌入的向量字段名称。为 `text` 和 `image` 字段生成单个嵌入。
`field_map` | 对象 | 必需 | 包含指定从中生成嵌入的字段的键值对。
`field_map.text` | 字符串 | 可选 | 用于获取文本以生成向量嵌入的字段名称。你必须至少指定一个 `text` 或 `image`。
`field_map.image`  | 字符串 | 可选 | 用于获取图像以生成向量嵌入的字段名称。你必须至少指定一个 `text` 或 `image`。
`description`  | 字符串 | 可选  | 处理器的简要描述。
`tag` | 字符串 | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。创建处理器时必须提供模型 ID。有关更多信息，请参阅[在 OpenSearch 中使用自定义模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。

**步骤 1：创建管道**

以下示例请求创建一个摄取管道，其中 `image_description` 中的文本和 `image_binary` 中的图像将被转换为向量嵌入，嵌入将存储在 `vector_embedding` 中：

```json
PUT /_ingest/pipeline/nlp-ingest-pipeline
{
  "description": "文本/图像嵌入管道",
  "processors": [
    {
      "text_image_embedding": {
        "model_id": "bQ1J8ooBpBj3wT4HVUsb",
        "embedding": "vector_embedding",
        "field_map": {
          "text": "image_description",
          "image": "image_binary"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

你可以在一个管道中设置多个处理器，以为多个字段生成嵌入。
{: .note}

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
         "image_description": "Orange table",
         "image_binary": "bGlkaHQtd29rfx43..."
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 响应

响应确认除了 `image_description` 和 `image_binary` 字段外，处理器还在 `vector_embedding` 字段中生成了向量嵌入：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "vector_embedding": [
            -0.048237972,
            -0.07612712,
            0.3262124,
            ...
            -0.16352308
          ],
          "image_description": "Orange table",
          "image_binary": "bGlkaHQtd29rfx43..."
        },
        "_ingest": {
          "timestamp": "2023-10-05T15:15:19.691345393Z"
        }
      }
    }
  ]
}
```

创建摄取管道后，你需要为摄取创建索引并将文档摄取到索引中。要了解更多信息，请参阅[多模态搜索]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/)中的[步骤 2：为摄取创建索引]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/#step-2-create-an-index-for-ingestion)和[步骤 3：将文档摄取到索引]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/#step-3-ingest-documents-into-the-index)。

## 后续步骤

- 要了解如何使用 `neural` 查询进行多模态搜索，请参阅[神经查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural/)。
- 要了解有关多模态搜索的更多信息，请参阅[多模态搜索]({{site.url}}{{site.baseurl}}/search-plugins/multimodal-search/)。
- 要了解有关在 OpenSearch 中使用模型的更多信息，请参阅[选择模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#choosing-a-model)。
- 有关完整示例，请参阅[神经搜索教程]({{site.url}}{{site.baseurl}}/search-plugins/neural-search-tutorial/)。
