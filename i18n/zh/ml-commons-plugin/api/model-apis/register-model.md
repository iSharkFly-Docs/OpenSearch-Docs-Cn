---
layout: default
title: 注册模型
parent: 模型 API
grand_parent: ML Commons API
nav_order: 10
---

# 注册模型

特定模型的所有版本都保存在一个模型组中。你可以在将模型注册到组之前先[注册模型组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-group-apis/register-model-group/)，或者注册模型的第一个版本，从而创建该组。集群中的每个模型组名称必须全局唯一。

如果你在未先注册模型组的情况下注册模型的第一个版本，系统会自动创建一个新的模型组，其名称和访问级别如下：

- 名称：新模型组将与模型同名。由于模型组名称必须唯一，请确保你的模型名称与集群中任何模型组的名称不同。
- 访问级别：新模型组的访问级别由你在请求中传递的 `access_mode`、`backend_roles` 和 `add_all_backend_roles` 参数决定。如果你未提供这三个参数中的任何一个，当集群启用模型访问控制时，新模型组将为 `private`（私有），当模型访问控制禁用时将为 `public`（公开）。新注册的模型是分配给该模型组的第一个模型版本。

创建模型组后，提供其 `model_group_id` 以将新模型版本注册到该模型组。在这种情况下，模型名称不需要唯一。

如果你使用 OpenSearch 提供的[预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models#supported-pretrained-models)，我们建议你首先为这些模型注册一个具有唯一名称的模型组。然后将预训练模型作为版本注册到该模型组。这可确保每个模型组都具有全局唯一的模型组名称。
{: .tip}

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

如果模型大小超过 10 MB，ML Commons 会将其拆分为较小的块并将这些块保存在模型索引中。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/models/_register
```

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `deploy` | 布尔值 | 是否在注册后部署模型。部署操作通过调用[部署模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/deploy-model/) 执行。默认值为 `false`。 |

## 注册 OpenSearch 提供的预训练模型

OpenSearch 提供多个预训练模型。有关更多信息，请参阅 [OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)。

### 注册预训练的文本嵌入模型

要注册预训练的文本嵌入模型，唯一需要的参数是 `name`、`version` 和 `model_format`。

#### 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- 
`name`| 字符串 | 必需 | 模型名称。 |
`version` | 字符串 | 必需 | 模型版本。 |
`model_format` | 字符串 | 必需 | 模型文件的可移植格式。有效值为 `TORCH_SCRIPT` 和 `ONNX`。 |
`description` | 字符串 | 可选 | 模型描述。 |
`model_group_id` | 字符串 | 可选 | 要将此模型注册到的模型组的模型组 ID。 
`is_enabled`| 布尔值 | 指定模型是否启用。禁用模型会使其无法用于预测 API 请求，无论模型的部署状态如何。默认值为 `true`。

#### 示例请求：OpenSearch 提供的文本嵌入模型

```json
POST /_plugins/_ml/models/_register
{
  "name": "huggingface/sentence-transformers/msmarco-distilbert-base-tas-b",
  "version": "1.0.1",
  "model_group_id": "Z1eQf4oB5Vm0Tdw8EIP2",
  "model_format": "TORCH_SCRIPT"
}
```
{% include copy-curl.html %}

### 注册预训练的稀疏编码模型

要注册预训练的稀疏编码模型，必须将函数名称设置为 `SPARSE_ENCODING` 或 `SPARSE_TOKENIZE`。

#### 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- 
`name`| 字符串 | 必需 | 模型名称。 |
`version` | 字符串 | 必需 | 模型版本。 |
`model_format` | 字符串 | 必需 | 模型文件的可移植格式。有效值为 `TORCH_SCRIPT` 和 `ONNX`。 |
`function_name` | 字符串 | 必需 | 对于文本嵌入模型，将此参数设置为 `TEXT_EMBEDDING`。对于稀疏编码模型，将此参数设置为 `SPARSE_ENCODING` 或 `SPARSE_TOKENIZE`。对于交叉编码器模型，将此参数设置为 `TEXT_SIMILARITY`。
`model_content_hash_value` | 字符串 | 必需 | 使用 SHA-256 哈希算法生成的模型内容哈希值。
`url` | 字符串 | 必需 | 包含模型的 URL。 |
`description` | 字符串 | 可选 | 模型描述。 |
`model_group_id` | 字符串 | 可选 | 要将此模型注册到的模型组的模型组 ID。 
`is_enabled`| 布尔值 | 指定模型是否启用。禁用模型会使其无法用于预测 API 请求，无论模型的部署状态如何。默认值为 `true`。

#### 示例请求：OpenSearch 提供的稀疏编码模型

```json
POST /_plugins/_ml/models/_register
{
    "name": "amazon/neural-sparse/opensearch-neural-sparse-encoding-doc-v1",
    "version": "1.0.1",
    "model_group_id": "Z1eQf4oB5Vm0Tdw8EIP2",
    "model_format": "TORCH_SCRIPT"
}
```
{% include copy-curl.html %}

## 注册自定义模型

要在 OpenSearch 集群中本地使用自定义模型，你需要提供该模型的 URL 和配置对象。有关更多信息，请参阅[自定义本地模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/custom-local-models/)。

### 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- 
`name`| 字符串 | 必需 | 模型名称。 |
`version` | 字符串 | 必需 | 模型版本。 |
`model_format` | 字符串 | 必需 | 模型文件的可移植格式。有效值为 `TORCH_SCRIPT` 和 `ONNX`。 |
`function_name` | 字符串 | 必需 | 将此参数设置为 `SPARSE_ENCODING` 或 `SPARSE_TOKENIZE`。
`model_content_hash_value` | 字符串 | 必需 | 使用 SHA-256 哈希算法生成的模型内容哈希值。
[`model_config`](#model_config-对象)  | 对象 | 必需 | 模型的配置，包括 `model_type`、`embedding_dimension` 和 `framework_type`。`all_config` 是一个可选的 JSON 字符串，包含所有模型配置。 |
`url` | 字符串 | 必需 | 包含模型的 URL。 |
`description` | 字符串 | 可选 | 模型描述。 |
`model_group_id` | 字符串 | 可选 | 要将此模型注册到的模型组的模型组 ID。 
`is_enabled`| 布尔值 | 指定模型是否启用。禁用模型会使其无法用于预测 API 请求，无论模型的部署状态如何。默认值为 `true`。

#### `model_config` 对象

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- 
| `model_type` | 字符串 | 模型类型，例如 `bert`。对于 Hugging Face 模型，模型类型在 `config.json` 中指定。有关示例，请参阅 [`all-MiniLM-L6-v2` Hugging Face 模型 `config.json`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/blob/main/config.json#L15)。必需。 |
| `embedding_dimension` | 整数 | 模型生成的密集向量的维度。对于 Hugging Face 模型，维度在模型卡中指定。例如，在 [`all-MiniLM-L6-v2` Hugging Face 模型卡](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)中，语句 `384 维密集向量空间` 指定 384 为嵌入维度。必需。 |
| `framework_type` | 字符串 | 模型使用的框架。目前，OpenSearch 支持 `sentence_transformers` 和 `huggingface_transformers` 框架。`sentence_transformers` 模型直接输出文本嵌入，因此 ML Commons 不执行任何后处理。对于 `huggingface_transformers`，ML Commons 通过应用均值池化来获取文本嵌入。有关更多详细信息，请参阅示例 [`all-MiniLM-L6-v2` Hugging Face 模型](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)。必需。 |
| `all_config` | 字符串 | 此字段用于参考目的。你可以在此字段中指定所有模型配置。例如，如果你使用 Hugging Face 模型，可以将 `config.json` 文件压缩为一行并将其内容保存在 `all_config` 字段中。模型上传后，你可以使用获取模型 API 操作获取存储在此字段中的所有模型配置。可选。 |

你可以使用 `model_config` 对象中的以下可选字段进一步自定义预训练句子转换器模型的后处理逻辑。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `pooling_mode` | 字符串 | 后处理模型输出，可选值为 `mean`、`mean_sqrt_len`、`max`、`weightedmean` 或 `cls`。|
| `normalize_result` | 布尔值 | 设置为 `true` 时，对模型输出进行归一化，以便将其缩放到模型的标准范围。 |

#### 示例请求：自定义模型

以下示例请求注册名为 `all-MiniLM-L6-v2` 的 NLP 句子转换模型的 `1.0.0` 版本。

```json
POST /_plugins/_ml/models/_register
{
    "name": "all-MiniLM-L6-v2",
    "version": "1.0.0",
    "description": "test model",
    "model_format": "TORCH_SCRIPT",
    "model_group_id": "FTNlQ4gBYW0Qyy5ZoxfR",
    "model_content_hash_value": "c15f0d2e62d872be5b5bc6c84d2e0f4921541e29fefbef51d59cc10a8ae30e0f",
    "model_config": {
        "model_type": "bert",
        "embedding_dimension": 384,
        "framework_type": "sentence_transformers",
       "all_config": "{\"_name_or_path\":\"nreimers/MiniLM-L6-H384-uncased\",\"architectures\":[\"BertModel\"],\"attention_probs_dropout_prob\":0.1,\"gradient_checkpointing\":false,\"hidden_act\":\"gelu\",\"hidden_dropout_prob\":0.1,\"hidden_size\":384,\"initializer_range\":0.02,\"intermediate_size\":1536,\"layer_norm_eps\":1e-12,\"max_position_embeddings\":512,\"model_type\":\"bert\",\"num_attention_heads\":12,\"num_hidden_layers\":6,\"pad_token_id\":0,\"position_embedding_type\":\"absolute\",\"transformers_version\":\"4.8.2\",\"type_vocab_size\":2,\"use_cache\":true,\"vocab_size\":30522}"
    },
    "url": "https://artifacts.opensearch.org/models/ml-models/huggingface/sentence-transformers/all-MiniLM-L6-v2/1.0.1/torch_script/sentence-transformers_all-MiniLM-L6-v2-1.0.1-torch_script.zip"
}
```
{% include copy-curl.html %}

## 注册托管在第三方平台上的模型

要注册托管在第三方平台上的模型，你可以先创建一个独立连接器并提供该连接器的 ID，或者为模型指定一个内部连接器。有关更多信息，请参阅[为第三方 ML 平台创建连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。

### 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- 
`name`| 字符串 | 必需 | 模型名称。 |
`function_name` | 字符串 | 必需 | 将此参数设置为 `SPARSE_ENCODING` 或 `SPARSE_TOKENIZE`。
`connector_id` | 可选 | 必需 | 托管在第三方平台上的模型的独立连接器的连接器 ID。有关更多信息，请参阅[独立连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#creating-a-standalone-connector)。你必须提供 `connector_id` 或 `connector`。
`connector` | 对象 | 必需 | 包含托管在第三方平台上的模型的连接器规范。有关更多信息，请参阅[为特定模型创建连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#creating-a-connector-for-a-specific-model)。你必须提供 `connector_id` 或 `connector`。
`description` | 字符串 | 可选 | 模型描述。 |
`model_group_id` | 字符串 | 可选 | 要将此模型注册到的模型组的模型组 ID。 
`is_enabled`| 布尔值 | 指定模型是否启用。禁用模型会使其无法用于预测 API 请求，无论模型的部署状态如何。默认值为 `true`。

#### 示例请求：使用独立连接器的远程模型

```json
POST /_plugins/_ml/models/_register
{
    "name": "openAI-gpt-3.5-turbo",
    "function_name": "remote",
    "model_group_id": "1jriBYsBq7EKuKzZX131",
    "description": "test model",
    "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```
{% include copy-curl.html %}

#### 示例请求：连接器作为模型一部分指定的远程模型

```json
POST /_plugins/_ml/models/_register
{
    "name": "openAI-GPT-3.5: internal connector",
    "function_name": "remote",
    "model_group_id": "lEFGL4kB4ubqQRzegPo2",
    "description": "test model",
    "connector": {
        "name": "OpenAI Connector",
        "description": "The connector to public OpenAI model service for GPT 3.5",
        "version": 1,
        "protocol": "http",
        "parameters": {
            "endpoint": "api.openai.com",
            "max_tokens": 7,
            "temperature": 0,
            "model": "text-davinci-003"
        },
        "credential": {
            "openAI_key": "..."
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "url": "https://${parameters.endpoint}/v1/completions",
                "headers": {
                    "Authorization": "Bearer ${credential.openAI_key}"
                },
                "request_body": "{ \"model\": \"${parameters.model}\", \"prompt\": \"${parameters.prompt}\", \"max_tokens\": ${parameters.max_tokens}, \"temperature\": ${parameters.temperature} }"
            }
        ]
    }
}
```
{% include copy-curl.html %}

#### 示例响应

OpenSearch 返回 `task_id` 和任务 `status`。

```json
{
  "task_id" : "ew8I44MBhyWuIwnfvDIH", 
  "status" : "CREATED"
}
```

## 检查模型注册状态

要查看模型注册的状态并检索为新模型版本创建的模型 ID，请将 `task_id` 作为路径参数传递给任务 API：

```json
GET /_plugins/_ml/tasks/<task_id>
```
{% include copy-curl.html %}

响应包含模型版本的模型 ID：

```json
{
  "model_id": "Qr1YbogBYOqeeqR7sI9L",
  "task_type": "DEPLOY_MODEL",
  "function_name": "TEXT_EMBEDDING",
  "state": "COMPLETED",
  "worker_node": [
    "N77RInqjTSq_UaLh1k0BUg"
  ],
  "create_time": 1685478486057,
  "last_update_time": 1685478491090,
  "is_async": true
}
```
