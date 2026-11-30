---
layout: default
title: ML 推理（请求）
nav_order: 30
has_children: false
parent: 用户定义的搜索处理器
grand_parent: 搜索管道
---

# ML 推理搜索请求处理器
**2.16 版本引入**
{: .label .label-purple }

`ml_inference` 搜索请求处理器用于调用已注册的机器学习（ML）模型，以便使用模型输出重写查询。

**先决条件**<br>
在使用 `ml_inference` 搜索请求处理器之前，您必须在 OpenSearch 集群上托管本地 ML 模型，或者通过 ML Commons 插件将外部托管模型连接到 OpenSearch 集群。有关本地模型的更多信息，请参阅[在 OpenSearch 中使用 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。
有关外部托管模型的更多信息，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
{: .note}

## 语法

以下是 `ml-inference` 搜索请求处理器的语法：

```json
{
  "ml_inference": {
    "model_id": "<model_id>",
    "function_name": "<function_name>",
    "full_response_path": "<full_response_path>",
    "query_template": "<query_template>",
    "model_config": {
      "<model_config_field>": "<config_value>"
    },
    "model_input": "<model_input>",
    "input_map": [
      {
        "<model_input_field>": "<query_input_field>"
      }
    ],
    "output_map": [
      {
        "<query_output_field>": "<model_output_field>"
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `ml-inference` 搜索请求处理器的必需和可选参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
|:--| :--- |:---|:---|
| `model_id`| 字符串 | 必需 | 处理器使用的 ML 模型的 ID。 |
| `query_template` | 字符串   | 可选  | 用于构造包含 `new_document_field` 的新查询的查询字符串模板。通常在将搜索查询重写为新查询类型时使用。 |
| `function_name` | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 处理器中配置的 ML 模型的函数名称。对于本地模型，有效值为 `sparse_encoding`、`sparse_tokenize`、`text_embedding` 和 `text_similarity`。对于外部托管模型，有效值为 `remote`。默认为 `remote`。   |
| `model_config` | 对象    | 可选   | ML 模型的自定义配置选项。对于外部托管模型，如果设置，此配置将覆盖默认连接器参数。对于本地模型，您可以将 `model_config` 添加到 `model_input` 以覆盖注册时设置的模型配置。有关更多信息，请参阅[`model_config` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#the-model_config-object)。  |
| `model_input` | 字符串    | 外部托管模型可选<br/><br/>本地模型必需 | 定义模型期望的输入字段格式的模板。每种本地模型类型可能使用不同的输入集。对于外部托管模型，默认值为 `"{ \"parameters\": ${ml_inference.parameters} }`。 |
| `input_map` | 数组 | 如果未指定 `optional_input_map` 则必需 | 指定如何将查询字符串字段映射到模型输入字段的数组。数组的每个元素都是 `"<model_input_field>": "<query_input_field>"` 格式的映射，对应于文档字段的一次模型调用。如果未为外部托管模型指定输入映射，则所有文档字段将直接作为输入传递给模型。`input_map` 大小表示模型被调用的次数（Predict API 请求的次数）。 |
| `<model_input_field>`  | 字符串    | 必需 | 模型输入字段名称。  |
| `<query_input_field>`  | 字符串    | 必需 | 用作模型输入的查询字段的名称或 JSON 路径。 |
| `output_map`  | 数组 | 如果未指定 `optional_output_map` 则必需 | 指定如何将模型输出字段映射到查询字符串中新字段的数组。数组的每个元素都是 `"<query_output_field>": "<model_output_field>"` 格式的映射。 |
| `<query_output_field>` | 字符串    | 必需 | 存储模型输出（由 `model_output` 指定）的查询字段名称。  |
| `<model_output_field>` | 字符串    | 必需 | 要存储在 `query_output_field` 中的模型输出中字段的名称或 JSON 路径。  |
| `optional_input_map` | 数组 | 可选 | 指定当查询中存在查询字段时将其映射到模型输入的数组，格式与 `input_map` 相同。如果查询中缺少某个字段，则不会将其传递给模型。即使不存在任何可选字段，处理器也会调用模型，在这种情况下，模型不会从此映射接收任何输入，可能会返回错误。每个元素与同一位置的 `input_map` 元素合并，它们共同定义一次模型调用。当模型接受多个输入而查询仅包含其中一些输入时使用此选项，例如文本、图像或两者。 |
| `optional_output_map` | 数组 | 可选 | 指定从模型输出字段到查询字段的附加映射的数组，格式与 `output_map` 相同。每个元素与同一位置的 `output_map` 元素合并。 |
| `full_response_path`   | 布尔值   | 可选  | 如果 `model_output_field` 包含字段的完整 JSON 路径而不是字段名称，请将此参数设置为 `true`。然后将完全解析模型输出以获取字段的值。对于本地模型默认为 `true`，对于外部托管模型默认为 `false`。  |
| `ignore_missing`       | 布尔值   | 可选  | 如果为 `true` 且 `input_map` 或 `output_map` 中定义的任何输入字段缺失，则忽略此处理器。否则，缺少字段会导致失败。默认为 `false`。  |
| `ignore_failure` | 布尔值   | 可选 | 指定处理器即使遇到错误也是否继续执行。如果为 `true`，则忽略此处理器并继续搜索。如果为 `false`，则任何失败都会导致搜索被取消。默认为 `false`。  |
| `max_prediction_tasks` | 整数   | 可选  | 查询搜索期间可以运行的最大并发模型调用次数。默认为 `10`。  |
| `description`          | 字符串    | 可选   | 处理器的简要描述。  |
| `tag`                  | 字符串    | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。  |

`input_map` 和 `output_map` 映射支持用于指定复杂数据结构的标准 [JSON 路径](https://github.com/json-path/JsonPath)表示法。
{: .note}

## 使用处理器

按照以下步骤在管道中使用处理器。创建处理器时，您必须提供模型 ID、`input_map` 或 `optional_input_map`，以及 `output_map` 或 `optional_output_map`。在使用处理器测试管道之前，请确保模型已成功部署。您可以使用[获取模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/get-model/) 检查模型状态。

对于本地模型，您必须提供指定模型输入格式的 `model_input` 字段。将 `model_config` 中的任何输入字段添加到 `model_input`。

对于外部托管模型，`model_input` 字段是可选的，其默认值为 `"{ \"parameters\": ${ml_inference.parameters} }`。

### 设置

创建一个名为 `my_index` 的索引并索引两个文档：

```json
POST /my_index/_doc/1
{
  "passage_text": "I am excited",
  "passage_language": "en",
  "label": "POSITIVE",
  "passage_embedding": [
    2.3886719,
    0.032714844,
    -0.22229004
    ...]
}
```
{% include copy-curl.html %}

```json
POST /my_index/_doc/2
{
  "passage_text": "I am sad",
  "passage_language": "en",
  "label": "NEGATIVE",
  "passage_embedding": [
    1.7773438,
    0.4309082,
    1.8857422,
    0.95996094,
    ...]
}
```
{% include copy-curl.html %}

在创建的索引上运行不带搜索管道的词条查询时，查询会搜索包含查询中指定的精确词条的文档。以下查询不返回任何结果，因为查询文本与索引中的任何文档都不匹配：

```json
GET /my_index/_search
{
  "query": {
    "term": {
      "passage_text": {
        "value": "happy moments",
        "boost": 1
      }
    }
  }
}
```

通过使用模型，搜索管道可以根据模型推理动态重写词条值以增强或更改搜索结果。这意味着模型从搜索查询中获取初始输入，处理它，然后更新查询词条以反映模型推理，从而可能提高搜索结果的相关性。

### 示例：外部托管模型

以下示例使用外部托管模型配置 `ml_inference` 处理器。

**步骤 1：创建管道**

此示例演示如何为重写词条查询值的外部托管情感分析模型创建搜索管道。该模型需要一个 `inputs` 字段并在 `label` 字段中生成结果。由于未指定 `function_name`，它默认为 `remote`，表示外部托管模型。

词条查询值根据模型的输出重写。搜索请求中的 `ml_inference` 处理器需要 `input_map` 来检索模型输入的查询字段值，以及 `output_map` 来将模型输出分配给查询字符串。

在此示例中，`ml_inference` 搜索请求处理器用于以下词条查询：

```json
 {
  "query": {
    "term": {
      "label": {
        "value": "happy moments",
        "boost": 1
      }
    }
  }
}
```

以下请求创建一个重写前述词条查询的搜索管道：

```json
PUT /_search/pipeline/ml_inference_pipeline
{
  "description": "Generate passage_embedding for searched documents",
  "request_processors": [
    {
      "ml_inference": {
        "model_id": "<your model id>",
        "input_map": [
          {
            "inputs": "query.term.label.value"
          }
        ],
        "output_map": [
          {
            "query.term.label.value": "label"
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
    "inputs": [
      {
        ...
      }
    ]
  }
}
```

因此，要使用外部托管的情感分析模型，请按以下格式发送 Predict API 请求：

```json
POST /_plugins/_ml/models/cywgD5EB6KAJXDLxyDp1/_predict
{
  "parameters": {
    "inputs": "happy moments"
  }
}
```
{% include copy-curl.html %}

模型处理输入并根据输入文本的情感生成预测。在这种情况下，情感是积极的：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "label": "POSITIVE",
            "score": "0.948"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

为外部托管模型指定 `input_map` 时，您可以直接引用 `inputs` 字段，而不是提供其点路径 `parameters.inputs`：

```json
"input_map": [  
  {
    "inputs": "query.term.label.value"
  }
]
```

**步骤 2：运行管道**

创建搜索管道后，您可以使用搜索管道运行相同的词条查询：

```json
GET /my_index/_search?search_pipeline=my_pipeline_request_review
{
  "query": {
    "term": {
      "label": {
        "value": "happy moments",
        "boost": 1
      }
    }
  }
}
```
{% include copy-curl.html %}

查询词条值根据模型的输出重写。模型确定查询词条的情感为积极，因此重写后的查询如下所示：

```json
{
  "query": {
    "term": {
      "label": {
        "value": "POSITIVE",
        "boost": 1
      }
    }
  }
}
```

响应包括 `label` 字段值为 `POSITIVE` 的文档：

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
        "_id": "3",
        "_score": 0.00009405752,
        "_source": {
          "passage_text": "I am excited",
          "passage_language": "en",
          "label": "POSITIVE"
        }
      }
    ]
  }
}
```

### 示例：本地模型

以下示例展示如何使用本地模型配置 `ml_inference` 处理器，以将词条查询重写为 k-NN 查询。

**步骤 1：创建管道**

以下示例展示如何为 `huggingface/sentence-transformers/all-distilroberta-v1` 本地模型创建搜索管道。该模型是托管在 OpenSearch 集群中的[预训练句子转换器模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#sentence-transformers)。

如果使用 Predict API 调用模型，则请求如下所示：

```json
POST /_plugins/_ml/_predict/text_embedding/cleMb4kBJ1eYAeTMFFg4
{
  "text_docs": [
    "today is sunny"
  ],
  "return_number": true,
  "target_response": [
    "sentence_embedding"
  ]
}
```

使用此架构，按如下方式指定 `model_input`：

```json
 "model_input": "{ \"text_docs\": ${input_map.text_docs}, \"return_number\": ${model_config.return_number}, \"target_response\": ${model_config.target_response} }"
```

在 `input_map` 中，将 `query.term.passage_embedding.value` 查询字段映射到模型期望的 `text_docs` 字段：

```json
"input_map": [
  {
    "text_docs": "query.term.passage_embedding.value"
  } 
]
```

因为您将要转换为嵌入的字段指定为 JSON 路径，所以需要将 `full_response_path` 设置为 `true`。然后将完全解析完整的 JSON 文档以获取输入字段：

```json
"full_response_path": true
```

`query.term.passage_embedding.value` 字段中的文本将用于生成嵌入：

```json
{
  "text_docs": "happy passage"
}
```

Predict API 请求返回以下响应：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "sentence_embedding",
          "data_type": "FLOAT32",
          "shape": [
            768
          ],
          "data": [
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

模型在 `$.inference_results.*.output.*.data` 字段中生成嵌入。`output_map` 将此字段映射到查询模板中的查询字段：

```json
"output_map": [
  {
    "modelPredictionOutcome": "$.inference_results.*.output.*.data"
  }
]
```

要使用本地模型配置 `ml_inference` 搜索请求处理器，请显式指定 `function_name`。在此示例中，`function_name` 为 `text_embedding`。有关有效 `function_name` 值的信息，请参阅[配置参数](#配置参数)。

以下是使用本地模型的 `ml_inference` 处理器的最终配置：

```json
PUT /_search/pipeline/ml_inference_pipeline_local
{
  "description": "searchs reviews and generates embeddings",
  "request_processors": [
    {
      "ml_inference": {
        "function_name": "text_embedding",
        "full_response_path": true,
        "model_id": "<your model id>",
        "model_config": {
          "return_number": true,
          "target_response": [
            "sentence_embedding"
          ]
        },
        "model_input": "{ \"text_docs\": ${input_map.text_docs}, \"return_number\": ${model_config.return_number}, \"target_response\": ${model_config.target_response} }",
        "query_template": """{
        "size": 2,
        "query": {
          "knn": {
            "passage_embedding": {
              "vector": ${modelPredictionOutcome},
              "k": 5
              }
            }
           }
          }""",
        "input_map": [
          {
            "text_docs": "query.term.passage_embedding.value"
          }
        ],
        "output_map": [
          {
            "modelPredictionOutcome": "$.inference_results.*.output.*.data"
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
    "passage_embedding": {
      "value": "happy passage"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应确认处理器运行了 k-NN 查询，该查询返回文档 1 且得分较高：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.00009405752,
    "hits": [
      {
        "_index": "my_index",
        "_id": "1",
        "_score": 0.00009405752,
        "_source": {
          "passage_text": "I am excited",
          "passage_language": "en",
          "label": "POSITIVE",
          "passage_embedding": [
            2.3886719,
            0.032714844,
            -0.22229004
            ...]
        }
      },
      {
        "_index": "my_index",
        "_id": "2",
        "_score": 0.00001405052,
        "_source": {
          "passage_text": "I am sad",
          "passage_language": "en",
          "label": "NEGATIVE",
          "passage_embedding": [
            1.7773438,
            0.4309082,
            1.8857422,
            0.95996094,
            ...
          ]
        }
      }
    ]
  }
}
```

## 后续步骤

- 有关按文本和图像搜索的完整示例，请参阅[使用 ML 推理处理器的多模态搜索]({{site.url}}{{site.baseurl}}/tutorials/vector-search/semantic-search/multimodal-search-ml-inference/)。
- 有关将查询重写为向量搜索的完整示例，请参阅[使用文本分块的语义搜索]({{site.url}}{{site.baseurl}}/tutorials/vector-search/semantic-search/long-document/)。
- 有关在搜索时使用压缩嵌入的完整示例，请参阅[使用 Cohere 压缩嵌入优化向量搜索]({{site.url}}{{site.baseurl}}/tutorials/vector-search/vector-operations/optimize-compression/)。
