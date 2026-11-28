---
layout: default
title: 自定义模型
parent: 在 OpenSearch 中使用机器学习模型
grand_parent: 集成机器学习模型
nav_order: 120
---

# 自定义本地模型
**2.9 版本正式发布**
{: .label .label-purple }

要在本地使用自定义模型，您可以将其上传到 OpenSearch 集群。

## 模型支持

从 OpenSearch 2.6 开始，OpenSearch 支持本地文本嵌入模型。

从 OpenSearch 2.11 开始，OpenSearch 支持本地稀疏编码模型。

从 OpenSearch 2.12 开始，OpenSearch 支持本地交叉编码器模型。

在 CentOS 7 操作系统上运行本地模型不受支持。此外，并非所有本地模型都可以在所有硬件和操作系统上运行。
{: .important}

## 准备模型

对于文本嵌入和稀疏编码模型，您必须在模型 zip 文件中提供 tokenizer JSON 文件。

对于稀疏编码模型，请确保您的输出格式为 `{"output":<sparse_vector>}`，以便 ML Commons 可以对稀疏向量进行后处理。

如果您在自己的数据集上微调稀疏模型，您可能还想使用自己的稀疏分词器模型。最好在 tokenizer 模型 zip 文件中提供您自己的 [IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) JSON 文件，因为这会在查询中使用 tokenizer 模型时提高查询性能。或者，您可以使用 OpenSearch 提供的通用 [IDF（来自 MSMARCO）](https://artifacts.opensearch.org/models/ml-models/amazon/neural-sparse/opensearch-neural-sparse-tokenizer-v1/1.0.0/torch_script/opensearch-neural-sparse-tokenizer-v1-1.0.0.zip)。如果未提供 IDF 文件，则每个标记的默认权重设置为 1，这可能会影响稀疏神经搜索的性能。

### 模型格式

要在 OpenSearch 中使用模型，您需要将模型导出为可移植格式。从 2.5 版本开始，OpenSearch 仅支持 [TorchScript](https://pytorch.org/docs/stable/jit.html) 和 [ONNX](https://onnx.ai/) 格式。

您必须在上传到 OpenSearch 之前将模型文件保存为 zip 格式。为确保 ML Commons 可以上传您的模型，请在上传之前压缩您的 TorchScript 文件。有关示例，请下载 TorchScript [模型文件](https://github.com/opensearch-project/ml-commons/blob/2.x/ml-algorithms/src/test/resources/org/opensearch/ml/engine/algorithms/text_embedding/all-MiniLM-L6-v2_torchscript_sentence-transformer.zip)。

此外，您必须为模型 zip 文件计算 SHA256 校验和，注册模型时需要提供该校验和。例如，在 UNIX 上，使用以下命令获取校验和：

```bash
shasum -a 256 sentence-transformers_paraphrase-mpnet-base-v2-1.0.0-onnx.zip
```

### 模型大小

大多数深度学习模型超过 100 MB，使其难以放入单个文档中。OpenSearch 将模型文件分成较小的块存储在模型索引中。为 OpenSearch 集群分配 ML 或数据节点时，请确保正确调整 ML 节点的大小，以便在进行 ML 推理时有足够的内存。

## 先决条件

要将自定义模型上传到 OpenSearch，您需要在 OpenSearch 集群之外准备它。您可以使用预训练模型，例如来自 [Hugging Face](https://huggingface.co/) 的模型，或根据您的需求训练新模型。

### 集群设置

此示例使用没有专用 ML 节点的简单设置，并允许在非 ML 节点上运行模型。

在具有专用 ML 节点的集群上，指定 `"only_run_on_ml_node": "true"` 以获得更好的性能。更多信息，请参阅 [ML Commons 集群设置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/cluster-settings/)。

为确保此基本本地设置有效，请指定以下集群设置：

```json
PUT _cluster/settings
{
  "persistent": {
    "plugins": {
      "ml_commons": {
        "allow_registering_model_via_url": "true",
        "only_run_on_ml_node": "false",
        "model_access_control_enabled": "true",
        "native_memory_threshold": "99"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 步骤 1：注册模型组

要注册模型，您有以下选项：

- 您可以使用 `model_group_id` 将模型版本注册到现有模型组。
- 如果您不使用 `model_group_id`，ML Commons 会创建一个带有新模型组的模型。

要注册模型组，请发送以下请求：

```json
POST /_plugins/_ml/model_groups/_register
{
  "name": "local_model_group",
  "description": "A model group for local models"
}
```
{% include copy-curl.html %}

响应包含模型组 ID，您将使用它来将模型注册到此模型组：

```json
{
 "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
 "status": "CREATED"
}
```

要了解有关模型组的更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 步骤 2：注册本地模型

要将远程模型注册到步骤 1 中创建的模型组，请在以下请求中提供步骤 1 中的模型组 ID：

```json
POST /_plugins/_ml/models/_register
{
  "name": "huggingface/sentence-transformers/msmarco-distilbert-base-tas-b",
  "version": "1.0.1",
  "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
  "description": "This is a port of the DistilBert TAS-B Model to sentence-transformers model: It maps sentences & paragraphs to a 768 dimensional dense vector space and is optimized for the task of semantic search.",
  "model_task_type": "TEXT_EMBEDDING",
  "model_format": "TORCH_SCRIPT",
  "model_content_size_in_bytes": 266352827,
  "model_content_hash_value": "acdc81b652b83121f914c5912ae27c0fca8fabf270e6f191ace6979a19830413",
  "model_config": {
    "model_type": "distilbert",
    "embedding_dimension": 768,
    "framework_type": "sentence_transformers",
    "all_config": "{\"_name_or_path\":\"old_models/msmarco-distilbert-base-tas-b/0_Transformer\",\"activation\":\"gelu\",\"architectures\":[\"DistilBertModel\"],\"attention_dropout\":0.1,\"dim\":768,\"dropout\":0.1,\"hidden_dim\":3072,\"initializer_range\":0.02,\"max_position_embeddings\":512,\"model_type\":\"distilbert\",\"n_heads\":12,\"n_layers\":6,\"pad_token_id\":0,\"qa_dropout\":0.1,\"seq_classif_dropout\":0.2,\"sinusoidal_pos_embds\":false,\"tie_weights_\":true,\"transformers_version\":\"4.7.0\",\"vocab_size\":30522}"
  },
  "created_time": 1676073973126,
  "url": "https://artifacts.opensearch.org/models/ml-models/huggingface/sentence-transformers/msmarco-distilbert-base-tas-b/1.0.1/torch_script/sentence-transformers_msmarco-distilbert-base-tas-b-1.0.1-torch_script.zip"
}
```
{% include copy-curl.html %}

请注意，在 OpenSearch Dashboards 中，使用三引号（`"""`）包装 `all_config` 字段内容会自动转义字段内的引号并提供更好的可读性：

```json
POST /_plugins/_ml/models/_register
{
  "name": "huggingface/sentence-transformers/msmarco-distilbert-base-tas-b",
  "version": "1.0.1",
  "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
  "description": "This is a port of the DistilBert TAS-B Model to sentence-transformers model: It maps sentences & paragraphs to a 768 dimensional dense vector space and is optimized for the task of semantic search.",
  "model_task_type": "TEXT_EMBEDDING",
  "model_format": "TORCH_SCRIPT",
  "model_content_size_in_bytes": 266352827,
  "model_content_hash_value": "acdc81b652b83121f914c5912ae27c0fca8fabf270e6f191ace6979a19830413",
  "model_config": {
    "model_type": "distilbert",
    "embedding_dimension": 768,
    "framework_type": "sentence_transformers",
    "all_config": """{"_name_or_path":"old_models/msmarco-distilbert-base-tas-b/0_Transformer","activation":"gelu","architectures":["DistilBertModel"],"attention_dropout":0.1,"dim":768,"dropout":0.1,"hidden_dim":3072,"initializer_range":0.02,"max_position_embeddings":512,"model_type":"distilbert","n_heads":12,"n_layers":6,"pad_token_id":0,"qa_dropout":0.1,"seq_classif_dropout":0.2,"sinusoidal_pos_embds":false,"tie_weights_":true,"transformers_version":"4.7.0","vocab_size":30522}"""
  },
  "created_time": 1676073973126,
  "url": "https://artifacts.opensearch.org/models/ml-models/huggingface/sentence-transformers/msmarco-distilbert-base-tas-b/1.0.1/torch_script/sentence-transformers_msmarco-distilbert-base-tas-b-1.0.1-torch_script.zip"
}
```
{% include copy.html %}

有关注册 API 参数的描述，请参阅[注册模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/)。`model_task_type` 对应于模型类型。对于文本嵌入模型，将此参数设置为 `TEXT_EMBEDDING`。对于稀疏编码模型，将此参数设置为 `SPARSE_ENCODING` 或 `SPARSE_TOKENIZE`。对于交叉编码器模型，将此参数设置为 `TEXT_SIMILARITY`。

OpenSearch 返回注册操作的任务 ID：

```json
{
  "task_id": "cVeMb4kBJ1eYAeTMFFgj",
  "status": "CREATED"
}
```

要检查操作的状态，请将任务 ID 提供给[获取任务]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/)：

```bash
GET /_plugins/_ml/tasks/cVeMb4kBJ1eYAeTMFFgj
```
{% include copy-curl.html %}

当操作完成时，状态变为 `COMPLETED`：

```json
{
  "model_id": "cleMb4kBJ1eYAeTMFFg4",
  "task_type": "REGISTER_MODEL",
  "function_name": "REMOTE",
  "state": "COMPLETED",
  "worker_node": [
    "XPcXLV7RQoi5m8NI_jEOVQ"
  ],
  "create_time": 1689793598499,
  "last_update_time": 1689793598530,
  "is_async": false
}
```

记下返回的 `model_id`，因为您需要它来部署模型。

## 步骤 3：部署模型

部署操作从模型索引读取模型的块，然后创建模型实例以加载到内存中。模型越大，模型被分成的块越多，模型加载到内存的时间就越长。

要部署已注册的模型，请在以下请求中提供步骤 3 中的模型 ID：

```bash
POST /_plugins/_ml/models/cleMb4kBJ1eYAeTMFFg4/_deploy
```
{% include copy-curl.html %}

响应包含您可以用来检查部署操作状态的任务 ID：

```json
{
  "task_id": "vVePb4kBJ1eYAeTM7ljG",
  "status": "CREATED"
}
```

与上一步一样，通过调用任务 API 检查操作的状态：

```bash
GET /_plugins/_ml/tasks/vVePb4kBJ1eYAeTM7ljG
```
{% include copy-curl.html %}

当操作完成时，状态变为 `COMPLETED`：

```json
{
  "model_id": "cleMb4kBJ1eYAeTMFFg4",
  "task_type": "DEPLOY_MODEL",
  "function_name": "REMOTE",
  "state": "COMPLETED",
  "worker_node": [
    "n-72khvBTBi3bnIIR8FTTw"
  ],
  "create_time": 1689793851077,
  "last_update_time": 1689793851101,
  "is_async": true
}
```

如果集群或节点重新启动，则需要重新部署模型。要了解如何设置自动重新部署，请参阅[启用自动重新部署]({{site.url}}{{site.baseurl}}/ml-commons-plugin/cluster-settings/#enable-auto-redeploy)。
{: .tip} 

## 步骤 4（可选）：测试模型

使用[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 测试模型。

对于文本嵌入模型，发送以下请求：

```json
POST /_plugins/_ml/_predict/text_embedding/cleMb4kBJ1eYAeTMFFg4
{
  "text_docs":[ "today is sunny"],
  "return_number": true,
  "target_response": ["sentence_embedding"]
}
```
{% include copy-curl.html %}

响应包含提供的句子的文本嵌入：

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

对于稀疏编码模型，发送以下请求：

```json
POST /_plugins/_ml/_predict/sparse_encoding/cleMb4kBJ1eYAeTMFFg4
{
  "text_docs":[ "today is sunny"]
}
```
{% include copy-curl.html %}

响应包含标记和权重：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "output",
          "dataAsMap": {
            "response": [
              {
                "saturday": 0.48336542,
                "week": 0.1034762,
                "mood": 0.09698499,
                "sunshine": 0.5738209,
                "bright": 0.1756877,
                ...
              }
          }
        }
    }
}
```

## 步骤 5：使用模型进行搜索

要了解如何使用模型进行向量搜索，请参阅[使用 ML 模型进行神经搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-search/#using-an-ml-model-for-neural-search)。
