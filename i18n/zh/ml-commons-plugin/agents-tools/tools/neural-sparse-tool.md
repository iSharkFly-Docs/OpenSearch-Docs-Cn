---
layout: default
title: Neural Sparse Search 工具
has_children: false
has_toc: false
nav_order: 50
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# Neural Sparse Search 工具
**2.12 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

`NeuralSparseSearchTool` 执行稀疏向量检索。有关神经稀疏搜索的更多信息，请参阅[神经稀疏搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-sparse-search/)。

## 步骤 1：注册并部署稀疏编码模型

OpenSearch 支持多种预训练的稀疏编码模型。您可以使用这些模型之一或您自己的自定义模型。有关支持的预训练模型列表，请参阅[稀疏编码模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#sparse-encoding-models)。有关更多信息，请参阅 [OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)和[自定义本地模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/custom-local-models/)。

在此示例中，您将使用 `amazon/neural-sparse/opensearch-neural-sparse-encoding-v1` 预训练模型进行摄取和搜索。要将模型注册并部署到 OpenSearch，请发送以下请求：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "amazon/neural-sparse/opensearch-neural-sparse-encoding-v1",
  "version": "1.0.1",
  "model_format": "TORCH_SCRIPT"
}
```
{% include copy-curl.html %} 

OpenSearch 返回模型注册和部署任务的任务 ID：

```json
{
  "task_id": "M_9KY40Bk4MTqirc5lP8",
  "status": "CREATED"
}
```

您可以通过调用任务 API 来监控任务状态：

```json
GET _plugins/_ml/tasks/M_9KY40Bk4MTqirc5lP8
```
{% include copy-curl.html %} 

模型注册和部署后，任务 `state` 变为 `COMPLETED`，OpenSearch 返回模型的模型 ID：

```json
{
  "model_id": "Nf9KY40Bk4MTqirc6FO7",
  "task_type": "REGISTER_MODEL",
  "function_name": "SPARSE_ENCODING",
  "state": "COMPLETED",
  "worker_node": [
    "UyQSTQ3nTFa3IP6IdFKoug"
  ],
  "create_time": 1706767869692,
  "last_update_time": 1706767935556,
  "is_async": true
}
```

## 步骤 2：将数据摄取到索引中

首先，您将设置一个摄取管道，使用上一步设置的稀疏编码模型对文档进行编码：

```json
PUT /_ingest/pipeline/pipeline-sparse
{
  "description": "An sparse encoding ingest pipeline",
  "processors": [
    {
      "sparse_encoding": {
        "model_id": "Nf9KY40Bk4MTqirc6FO7",
        "field_map": {
          "passage_text": "passage_embedding"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %} 

接下来，创建一个索引，将管道指定为默认管道：

```json
PUT index_for_neural_sparse
{
  "settings": {
    "default_pipeline": "pipeline-sparse"
  },
  "mappings": {
    "properties": {
      "passage_embedding": {
        "type": "rank_features"
      },
      "passage_text": {
        "type": "text"
      }
    }
  }
}
```
{% include copy-curl.html %} 

最后，通过发送批量请求将数据摄取到索引中：

```json
POST _bulk
{ "index" : { "_index" : "index_for_neural_sparse", "_id" : "1" } }
{ "passage_text" : "company AAA has a history of 123 years" }
{ "index" : { "_index" : "index_for_neural_sparse", "_id" : "2" } }
{ "passage_text" : "company AAA has over 7000 employees" }
{ "index" : { "_index" : "index_for_neural_sparse", "_id" : "3" } }
{ "passage_text" : "Jack and Mark established company AAA" }
{ "index" : { "_index" : "index_for_neural_sparse", "_id" : "4" } }
{ "passage_text" : "company AAA has a net profit of 13 millions in 2022" }
{ "index" : { "_index" : "index_for_neural_sparse", "_id" : "5" } }
{ "passage_text" : "company AAA focus on the large language models domain" }
```
{% include copy-curl.html %} 

## 步骤 3：注册将运行 NeuralSparseSearchTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下请求，提供步骤 1 中设置的模型的模型 ID。此模型将把您的查询编码为稀疏向量嵌入：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Neural_Sparse_Agent_For_RAG",
  "type": "flow",
  "tools": [
    {
      "type": "NeuralSparseSearchTool",
      "parameters": {
        "description":"use this tool to search data from the knowledge base of company AAA",
        "model_id": "Nf9KY40Bk4MTqirc6FO7",
        "index": "index_for_neural_sparse",
        "embedding_field": "passage_embedding",
        "source_field": ["passage_text"],
        "input": "${parameters.question}",
        "doc_size":2
      }
    }
  ]
}
```
{% include copy-curl.html %} 

有关参数描述，请参阅[注册参数](#注册参数)。

OpenSearch 返回代理 ID：

```json
{
  "agent_id": "9X7xWI0Bpc3sThaJdY9i"
}
```

## 步骤 4：运行代理

在运行代理之前，请确保添加示例 OpenSearch Dashboards `Sample web logs` 数据集。要了解更多信息，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/quickstart#adding-sample-data)。

然后，通过发送以下请求来运行代理：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question":"how many employees does AAA have?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回推理结果：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """{"_index":"index_for_neural_sparse","_source":{"passage_text":"company AAA has over 7000 employees"},"_id":"2","_score":30.586042}
{"_index":"index_for_neural_sparse","_source":{"passage_text":"company AAA has a history of 123 years"},"_id":"1","_score":16.088133}
"""
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`model_id` | String | 必需 | 搜索时使用的稀疏编码模型的模型 ID。
`index` | String | 必需 | 要搜索的索引。
`embedding_field` | String | 必需 | 当神经稀疏模型对原始文本文档进行编码时，编码结果保存在一个字段中。将此字段指定为 `embedding_field`。神经稀疏搜索通过计算查询文本和文档 `embedding_field` 中文本之间的相似度分数来匹配文档和查询。
`source_field` | String | 必需 | 要返回的文档字段。您可以将多个字段作为字符串数组提供，例如 `["field1", "field2"]`。
`input` | String | 流程代理必需 | 来自流程代理参数的运行时输入。如果使用大型语言模型 (LLM)，此字段将填充 LLM 响应。
`name` | String | 可选 | 工具名称。当 LLM 需要为任务选择适当的工具时很有用。
`description` | String | 可选 | 工具的描述。当 LLM 需要为任务选择适当的工具时很有用。
`doc_size` | Integer | 可选 | 要获取的文档数量。默认为 `2`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
