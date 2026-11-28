---
layout: default
title: Vector DB 工具
has_children: false
has_toc: false
nav_order: 110
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# Vector DB 工具
**2.12 版本引入**
{: .label .label-purple }
<!-- vale on -->

这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
{: .warning}

`VectorDBTool` 执行稠密向量检索。有关 OpenSearch 向量数据库功能的更多信息，请参阅[神经搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-search/)。

## 步骤 1：注册并部署稀疏编码模型

OpenSearch 支持多种预训练模型。您可以使用这些模型之一、使用自己的自定义模型，或为外部托管的模型创建连接器。有关支持的预训练模型列表，请参阅 [OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)。有关自定义模型的更多信息，请参阅[自定义本地模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/custom-local-models/)。有关集成外部托管模型的信息，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。

在此示例中，您将使用 `huggingface/sentence-transformers/all-MiniLM-L12-v2` 预训练模型进行摄取和搜索。要将模型注册并部署到 OpenSearch，请发送以下请求：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "huggingface/sentence-transformers/all-MiniLM-L12-v2",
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
  "model_id": "Hv_PY40Bk4MTqircAVmm",
  "task_type": "REGISTER_MODEL",
  "function_name": "TEXT_EMBEDDING",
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
PUT /_ingest/pipeline/test-pipeline-local-model
{
  "description": "text embedding pipeline",
  "processors": [
    {
      "text_embedding": {
        "model_id": "Hv_PY40Bk4MTqircAVmm",
        "field_map": {
          "text": "embedding"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %} 

接下来，创建一个 k-NN 索引，将管道指定为默认管道：

```json
PUT my_test_data
{
  "mappings": {
    "properties": {
      "text": {
        "type": "text"
      },
      "embedding": {
        "type": "knn_vector",
        "dimension": 384
      }
    }
  },
  "settings": {
    "index": {
      "knn.space_type": "cosinesimil",
      "default_pipeline": "test-pipeline-local-model",
      "knn": "true"
    }
  }
}
```
{% include copy-curl.html %} 

最后，通过发送批量请求将数据摄取到索引中：

```json
POST _bulk
{"index": {"_index": "my_test_data", "_id": "1"}}
{"text": "Chart and table of population level and growth rate for the Ogden-Layton metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\nThe current metro area population of Ogden-Layton in 2023 is 750,000, a 1.63% increase from 2022.\nThe metro area population of Ogden-Layton in 2022 was 738,000, a 1.79% increase from 2021.\nThe metro area population of Ogden-Layton in 2021 was 725,000, a 1.97% increase from 2020.\nThe metro area population of Ogden-Layton in 2020 was 711,000, a 2.16% increase from 2019."}
{"index": {"_index": "my_test_data", "_id": "2"}}
{"text": "Chart and table of population level and growth rate for the New York City metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\nThe current metro area population of New York City in 2023 is 18,937,000, a 0.37% increase from 2022.\\nThe metro area population of New York City in 2022 was 18,867,000, a 0.23% increase from 2021.\\nThe metro area population of New York City in 2021 was 18,823,000, a 0.1% increase from 2020.\\nThe metro area population of New York City in 2020 was 18,804,000, a 0.01% decline from 2019."}
{"index": {"_index": "my_test_data", "_id": "3"}}
{"text": "Chart and table of population level and growth rate for the Chicago metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\nThe current metro area population of Chicago in 2023 is 8,937,000, a 0.4% increase from 2022.\\nThe metro area population of Chicago in 2022 was 8,901,000, a 0.27% increase from 2021.\\nThe metro area population of Chicago in 2021 was 8,877,000, a 0.14% increase from 2020.\\nThe metro area population of Chicago in 2020 was 8,865,000, a 0.03% increase from 2019."}
{"index": {"_index": "my_test_data", "_id": "4"}}
{"text": "Chart and table of population level and growth rate for the Miami metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\nThe current metro area population of Miami in 2023 is 6,265,000, a 0.8% increase from 2022.\\nThe metro area population of Miami in 2022 was 6,215,000, a 0.78% increase from 2021.\\nThe metro area population of Miami in 2021 was 6,167,000, a 0.74% increase from 2020.\\nThe metro area population of Miami in 2020 was 6,122,000, a 0.71% increase from 2019."}
{"index": {"_index": "my_test_data", "_id": "5"}}
{"text": "Chart and table of population level and growth rate for the Austin metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\nThe current metro area population of Austin in 2023 is 2,228,000, a 2.39% increase from 2022.\\nThe metro area population of Austin in 2022 was 2,176,000, a 2.79% increase from 2021.\\nThe metro area population of Austin in 2021 was 2,117,000, a 3.12% increase from 2020.\\nThe metro area population of Austin in 2020 was 2,053,000, a 3.43% increase from 2019."}
{"index": {"_index": "my_test_data", "_id": "6"}}
{"text": "Chart and table of population level and growth rate for the Seattle metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\nThe current metro area population of Seattle in 2023 is 3,519,000, a 0.86% increase from 2022.\\nThe metro area population of Seattle in 2022 was 3,489,000, a 0.81% increase from 2021.\\nThe metro area population of Seattle in 2021 was 3,461,000, a 0.82% increase from 2020.\\nThe metro area population of Seattle in 2020 was 3,433,000, a 0.79% increase from 2019."}
```
{% include copy-curl.html %} 

## 步骤 3：注册将运行 VectorDBTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下请求，提供步骤 1 中设置的模型的模型 ID。此模型将把您的查询编码为向量嵌入：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_VectorDB",
  "type": "flow",
  "description": "this is a test agent",
  "tools": [
    {
      "type": "VectorDBTool",
      "parameters": {
        "model_id": "Hv_PY40Bk4MTqircAVmm",
        "index": "my_test_data",
        "embedding_field": "embedding",
        "source_field": ["text"],
        "input": "${parameters.question}"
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
    "question": "what's the population increase of Seattle from 2021 to 2023"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 执行向量搜索并返回相关文档：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """{"_index":"my_test_data","_source":{"text":"Chart and table of population level and growth rate for the Seattle metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\n
          The current metro area population of Seattle in 2023 is 3,519,000, a 0.86% increase from 2022.\\n
          The metro area population of Seattle in 2022 was 3,489,000, a 0.81% increase from 2021.\\n
          The metro area population of Seattle in 2021 was 3,461,000, a 0.82% increase from 2020.\\n
          The metro area population of Seattle in 2020 was 3,433,000, a 0.79% increase from 2019."},"_id":"6","_score":0.8173238}
        {"_index":"my_test_data","_source":{"text":"Chart and table of population level and growth rate for the New York City metro area from 1950 to 2023. United Nations population projections are also included through the year 2035.\\n
        The current metro area population of New York City in 2023 is 18,937,000, a 0.37% increase from 2022.\\n
        The metro area population of New York City in 2022 was 18,867,000, a 0.23% increase from 2021.\\n
        The metro area population of New York City in 2021 was 18,823,000, a 0.1% increase from 2020.\\n
        The metro area population of New York City in 2020 was 18,804,000, a 0.01% decline from 2019."},"_id":"2","_score":0.6641471}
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
`model_id` | String | 必需 | 搜索时使用的模型的模型 ID。
`index` | String | 必需 | 要搜索的索引。
`embedding_field` | String | 必需 | 当模型对原始文本文档进行编码时，编码结果保存在一个字段中。将此字段指定为 `embedding_field`。神经搜索通过计算查询文本和文档 `embedding_field` 中文本之间的相似度分数来匹配文档和查询。
`source_field` | String | 必需 | 要返回的文档字段。您可以将多个字段作为字符串数组提供，例如 `["field1", "field2"]`。
`input` | String | 流程代理必需 | 来自流程代理参数的运行时输入。如果使用大型语言模型 (LLM)，此字段将填充 LLM 响应。
`doc_size` | Integer | 可选 | 要获取的文档数量。默认为 `2`。
`k` | Integer | 可选 | 执行神经搜索时要搜索的最近邻数量。默认为 `10`。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
