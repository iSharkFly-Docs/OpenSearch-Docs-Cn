---
layout: default
title: 连接器输入和输出
has_children: false
nav_order: 15
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# 连接器输入和输出
**2.9 版本引入**
{: .label .label-purple }

连接器构建 OpenSearch 发送到模型 API 的请求，并将模型响应转换为 OpenSearch 所需的格式。

## 请求体模板

以下连接器摘录显示了决定请求体的字段。`actions` 数组中的每个对象定义连接器支持的一个操作。`request_body` 字段是请求体的模板。模板包含格式为 `${parameters.<parameter_name>}` 的占位符。在此示例中，模板包含 `model` 和 `messages` 占位符：

```json
{
  "parameters": {
    "model": "gpt-4o-mini"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://api.openai.com/v1/chat/completions",
      "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": ${parameters.messages} }"
    }
  ]
}
```

当您发送[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 请求时，OpenSearch 会将每个占位符替换为相应的参数值，并将结果发送到模型。OpenSearch 从预测 API 请求获取参数值，或者如果请求未提供该值，则从连接器 `parameters` 对象获取。在此示例中，`model` 默认为 `gpt-4o-mini`，因此预测 API 请求只需提供 `messages`。

OpenSearch 将每个值插入模板时不会添加引号。如果占位符的值是字符串，请用引号括起来，如前面示例中的 `model`。如果占位符的值是数字、布尔值或 JSON 数组或对象，请不要用引号括起来，如 `messages`。OpenSearch 会转义预测 API 请求中提供的字符串值中的特殊字符，例如引号。有关例外情况，请参见[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/#request-body-fields) 中的 `parameters` 字段。

`url` 字段也可以包含参数占位符，例如 `"url": "https://${parameters.endpoint}/v1/chat/completions"`，其中连接器 `parameters` 对象提供 `endpoint` 值。要在标头中使用参数占位符，请参见[动态标头替换]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/dynamic-header-substitution/)。

要向模型平台进行身份验证，连接器操作可以在其 `headers` 对象中包含 `${credential.<credential_name>}` 占位符，例如 `"Authorization": "Bearer ${credential.openAI_key}"`。OpenSearch 使用连接器 `credential` 对象中的值填充这些占位符。凭证占位符仅在标头中填充，预测 API 请求无法提供凭证值。

## 输入格式

OpenSearch 接受以下格式之一的输入。当您直接调用模型时，请将输入作为参数提供。某些 OpenSearch 功能始终以不同的格式发送其输入，连接器预处理函数会将其转换为参数。要测试这些功能使用的连接器，请以相同的格式发送预测 API 请求。

| 输入格式 | 请求体字段 | 何时使用 |
| :--- | :--- | :--- |
| [参数](#providing-input-as-parameters) | `parameters` | 直接调用任何外部托管的模型。`ml_inference` 处理器也使用此格式。 |
| [文本文档](#providing-input-as-text-documents) | `text_docs` | 测试 `text_embedding` 摄取处理器或 `neural` 查询使用的嵌入模型连接器。 |
| [文本相似性输入](#providing-input-for-text-similarity) | `query_text` 和 `text_docs` | 测试 `rerank` 搜索处理器使用的重排序模型连接器。 |

## 以参数形式提供输入

在预测请求中，`parameters` 对象将占位符名称映射到值：每个键命名一个占位符，其值替换该占位符。为连接器 `parameters` 对象中没有默认值的每个占位符提供一个值。

以下示例使用[创建独立连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#creating-a-standalone-connector)中显示的 OpenAI 聊天连接器。连接器 `parameters` 对象为 `endpoint` 和 `model` 提供默认值。`request_body` 模板包含 `model` 和 `messages` 占位符。因为 `messages` 没有默认值，所以每个预测请求都必须提供它。

使用此连接器[注册模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/#step-2-register-an-externally-hosted-model)后，在预测 API 请求中提供 `messages` 值：

```json
POST /_plugins/_ml/models/{model_id}/_predict
{
  "parameters": {
    "messages": [
      {
        "role": "user",
        "content": "Hello"
      }
    ]
  }
}
```
{% include copy-curl.html %}

OpenSearch 使用请求中的 `messages` 值和连接器中的 `model` 值填充模板，并将以下请求体发送到模型：

```json
{ "model": "gpt-4o-mini", "messages": [{"role":"user","content":"Hello"}] }
```

预测 API 响应中的 `dataAsMap` 对象包含模型响应：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "id": "chatcmpl-7e6s5DYEutmM677UZokF9eH40dIY7",
            "object": "chat.completion",
            "model": "gpt-4o-mini",
            "choices": [
              {
                "index": 0,
                "message": {
                  "role": "assistant",
                  "content": "Hello! How can I assist you today?"
                },
                "finish_reason": "stop"
              }
            ]
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

要覆盖连接器默认值，请在请求中提供该参数。例如，以下请求将模型设置为 `gpt-4o`：

```json
POST /_plugins/_ml/models/{model_id}/_predict
{
  "parameters": {
    "model": "gpt-4o",
    "messages": [
      {
        "role": "user",
        "content": "Hello"
      }
    ]
  }
}
```
{% include copy-curl.html %}

`ml_inference` 摄取处理器也以参数形式提供输入。它的 `input_map` 将文档字段映射到参数名称。有关更多信息，请参见 [ML 推理处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/ml-inference/)。

## 以文本文档形式提供输入

嵌入功能，例如 `text_embedding` 摄取处理器和 `neural` 查询，将其输入作为字符串的 `text_docs` 数组发送。嵌入模型的连接器使用以下函数在此格式和模型 API 之间进行转换：

- 预处理函数将 `text_docs` 数组转换为填充请求体模板的参数。
- 后处理函数将模型响应转换为 OpenSearch 所需的嵌入格式。

例如，以下连接器使用内置的 OpenAI 预处理和后处理函数：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "OpenAI embedding connector",
  "description": "The connector to the OpenAI embeddings API",
  "version": 1,
  "protocol": "http",
  "parameters": {
    "model": "text-embedding-3-small"
  },
  "credential": {
    "openAI_key": "<openai_key>"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://api.openai.com/v1/embeddings",
      "headers": {
        "Authorization": "Bearer ${credential.openAI_key}"
      },
      "request_body": "{ \"input\": ${parameters.input}, \"model\": \"${parameters.model}\" }",
      "pre_process_function": "connector.pre_process.openai.embedding",
      "post_process_function": "connector.post_process.openai.embedding"
    }
  ]
}
```
{% include copy-curl.html %}

要使用这些功能发送的输入测试连接器，请在预测 API 请求中提供 `text_docs` 数组。将 `algorithm` 查询参数设置为 `text_embedding`，以便 OpenSearch 读取 `text_docs` 字段：

```json
POST /_plugins/_ml/models/{model_id}/_predict?algorithm=text_embedding
{
  "text_docs": ["red shoes", "blue hat"]
}
```
{% include copy-curl.html %}

预处理函数将字符串转换为 `input` 参数，OpenSearch 将以下请求体发送到模型：

```json
{ "input": ["red shoes","blue hat"], "model": "text-embedding-3-small" }
```

如果连接器未定义预处理函数，OpenSearch 使用 `connector.pre_process.default.embedding`，它也将字符串转换为 `input` 参数。

后处理函数从模型响应中提取嵌入。预测 API 响应为每个字符串包含一个嵌入：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "sentence_embedding",
          "data_type": "FLOAT32",
          "shape": [1536],
          "data": [-0.0147, 0.0362, ...]
        },
        {
          "name": "sentence_embedding",
          "data_type": "FLOAT32",
          "shape": [1536],
          "data": [0.0081, -0.0215, ...]
        }
      ],
      "status_code": 200
    }
  ]
}
```

如果您不指定算法，OpenSearch 只读取 `parameters` 对象，因此模板占位符没有值，请求将失败。您也可以将算法指定为路径参数。有关更多信息，请参见[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)。

如果连接器未定义后处理函数，预测 API 响应将包含未更改的模型响应。有关每个内置函数接受的输入和产生的输出，请参见[内置预处理和后处理函数](#built-in-pre--and-post-processing-functions)。要编写自己的函数，请参见[自定义预处理和后处理函数](#custom-pre--and-post-processing-functions)。

如果连接器使用内置预处理函数，您也可以在 `parameters` 对象中提供输入。例如，发送 `{"parameters": {"input": ["red shoes", "blue hat"]}}` 会产生与前面 `text_docs` 请求相同的模型请求体。
{: .note}

## 为文本相似性提供输入

`rerank` 搜索处理器将其输入作为 `query_text` 字符串和包含每个搜索结果文本的 `text_docs` 数组发送。重排序模型的连接器必须定义一个预处理函数，将此输入转换为参数，因为 OpenSearch 没有为文本相似性输入提供默认的预处理函数。

例如，以下连接器使用内置的 Cohere Rerank 函数：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Cohere rerank connector",
  "description": "The connector to the Cohere Rerank API",
  "version": 1,
  "protocol": "http",
  "parameters": {
    "model": "rerank-english-v3.0"
  },
  "credential": {
    "cohere_key": "<cohere_key>"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://api.cohere.ai/v1/rerank",
      "headers": {
        "Authorization": "Bearer ${credential.cohere_key}"
      },
      "request_body": "{ \"documents\": ${parameters.documents}, \"query\": \"${parameters.query}\", \"top_n\": ${parameters.top_n}, \"model\": \"${parameters.model}\" }",
      "pre_process_function": "connector.pre_process.cohere.rerank",
      "post_process_function": "connector.post_process.cohere.rerank"
    }
  ]
}
```
{% include copy-curl.html %}

要使用 `rerank` 处理器发送的输入测试连接器，请在预测 API 请求中提供 `query_text` 和 `text_docs`。将 `algorithm` 查询参数设置为 `text_similarity`，以便 OpenSearch 读取这些字段：

```json
POST /_plugins/_ml/models/{model_id}/_predict?algorithm=text_similarity
{
  "query_text": "Which shoes are waterproof?",
  "text_docs": ["Waterproof hiking boots", "Canvas sneakers"]
}
```
{% include copy-curl.html %}

预处理函数将输入转换为 `query`、`documents` 和 `top_n` 参数，OpenSearch 将以下请求体发送到模型：

```json
{ "documents": ["Waterproof hiking boots","Canvas sneakers"], "query": "Which shoes are waterproof?", "top_n": 2, "model": "rerank-english-v3.0" }
```

后处理函数从模型响应中提取相关性分数。预测 API 响应为 `text_docs` 中的每个字符串包含一个分数，顺序相同：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "similarity",
          "data_type": "FLOAT32",
          "shape": [1],
          "data": [0.9]
        },
        {
          "name": "similarity",
          "data_type": "FLOAT32",
          "shape": [1],
          "data": [0.6]
        }
      ],
      "status_code": 200
    }
  ]
}
```

有关重排序搜索结果的更多信息，请参见[重排序搜索结果]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/reranking-search-results/)。

## 内置预处理和后处理函数

预处理函数将 `text_docs` 输入或文本相似性输入转换为填充连接器请求体模板的参数。后处理函数将模型响应转换为 OpenSearch 所需的格式。要使用内置函数，请在连接器 `actions` 数组元素的 `pre_process_function` 或 `post_process_function` 字段中指定其名称。有关输入格式的更多信息，请参见[输入格式](#input-formats)。

如果输入是 `text_docs` 且连接器未定义预处理函数，OpenSearch 使用 `connector.pre_process.default.embedding` 函数。文本相似性输入需要预处理函数。如果输入是 `parameters` 对象，OpenSearch 使用对象中的值填充请求体模板。

下表列出了内置预处理函数。

| 函数 | 用于 | 输入 | 返回的参数 |
| :--- | :--- | :--- | :--- |
| `connector.pre_process.default.embedding` | Amazon SageMaker 模型或其他接受字符串数组的嵌入模型 | `text_docs` | 返回包含 `text_docs` 数组的 `input` 参数。 |
| `connector.pre_process.openai.embedding` | OpenAI 和 Azure OpenAI 嵌入模型 | `text_docs` | 返回包含 `text_docs` 数组的 `input` 参数。 |
| `connector.pre_process.cohere.embedding` | Cohere Embed 模型，包括 Amazon Bedrock 中的 Cohere Embed 模型 | `text_docs` | 返回包含 `text_docs` 数组的 `texts` 参数。 |
| `connector.pre_process.cohere.multimodal_embedding` | Cohere Embed 模型，用于图像输入 | 包含图像数据 URI 的 `text_docs` | 返回包含 `text_docs` 数组的 `images` 参数。 |
| `connector.pre_process.bedrock.embedding` | Amazon Bedrock 中的 Amazon Titan Text Embeddings 模型 | `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputText` 参数。 |
| `connector.pre_process.bedrock.multimodal_embedding` | Amazon Bedrock 中的 Amazon Titan Multimodal Embeddings | 包含文本（可选后跟图像）的 `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputText` 参数，如果 `text_docs` 包含第二个字符串，则返回包含该字符串的 `inputImage` 参数。 |
| `connector.pre_process.bedrock.nova.embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings | `text_docs`，其中第一个字符串是纯文本或包含 `text`、`image`、`video` 或 `audio` 字段的 JSON 对象 | 返回包含匹配字段值的 `text`、`image`、`video` 或 `audio` 参数。纯文本输入返回 `text` 参数。 |
| `connector.pre_process.bedrock.nova.text_embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings，用于文本输入 | `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputText` 参数。 |
| `connector.pre_process.bedrock.nova.image_embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings，用于图像输入 | `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputImage` 参数。 |
| `connector.pre_process.bedrock.nova.video_embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings，用于视频输入 | `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputVideo` 参数。 |
| `connector.pre_process.bedrock.nova.audio_embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings，用于音频输入 | `text_docs` | 返回包含 `text_docs` 中第一个字符串的 `inputAudio` 参数。 |
| `connector.pre_process.default.rerank` | 接受查询、文档数组和要返回的结果数量的重排序模型，例如您在 Amazon SageMaker 上部署的模型 | `query_text` 和 `text_docs`（文本相似性输入，例如来自 `rerank` 搜索处理器） | 返回包含查询文本的 `query` 参数、包含 `text_docs` 数组的 `documents` 参数，以及包含 `text_docs` 中字符串数量的 `top_n` 参数。 |
| `connector.pre_process.cohere.rerank` | Cohere Rerank 模型 | `query_text` 和 `text_docs`（文本相似性输入，例如来自 `rerank` 搜索处理器） | 返回包含查询文本的 `query` 参数、包含 `text_docs` 数组的 `documents` 参数，以及包含 `text_docs` 中字符串数量的 `top_n` 参数。 |
| `connector.pre_process.bedrock.rerank` | 通过 Amazon Bedrock Rerank API 访问的重排序模型，例如 Amazon Rerank。有关示例，请参见[使用 Amazon Bedrock 模型重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-bedrock/)。 | `query_text` 和 `text_docs`（文本相似性输入，例如来自 `rerank` 搜索处理器） | 以 Amazon Bedrock Rerank API 格式返回 `queries`、`sources` 和 `numberOfResults` 参数。 |

下表列出了内置后处理函数。对于每个函数，该表提供了包含嵌入或结果的模型响应字段的 JSON 路径。

| 函数 | 用于 | 响应字段（JSON 路径） |
| :--- | :--- | :--- |
| `connector.post_process.default.embedding` | Amazon SageMaker 模型或其他返回二维数组的嵌入模型 | `$[*]`：顶级数组的每个条目。 |
| `connector.post_process.openai.embedding` | OpenAI 和 Azure OpenAI 嵌入模型 | `$.data[*].embedding` |
| `connector.post_process.cohere.embedding` | Cohere Embed 模型，包括 Amazon Bedrock 中的 Cohere Embed 模型 | `$.embeddings` |
| `connector.post_process.cohere_v2.embedding.float` | 使用 v2 API 的 Cohere Embed 模型，用于 `float` 嵌入 | `$.embeddings.float` |
| `connector.post_process.cohere_v2.embedding.int8` | 使用 v2 API 的 Cohere Embed 模型，用于 `int8` 嵌入 | `$.embeddings.int8` |
| `connector.post_process.cohere_v2.embedding.uint8` | 使用 v2 API 的 Cohere Embed 模型，用于 `uint8` 嵌入 | `$.embeddings.uint8` |
| `connector.post_process.cohere_v2.embedding.binary` | 使用 v2 API 的 Cohere Embed 模型，用于 `binary` 嵌入 | `$.embeddings.binary` |
| `connector.post_process.cohere_v2.embedding.ubinary` | 使用 v2 API 的 Cohere Embed 模型，用于 `ubinary` 嵌入 | `$.embeddings.ubinary` |
| `connector.post_process.bedrock.embedding` | Amazon Bedrock 中的 Amazon Titan Text Embeddings V1 和 Amazon Titan Multimodal Embeddings | `$.embedding` |
| `connector.post_process.bedrock_v2.embedding.float` | Amazon Bedrock 中的 Amazon Titan Text Embeddings V2，用于 `float` 嵌入 | `$.embeddingsByType.float` |
| `connector.post_process.bedrock_v2.embedding.binary` | Amazon Bedrock 中的 Amazon Titan Text Embeddings V2，用于 `binary` 嵌入 | `$.embeddingsByType.binary` |
| `connector.post_process.bedrock.nova.embedding` | Amazon Bedrock 中的 Amazon Nova Multimodal Embeddings | `$.embeddings[*].embedding` |
| `connector.post_process.default.rerank` | 返回包含 `index` 和 `relevance_score` 的结果顶级数组的重排序模型，例如您在 Amazon SageMaker 上部署的模型 | `$[*]`：顶级数组的每个条目。预测 API 响应按输入文档的顺序为每个文档包含一个分数。 |
| `connector.post_process.cohere.rerank` | Cohere Rerank 模型 | `$.results` |
| `connector.post_process.bedrock.rerank` | 通过 Amazon Bedrock Rerank API 访问的重排序模型，例如 Amazon Rerank。有关示例，请参见[使用 Amazon Bedrock 模型重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-bedrock/)。 | `$.results` |
| `connector.post_process.mlcommons.passthrough` | 以预测 API 格式返回响应的端点，例如另一个 OpenSearch 集群中的 ML Commons 或 OpenSearch Agent Server。有关示例，请参见[在代理服务器中填充模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/agent-server/)。 | `$`：整个响应。如果响应包含 `inference_results` 数组，该函数返回数组中的 `output` 对象，因此预测 API 响应不会包含嵌套在另一个 `inference_results` 数组中的一个 `inference_results` 数组。 |

## 默认嵌入函数

当您使用[语义搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/semantic-search/)时，OpenSearch 将文本发送到模型并需要返回嵌入。[OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)接受并返回这些格式。但是，托管在外部平台上的模型可能期望不同的格式。例如，部署在 Amazon SageMaker 上的模型可能接受字符串数组并为每个字符串返回一个嵌入。默认嵌入函数 `connector.pre_process.default.embedding` 和 `connector.post_process.default.embedding` 在这些格式之间进行转换。

以下示例请求创建一个使用默认函数的 Amazon SageMaker 文本嵌入连接器。连接器未定义预处理函数，因此 OpenSearch 使用 `connector.pre_process.default.embedding`：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Sagemaker text embedding connector",
  "description": "The connector to Sagemaker",
  "version": 1,
  "protocol": "aws_sigv4",
  "credential": {
    "access_key": "<YOUR SAGEMAKER ACCESS KEY>",
    "secret_key": "<YOUR SAGEMAKER SECRET KEY>",
    "session_token": "<YOUR AWS SECURITY TOKEN>"
  },
  "parameters": {
    "region": "ap-northeast-1",
    "service_name": "sagemaker"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://runtime.sagemaker.ap-northeast-1.amazonaws.com/endpoints/<endpoint_name>/invocations",
      "headers": {
        "content-type": "application/json"
      },
      "post_process_function": "connector.post_process.default.embedding",
      "request_body": "${parameters.input}"
    }
  ]
}
```
{% include copy-curl.html %}

将 `request_body` 模板设置为 `${parameters.input}`，以便 OpenSearch 将字符串数组作为整个请求体发送。
{: .important}

### 预处理函数

`connector.pre_process.default.embedding` 函数将 `text_docs` 输入转换为 `input` 参数。例如，以下输入包含两个字符串：

```json
{
  "text_docs": ["hello", "world"]
}
```

该函数将此输入转换为以下参数：

```json
{
  "parameters": {
    "input": ["hello", "world"]
  }
}
```

然后 `${parameters.input}` 请求体模板将列表发送到模型，因此模型输入格式必须是字符串列表，例如：

```json
["hello", "world"]
```

### 后处理函数

`connector.post_process.default.embedding` 函数解析模型响应并将其转换为 OpenSearch 所需的嵌入格式。

远程文本嵌入模型输出必须是二维浮点数组，其中每个元素表示输入列表中一个字符串的嵌入。例如，以下二维数组对应于列表 `["hello", "world"]` 的嵌入：

```json
[
  [
    -0.048237994,
    -0.07612697,
    ...
  ],
  [
    0.32621247,
    0.02328475,
    ...
  ]
]
```

## 自定义预处理和后处理函数

如果内置函数不支持您的模型 API 的请求或响应格式，请将您自己的函数编写为 [Painless]({{site.url}}{{site.baseurl}}/scripting/painless/) 脚本。

自定义预处理函数从 `params` 读取输入，例如 `params.text_docs`，并返回包含 `parameters` 对象的 JSON 字符串。`parameters` 对象中的值填充 `request_body` 模板。

自定义后处理函数从 `params` 读取模型响应。如果响应是 JSON 对象，`params` 包含其字段，例如 `params.embedding`。如果响应是 JSON 数组，`params.result` 包含该数组。该函数返回包含一个输出对象或输出对象数组的 JSON 字符串。每个输出对象包含一个 `name` 字段，以及用于嵌入的 `data_type`、`shape` 和 `data` 字段，或用于其他输出的 `dataAsMap` 对象。要转义插入到返回 JSON 中的字符串中的特殊字符，请调用内置的 `escape()` 函数。如果函数返回的字符串不是有效的 JSON，预测 API 响应将在 `dataAsMap.response` 中包含该字符串。

例如，以下预处理函数将 `text_docs` 中的第一个字符串发送到 `inputText` 参数中的 Amazon Bedrock Titan 嵌入模型：

```js
StringBuilder builder = new StringBuilder();
builder.append("\"");
String first = params.text_docs[0];
builder.append(first);
builder.append("\"");
def parameters = "{" + "\"inputText\":" + builder + "}";
return "{" + "\"parameters\":" + parameters + "}";
```

以下后处理函数将模型响应的 `embedding` 字段转换为输出对象：

```js
def name = "sentence_embedding";
def dataType = "FLOAT32";
if (params.embedding == null || params.embedding.length == 0) {
  return params.message;
}
def shape = [params.embedding.length];
def json = "{" +
  "\"name\":\"" + name + "\"," +
  "\"data_type\":\"" + dataType + "\"," +
  "\"shape\":" + shape + "," +
  "\"data\":" + params.embedding +
  "}";
return json;
```

要使用这些函数，请在连接器操作的 `pre_process_function` 和 `post_process_function` 字段中将每个脚本作为字符串提供：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Amazon Bedrock Connector: embedding",
  "description": "The connector to the Bedrock Titan embedding model",
  "version": 1,
  "protocol": "aws_sigv4",
  "parameters": {
    "region": "<YOUR AWS REGION>",
    "service_name": "bedrock"
  },
  "credential": {
    "access_key": "<YOUR AWS ACCESS KEY>",
    "secret_key": "<YOUR AWS SECRET KEY>",
    "session_token": "<YOUR AWS SECURITY TOKEN>"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://bedrock-runtime.us-east-1.amazonaws.com/model/amazon.titan-embed-text-v1/invoke",
      "headers": {
        "content-type": "application/json",
        "x-amz-content-sha256": "required"
      },
      "request_body": "{ \"inputText\": \"${parameters.inputText}\" }",
      "pre_process_function": "\n    StringBuilder builder = new StringBuilder();\n    builder.append(\"\\\"\");\n    String first = params.text_docs[0];\n    builder.append(first);\n    builder.append(\"\\\"\");\n    def parameters = \"{\" +\"\\\"inputText\\\":\" + builder + \"}\";\n    return  \"{\" +\"\\\"parameters\\\":\" + parameters + \"}\";",
      "post_process_function": "\n      def name = \"sentence_embedding\";\n      def dataType = \"FLOAT32\";\n      if (params.embedding == null || params.embedding.length == 0) {\n        return params.message;\n      }\n      def shape = [params.embedding.length];\n      def json = \"{\" +\n                 \"\\\"name\\\":\\\"\" + name + \"\\\",\" +\n                 \"\\\"data_type\\\":\\\"\" + dataType + \"\\\",\" +\n                 \"\\\"shape\\\":\" + shape + \",\" +\n                 \"\\\"data\\\":\" + params.embedding +\n                 \"}\";\n      return json;\n    "
    }
  ]
}
```
{% include copy-curl.html %}

## 下一步

- 要为没有 OpenSearch 提供的蓝图的模型编写连接器定义，请参见[创建自定义蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。
- 有关所有连接器字段的描述，请参见[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#request-body-fields)。
- 有关所有预测 API 参数和请求字段，请参见[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)。
