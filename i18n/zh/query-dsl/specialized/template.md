---
layout: default
title: Template
parent: AI 和向量搜索查询
nav_order: 70
---

# Template 查询
**2.19 版本引入**
{: .label .label-purple }

使用 `template` 查询创建包含占位符变量的搜索查询。占位符使用 `"${variable_name}"` 语法指定（请注意，变量必须用引号括起来）。当您提交搜索请求时，这些占位符保持未解析状态，直到它们被搜索请求处理器处理。当您的初始搜索请求包含需要在运行时转换或生成的数据时，这种方法特别有用。

例如，您可能在使用 [ml_inference 搜索请求处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/ml-inference-search-request/)时使用模板查询，该处理器在搜索过程中将文本输入转换为向量嵌入。处理器将在最终查询执行前用生成的值替换占位符。

有关完整示例，请参阅[使用模板查询进行查询重写]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/template-query/)。

本页记录的 `template` 查询使用由搜索请求处理器（如 ML 推理）在运行时解析的占位符变量。如果您想使用 Mustache 语法（`{{variable}}`）创建可重用的参数化查询，请参阅 [Search Template API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/)。
{: .note}

## 示例

以下示例显示了一个带有 `"vector": "${text_embedding}"` 占位符的模板 k-NN 查询。占位符 `"${text_embedding}"` 将被 `ml_inference` 搜索请求处理器从 `text` 输入字段生成的嵌入替换：

```json
GET /template-knn-index/_search?search_pipeline=my_knn_pipeline
{
  "query": {
    "template": {
      "knn": {
        "text_embedding": {
          "vector": "${text_embedding}", // 向量字段的占位符
          "k": 2
        }
      }
    }
  },
  "ext": {
    "ml_inference": {
      "text": "sneakers" // ml_inference 处理器的输入文本
    }
  }
}
```
{% include copy-curl.html %}

要将模板查询与搜索请求处理器一起使用，您需要配置搜索管道。以下是 `ml_inference` 搜索请求处理器的示例配置。`input_map` 将文档字段映射到模型输入。在此示例中，文档中的 `ext.ml_inference.text` 源字段映射到 `inputText` 字段---模型的预期输入字段。`output_map` 将模型输出映射到文档字段。在此示例中，模型的 `embedding` 输出字段映射到文档中的 `text_embedding` 目标字段：

```json
PUT /_search/pipeline/my_knn_pipeline
{
  "request_processors": [
    {
      "ml_inference": {
        "model_id": "Sz-wFZQBUpPSu0bsJTBG",
        "input_map": [
          {
            "inputText": "ext.ml_inference.text" // 从请求映射输入文本
          }
        ],
        "output_map": [
          {
            "text_embedding": "embedding" // 将输出映射到占位符
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

在 `ml_inference` 搜索请求处理器运行后，搜索请求被重写。`vector` 字段包含处理器生成的嵌入，`text_embedding` 字段包含处理器输出：

```json
GET /template-knn-1/_search
{
  "query": {
    "template": {
      "knn": {
        "text_embedding": {
          "vector": [0.6328125, 0.26953125, ...], 
          "k": 2
        }
      }
    }
  },
  "ext": {
    "ml_inference": {
      "text": "sneakers",
      "text_embedding": [0.6328125, 0.26953125, ...] 
    }
  }
}
```
{% include copy-curl.html %}

## 限制

模板查询需要至少一个搜索请求处理器才能解析占位符。搜索请求处理器必须配置为生成管道中预期的变量。

## 后续步骤

- 有关完整示例，请参阅[模板查询]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/template-query/)。
