---
layout: default
title: ML 推理（响应）
nav_order: 40
has_children: false
parent: 用户定义的搜索处理器
grand_parent: 搜索管道
---

# ML 推理搜索响应处理器
**2.16 版本引入**
{: .label .label-purple }

`ml_inference` 搜索响应处理器用于调用已注册的机器学习（ML）模型，以便将其输出作为新字段合并到搜索结果中的文档中。

**先决条件**<br>
在使用 `ml_inference` 搜索响应处理器之前，您必须在 OpenSearch 集群上托管本地 ML 模型，或者通过 ML Commons 插件将外部托管模型连接到 OpenSearch 集群。有关本地模型的更多信息，请参阅[在 OpenSearch 中使用 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。有关外部托管模型的更多信息，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
{: .note}

## 语法

以下是 `ml-inference` 搜索响应处理器的语法：

```json
{
  "ml_inference": {
    "model_id": "<model_id>",
    "function_name": "<function_name>",
    "full_response_path": "<full_response_path>",
    "model_config":{
      "<model_config_field>": "<config_value>"
    },
    "model_input": "<model_input>",
    "input_map": [
      {
        "<model_input_field>": "<document_field>"
      }
    ],
    "output_map": [
      {
        "<new_document_field>": "<model_output_field>"
      }
    ],
    "override": "<override>",
    "one_to_one": false
  }
}
```
{% include copy-curl.html %}

## 请求正文字段

下表列出了 `ml-inference` 搜索响应处理器的必需和可选参数。

| 参数 | 数据类型 | 必需/可选 | 描述  |
|:--| :--- | :--- |:---|
| `model_id` | 字符串 | 必需 | 处理器使用的 ML 模型的 ID。 |
| `function_name`        | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 处理器中配置的 ML 模型的函数名称。对于本地模型，有效值为 `sparse_encoding`、`sparse_tokenize`、`text_embedding` 和 `text_similarity`。对于外部托管模型，有效值为 `remote`。默认为 `remote`。 |
| `model_config`         | 对象    | 可选   | ML 模型的自定义配置选项。对于外部托管模型，如果设置，此配置将覆盖默认连接器参数。对于本地模型，您可以将 `model_config` 添加到 `model_input` 以覆盖注册时设置的模型配置。有关更多信息，请参阅[`model_config` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#the-model_config-object)。 |
| `model_input`          | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 定义模型期望的输入字段格式的模板。每种本地模型类型可能使用不同的输入集。对于外部托管模型，默认值为 `"{ \"parameters\": ${ml_inference.parameters} }`。 |
| `input_map`            | 数组 | 外部托管模型可选<br/><br/>本地模型必需 | 指定如何将搜索响应中的文档字段映射到模型输入字段的数组。数组的每个元素都是 `"<model_input_field>": "<document_field>"` 格式的映射，对应于文档字段的一次模型调用。如果未为外部托管模型指定输入映射，则所有文档字段将直接作为输入传递给模型。`input_map` 大小表示模型被调用的次数（Predict API 请求的次数）。 |
| `<model_input_field>`  | 字符串    | 外部托管模型可选<br/><br/>本地模型必需  | 模型输入字段名称。 |
| `<document_field>`     | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 搜索响应中用作模型输入的文档字段的名称或 JSON 路径。  |
| `output_map`           | 数组 | 外部托管模型可选<br/><br/>本地模型必需 | 指定如何将模型输出字段映射到搜索响应文档中新字段的数组。数组的每个元素都是 `"<new_document_field>": "<model_output_field>"` 格式的映射。 |
| `<new_document_field>` | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 存储模型输出（由 `model_output` 指定）的文档中新字段的名称。如果未为外部托管模型指定输出映射，则模型输出中的所有字段都将添加到新文档字段中。  |
| `<model_output_field>` | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 要存储在 `new_document_field` 中的模型输出中字段的名称或 JSON 路径。  |
| `full_response_path`   | 布尔值   | 可选   | 如果 `model_output_field` 包含字段的完整 JSON 路径而不是字段名称，请将此参数设置为 `true`。然后将完全解析模型输出以获取字段的值。对于本地模型默认为 `true`，对于外部托管模型默认为 `false`。  |
| `ignore_missing`       | 布尔值   | 可选  | 如果为 `true` 且 `input_map` 或 `output_map` 中定义的任何输入字段缺失，则忽略此处理器。否则，缺少字段会导致失败。默认为 `false`。 |
| `ignore_failure`       | 布尔值   | 可选  | 指定处理器即使遇到错误也是否继续执行。如果为 `true`，则忽略此处理器并继续搜索。如果为 `false`，则任何失败都会导致搜索被取消。默认为 `false`。 |
| `override`             | 布尔值   | 可选   | 如果响应中的文档已包含名为 `<new_document_field>` 的字段，则相关。如果 `override` 为 `false`，则跳过输入字段。如果为 `true`，则新模型输出将覆盖现有字段值。默认为 `false`。  |
| `max_prediction_tasks` | 整数   | 可选  | 文档搜索期间可以运行的最大并发模型调用次数。默认为 `10`。  |
| `one_to_one`           | 布尔值    | 可选  | 将此参数设置为 `true` 以对每个文档调用一次模型（发出一个 Predict API 请求）。默认值（`false`）指定使用搜索响应中的所有文档调用模型，发出一个 Predict API 请求。 |
| `description`          | 字符串    | 可选  | 处理器的简要描述。 |
| `tag`                  | 字符串    | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。 |

`input_map` 和 `output_map` 映射支持用于指定复杂数据结构的标准 [JSON 路径](https://github.com/json-path/JsonPath)表示法。
{: .note}

### 设置

创建一个名为 `my_index` 的索引并索引一个文档以解释映射：

```json
POST /my_index/_doc/1
{
  "passage_text": "hello world"
}
```
{% include copy-curl.html %}

## 使用处理器

按照以下步骤在管道中使用处理器。创建处理器时，您必须提供模型 ID。在使用处理器测试管道之前，请确保模型已成功部署。您可以使用[获取模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/get-model/) 检查模型状态。

对于本地模型，您必须提供指定模型输入格式的 `model_input` 字段。将 `model_config` 中的任何输入字段添加到 `model_input`。

对于远程模型，`model_input` 字段是可选的，其默认值为 `"{ \"parameters\": ${ml_inference.parameters} }`。

### 示例：本地模型

以下示例展示如何使用本地模型配置 `ml_inference` 搜索响应处理器。

**步骤 1：创建管道**

以下示例展示如何为 `huggingface/sentence-transformers/all-distilroberta-v1` 本地模型创建搜索管道。该模型是托管在 OpenSearch 集群中的[预训练句子转换器模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#sentence-transformers)。

如果使用 Predict API 调用模型，则请求如下所示：

```json
POST /_plugins/_ml/_predict/text_embedding/cleMb4kBJ1eYAeTMFFg4
{
  "text_docs":[ "today is sunny"],
  "return_number": true,
  "target_response": ["sentence_embedding"]
}
```

使用此架构，按如下方式指定 `model_input`：

```json
 "model_input": "{ \"text_docs\": ${input_map.text_docs}, \"return_number\": ${model_config.return_number}, \"target_response\": ${model_config.target_response} }"
```

在 `input_map` 中，将 `passage_text` 文档字段映射到模型期望的 `text_docs` 字段：

```json
"input_map": [
  {
    "text_docs": "passage_text"
  }
]
```

因为您将要转换为嵌入的字段指定为 JSON 路径，所以需要将 `full_response_path` 设置为 `true`。然后将完全解析完整的 JSON 文档以获取输入字段：

```json
"full_response_path": true
```

`passage_text` 字段中的文本将用于生成嵌入：

```json
{
  "passage_text": "hello world"
}
```

Predict API 请求返回以下响应：

```json
{
  "inference_results" : [
    {
      "output" : [
        {
          "name" : "sentence_embedding",
          "data_type" : "FLOAT32",
          "shape" : [
            768
          ],
          "data" : [
            0.25517133,
            -0.28009856,
            0.48519906,
            ...
          ]
        }
      ]
    }
  ]
}
```

模型在 `$.inference_results.*.output.*.data` 字段中生成嵌入。`output_map` 将此字段映射到搜索响应文档中新创建的 `passage_embedding` 字段：

```json
"output_map": [
  {
    "passage_embedding": "$.inference_results.*.output.*.data"
  }
]
```

要使用本地模型配置 `ml_inference` 搜索响应处理器，请显式指定 `function_name`。在此示例中，`function_name` 为 `text_embedding`。有关有效 `function_name` 值的信息，请参阅[请求字段](#请求正文字段)。

以下是使用本地模型的 `ml_inference` 搜索响应处理器的最终配置：

```json
PUT /_search/pipeline/ml_inference_pipeline_local
{
  "description": "search passage and generates embeddings",
  "response_processors": [
    {
      "ml_inference": {
        "function_name": "text_embedding",
        "full_response_path": true,
        "model_id": "<your model id>",
        "model_config": {
          "return_number": true,
          "target_response": ["sentence_embedding"]
        },
        "model_input": "{ \"text_docs\": ${input_map.text_docs}, \"return_number\": ${model_config.return_number}, \"target_response\": ${model_config.target_response} }",
        "input_map": [
          {
            "text_docs": "passage_text"
          }
        ],
        "output_map": [
          {
            "passage_embedding": "$.inference_results.*.output.*.data"
          }
        ],
        "ignore_missing": true,
        "ignore_failure": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 2：运行管道**

运行以下查询，在请求中提供管道名称：

```json
GET /my_index/_search?search_pipeline=ml_inference_pipeline_local
{
"query": {
  "term": {
    "passage_text": {
      "value": "hello"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 响应

响应确认处理器已在 `passage_embedding` 字段中生成了文本嵌入：

```json
{
  "took": 288,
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
    "max_score": 0.00009405752,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 0.00009405752,
        "_source": {
          "passage_text": "hello world",
          "passage_embedding": [
            0.017304314,
            -0.021530833,
            0.050184276,
            0.08962978,
            ...]
        }
      }
    ]
  }
}
```

### 示例：外部托管文本嵌入模型

以下示例展示如何使用外部托管模型配置 `ml_inference` 搜索响应处理器。

**步骤 1：创建管道**

以下示例展示如何为外部托管文本嵌入模型创建搜索管道。该模型需要一个 `input` 字段并在 `data` 字段中生成结果。它将 `passage_text` 字段中的文本转换为文本嵌入并将嵌入存储在 `passage_embedding` 字段中。处理器配置中未显式指定 `function_name`，因此它默认为 `remote`，表示外部托管模型：

```json
PUT /_search/pipeline/ml_inference_pipeline
{
  "description": "Generate passage_embedding when search documents",
  "response_processors": [
    {
      "ml_inference": {
        "model_id": "<your model id>",
        "input_map": [
          {
            "input": "passage_text"
          }
        ],
        "output_map": [
          {
            "passage_embedding": "data"
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

向外部托管模型发出 Predict API 请求时，所有必要的字段和参数通常包含在 `parameters` 对象中：

```json
POST /_plugins/_ml/models/cleMb4kBJ1eYAeTMFFg4/_predict
{
  "parameters": {
    "input": [
      {
        ...
      }
    ]
  }
}
```

为外部托管模型指定 `input_map` 时，您可以直接引用 `input` 字段，而不是提供其点路径 `parameters.input`：

```json
"input_map": [
  {
    "input": "passage_text"
  }
]
```

**步骤 2：运行管道**

运行以下查询，在请求中提供管道名称：

```json
GET /my_index/_search?search_pipeline=ml_inference_pipeline_local
{
  "query": {
    "match_all": {
    }
  }
}
```
{% include copy-curl.html %}

响应确认处理器已在 `passage_embedding` 字段中生成了文本嵌入。`_source` 中的文档现在包含 `passage_text` 和 `passage_embedding` 字段：

```json
{
  "took": 288,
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
    "max_score": 0.00009405752,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 0.00009405752,
        "_source": {
          "passage_text": "hello world",
          "passage_embedding": [
            0.017304314,
            -0.021530833,
            0.050184276,
            0.08962978,
            ...]
        }
      }
      }
    ]
  }
}
```

### 示例：外部托管大型语言模型

此示例演示如何配置 `ml_inference` 搜索响应处理器以与外部托管的大型语言模型（LLM）配合使用，并将模型的响应映射到搜索扩展对象。使用 `ml_inference` 处理器，您可以启用 LLM 直接在响应中总结搜索结果。摘要包含在搜索响应的 `ext` 字段中，提供对 AI 生成的见解与原始搜索结果的无缝访问。

**先决条件**

您必须为此用例配置外部托管的 LLM。有关外部托管模型的更多信息，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。注册 LLM 后，您可以使用以下请求进行测试。此请求需要提供 `prompt` 和 `context` 字段：

```json
POST /_plugins/_ml/models/KKne6JIBAs32TwoK-FFR/_predict
{
  "parameters": {
    "prompt":"\n\nHuman: You are a professional data analysist. You will always answer question: Which month had the lowest customer acquisition cost per new customer? based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say I don't know. Context: ${parameters.context.toString()}. \n\n Assistant:",
    "context":"Customer acquisition cost: January: $50, February: $45, March: $40. New customers: January: 500, February: 600, March: 750"
  }
}
```
{% include copy-curl.html %}

响应在 `inference_results` 字段中包含模型输出：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "response": """ Based on the data provided:

                        - Customer acquisition cost in January was $50 and new customers were 500. So cost per new customer was $50/500 = $0.10
                        - Customer acquisition cost in February was $45 and new customers were 600. So cost per new customer was $45/600 = $0.075
                        - Customer acquisition cost in March was $40 and new customers were 750. So cost per new customer was $40/750 = $0.053
            
                        Therefore, the month with the lowest customer acquisition cost per new customer was March, at $0.053."""
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

**步骤 1：创建管道**

为注册的模型创建搜索管道。该模型需要一个 `context` 字段作为输入。模型响应总结 `review` 字段中的文本并将摘要存储在搜索响应的 `ext.ml_inference.llm_response` 字段中：

```json
PUT /_search/pipeline/my_pipeline_request_review_llm
{
  "response_processors": [
    {
      "ml_inference": {
        "tag": "ml_inference",
        "description": "This processor is going to run llm",
        "model_id": "EOF6wJIBtDGAJRTD4kNg",
        "function_name": "REMOTE",
        "input_map": [
          {
            "context": "review"
          }
        ],
        "output_map": [
          {
            "ext.ml_inference.llm_response": "response"
          }
        ],
        "model_config": {
          "prompt": "\n\nHuman: You are a professional data analysist. You will always answer question: Which month had the lowest customer acquisition cost per new customer? based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say I don't know. Context: ${parameters.context.toString()}. \n\n Assistant:"
        },
        "ignore_missing": false,
        "ignore_failure": false
      }
    }
  ]
}
```
{% include copy-curl.html %}

在此配置中，您提供了以下参数：

- `model_id` 参数指定生成式 AI 模型的 ID。
- `function_name` 参数设置为 `REMOTE`，表示模型是外部托管的。
- `input_map` 参数将文档中的 review 字段映射到模型期望的 context 字段。
- `output_map` 参数指定模型的响应应存储在搜索响应中的 `ext.ml_inference.llm_response` 中。
- `model_config` 参数包含一个提示，告诉模型如何处理输入并生成摘要。

**步骤 2：索引示例文档**

索引一些示例文档以测试管道：

```json
POST /_bulk
{"index":{"_index":"review_string_index","_id":"1"}}
{"review":"Customer acquisition cost: January: $50, New customers: January: 500."}
{"index":{"_index":"review_string_index","_id":"2"}}
{"review":"Customer acquisition cost: February: $45, New customers: February: 600."}
{"index":{"_index":"review_string_index","_id":"3"}}
{"review":"Customer acquisition cost: March: $40, New customers: March: 750."}
```
{% include copy-curl.html %}

**步骤 3：运行管道**

使用管道运行搜索查询：

```json
GET /review_string_index/_search?search_pipeline=my_pipeline_request_review_llm
{
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

响应包括原始文档和 `ext.ml_inference.llm_response` 字段中生成的摘要：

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
      "value": 3,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "review_string_index",
        "_id": "1",
        "_score": 1,
        "_source": {
          "review": "Customer acquisition cost: January: $50, New customers: January: 500."
        }
      },
      {
        "_index": "review_string_index",
        "_id": "2",
        "_score": 1,
        "_source": {
          "review": "Customer acquisition cost: February: $45, New customers: February: 600."
        }
      },
      {
        "_index": "review_string_index",
        "_id": "3",
        "_score": 1,
        "_source": {
          "review": "Customer acquisition cost: March: $40, New customers: March: 750."
        }
      }
    ]
  },
  "ext": {
    "ml_inference": {
      "llm_response": """ Based on the context provided:

      - Customer acquisition cost in January was $50 and new customers were 500. So the cost per new customer was $50/500 = $0.10

      - Customer acquisition cost in February was $45 and new customers were 600. So the cost per new customer was $45/600 = $0.075

      - Customer acquisition cost in March was $40 and new customers were 750. So the cost per new customer was $40/750 = $0.053

      Therefore, the month with the lowest customer acquisition cost per new customer was March, as it had the lowest cost per customer of $0.053."""
    }
  }
}
```

### 示例：使用文本相似度模型重排序搜索结果

以下示例展示如何使用文本相似度模型配置 `ml_inference` 搜索响应处理器。

**先决条件**

您必须为此用例配置外部托管的文本相似度模型。有关外部托管模型的更多信息，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。注册文本相似度模型后，您可以使用以下请求进行测试。此请求需要在 `inputs` 字段中提供 `text` 和 `text_pair` 字段：

```json
POST /_plugins/_ml/models/Ialx65IBAs32TwoK1lXf/_predict
{
  "parameters": {
    "inputs":
    {
      "text": "I like you",
      "text_pair": "I hate you"
    }
  }
}
```
{% include copy-curl.html %}

模型为每个输入文档返回相似度分数：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "label": "LABEL_0",
            "score": 0.022704314440488815
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 1：索引示例文档**

创建索引并添加一些示例文档：

```json
POST _bulk
{"index":{"_index":"demo-index-0","_id":"1"}}
{"diary":"I hate you"}
{"index":{"_index":"demo-index-0","_id":"2"}}
{"diary":"I love you"}
{"index":{"_index":"demo-index-0","_id":"3"}}
{"diary":"I dislike you"}
```
{% include copy-curl.html %}

**步骤 2：创建搜索管道**

在此示例中，您将创建一个在 `one-to-one` 推理模式下使用文本相似度模型的搜索管道，分别处理搜索结果中的每个文档。此设置允许模型为每个文档发出一个预测请求，为每个搜索命中提供特定的相关性见解。使用 `input_map` 将搜索请求映射到查询文本时，JSON 路径必须以 `$._request` 或 `_request` 开头：

```json
PUT /_search/pipeline/my_rerank_pipeline
{
  "response_processors": [
    {
      "ml_inference": {
        "tag": "ml_inference",
        "description": "This processor runs ml inference during search response",
        "model_id": "Ialx65IBAs32TwoK1lXf",
        "model_input":"""{"parameters":{"inputs":{"text":"${input_map.text}","text_pair":"${input_map.text_pair}"}}}""",
        "function_name": "REMOTE",
        "input_map": [
          {
            "text": "diary",
            "text_pair":"$._request.query.term.diary.value"
          }
        ],
        "output_map": [
          {
            "rank_score": "$.score"
          }
        ],
        "full_response_path": false,
        "model_config": {},
        "ignore_missing": false,
        "ignore_failure": false,
        "one_to_one": true
        },
        "rerank": {
          "by_field": {
            "target_field": "rank_score",
            "remove_target_field": true
          }
        }
    }
  ]
}
```
{% include copy-curl.html %}

在此配置中，您提供了以下参数：

- `model_id` 参数指定文本相似度模型的唯一标识符。
- `function_name` 参数设置为 `REMOTE`，表示模型是外部托管的。
- `input_map` 参数将每个文档中的 `diary` 字段映射到模型的 `text` 输入，并将搜索查询词条映射到 `text_pair` 输入。`$._request` 前缀使 JSON 路径从搜索请求而不是文档中读取，因此 `$._request.query.term.diary.value` 解析为 `diary` 字段上 `term` 查询的 `value`。对于步骤 3 中的搜索请求，此值为 `today`。
- `output_map` 参数将模型的分数映射到每个文档中名为 `rank_score` 的字段。
- `model_input` 参数格式化模型的输入，确保它与 Predict API 期望的结构匹配。
- `one_to_one` 参数设置为 `true`，确保模型分别处理每个文档，而不是将多个文档批量处理在一起。
- `ignore_missing` 参数设置为 `false`，如果文档中缺少映射的字段，则导致处理器失败。
- `ignore_failure` 参数设置为 `false`，如果 ML 推理处理器遇到错误，则导致整个管道失败。

`rerank` 处理器在 ML 推理之后应用。它根据 ML 模型生成的 `rank_score` 字段重新排序文档，然后从最终结果中删除此字段。

**步骤 3：运行管道**

现在使用创建的管道执行搜索：

```json
GET /demo-index-0/_search?search_pipeline=my_rerank_pipeline
{
  "query": {
    "term": {
      "diary": {
        "value": "today"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包括原始文档及其重排序分数：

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
      "value": 3,
      "relation": "eq"
    },
    "max_score": 0.040183373,
    "hits": [
      {
        "_index": "demo-index-0",
        "_id": "1",
        "_score": 0.040183373,
        "_source": {
          "diary": "I hate you"
        }
      },
      {
        "_index": "demo-index-0",
        "_id": "2",
        "_score": 0.022628736,
        "_source": {
          "diary": "I love you"
        }
      },
      {
        "_index": "demo-index-0",
        "_id": "3",
        "_score": 0.0073115323,
        "_source": {
          "diary": "I dislike you"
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

- 有关使用外部托管交叉编码器模型按字段重排序的完整示例，请参阅[使用外部托管交叉编码器模型按字段重排序]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field-cross-encoder/)。
- 有关使用 Cohere Rerank 按字段重排序结果的教程，请参阅[使用 Cohere Rerank 按字段重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-by-field/)。
