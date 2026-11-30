---
layout: default
title: 批处理摄取
has_children: false
has_toc: false
nav_order: 80
parent: 连接到外部托管的模型
grand_parent: 集成 ML 模型
redirect_from:
  - /ml-commons-plugin/remote-models/async-batch-ingestion/
  - /ml-commons-plugin/api/async-batch-ingest/
---

# 使用外部托管的 ML 模型进行批处理摄取

**2.15 版本引入**
{: .label .label-purple }

如果您正在摄取多个文档并通过调用外部托管的模型来生成嵌入，则可以使用批处理摄取来提高性能。

使用 [Bulk API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 摄取文档时，支持批处理摄取的处理器会将文档分成批次，并在单个请求中将每批文档发送到外部托管的模型。

[`text_embedding`]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/text-embedding/) 和 [`sparse_encoding`]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/sparse-encoding/) 处理器支持批处理摄取。


## 步骤 1：注册模型组

您可以通过两种方式注册模型：

* 您可以使用 `model_group_id` 将模型版本注册到现有模型组。
* 如果不使用 `model_group_id`，则 OpenSearch 会创建一个带有新模型组的模型。

要注册模型组，请发送以下请求：

```json
POST /_plugins/_ml/model_groups/_register
{
  "name": "remote_model_group",
  "description": "A model group for external models"
}
```
{% include copy-curl.html %}

响应包含模型组 ID，您将使用它将模型注册到此模型组：

```json
{
 "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
 "status": "CREATED"
}
```

要了解有关模型组的更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 步骤 2：创建连接器

您可以创建一个独立的连接器，该连接器可以被 OpenSearch 中共享相同外部端点和配置的多个模型注册重复使用。或者，您可以在创建模型时指定连接器，以便它只能用于该模型。有关更多信息和示例连接器，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。

连接器创建 API `/_plugins/_ml/connectors/_create` 创建连接器，以便在 OpenSearch 中注册和部署外部模型。使用 `endpoint` 参数，您可以通过使用其特定的 API 端点将 OpenSearch 连接到任何支持的 ML 工具。例如，您可以使用 `api.openai.com` 端点连接到 OpenAI 文本嵌入模型：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "OpenAI embedding connector",
    "description": "The connector to the public OpenAI model service for text-embedding-ada-002",
    "version": 1,
    "protocol": "http",
    "parameters": {
        "endpoint": "api.openai.com",
        "model": "text-embedding-ada-002",
        "input_docs_processed_step_size": 100
    },
    "credential": {
        "openAI_key": "<openai_api_key>"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.endpoint}/v1/embeddings",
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

`parameters.input_docs_processed_step_size` 参数用于设置发送到远程服务器的文档的最大批处理大小。您可以将此参数设置为远程服务器支持的最大批处理大小或更小的数字以获得最佳性能。

响应包含新创建的连接器的连接器 ID：

```json
{
  "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```

## 步骤 3：注册外部托管的模型

要将外部托管的模型注册到步骤 1 中创建的模型组，请在以下请求中提供步骤 1 中的模型组 ID 和步骤 2 中的连接器 ID。您必须将 `function_name` 指定为 `remote`：

```json
POST /_plugins/_ml/models/_register
{
    "name": "openAI-text-embedding-ada-002",
    "function_name": "remote",
    "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
    "description": "test model",
    "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```
{% include copy-curl.html %}

OpenSearch 返回注册操作的任务 ID：

```json
{
  "task_id": "cVeMb4kBJ1eYAeTMFFgj",
  "status": "CREATED",
  "model_id": "cleMb4kBJ1eYAeTMFFg4"
}
```

要检查操作的状态，请向 [获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 提供任务 ID：

```json
GET /_plugins/_ml/tasks/cVeMb4kBJ1eYAeTMFFgj
```
{% include copy-curl.html %}

当操作完成时，状态更改为 `COMPLETED`：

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

## 步骤 4：部署模型

当您首次发送预测 API 请求时，外部托管的模型会自动部署。要禁用外部托管模型的自动部署，请将 `plugins.ml_commons.model_auto_deploy.enable` 设置为 `false`：

```json
PUT _cluster/settings
{
  "persistent": {
    "plugins.ml_commons.model_auto_deploy.enable" : "false"
  }
}
```
{% include copy-curl.html %}

要手动部署模型，请使用[部署 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/deploy-model/)：

```json
POST /_plugins/_ml/models/cleMb4kBJ1eYAeTMFFg4/_deploy
```
{% include copy-curl.html %}

响应包含任务 ID，您可以使用它来检查部署操作的状态：

```json
{
  "task_id": "vVePb4kBJ1eYAeTM7ljG",
  "task_type": "DEPLOY_MODEL",
  "status": "COMPLETED"
}
```

与上一步一样，通过调用[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 检查操作的状态：

```json
GET /_plugins/_ml/tasks/vVePb4kBJ1eYAeTM7ljG
```
{% include copy-curl.html %}

当操作完成时，状态更改为 `COMPLETED`：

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

## 步骤 5：创建摄取管道

以下示例请求创建一个带有 `text_embedding` 处理器的摄取管道。该处理器将 `passage_text` 字段中的文本转换为文本嵌入，并将嵌入存储在 `passage_embedding` 中：

```json
PUT /_ingest/pipeline/nlp-ingest-pipeline
{
  "description": "A text embedding pipeline",
  "processors": [
    {
      "text_embedding": {
        "model_id": "cleMb4kBJ1eYAeTMFFg4",
        "field_map": {
          "passage_text": "passage_embedding"
        },
        "batch_size": 5
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 步骤 6：执行批量索引

要批量摄取文档，请调用 Bulk API 并提供 `pipeline` 参数。如果不提供 `pipeline` 参数，则将使用索引的默认摄取管道进行摄取。以下请求使用在上一步中创建的管道，其 `text_embedding` 处理器的 `batch_size` 为 `5`，因此文档以 5 个一批发送到模型：

```json
POST _bulk?pipeline=nlp-ingest-pipeline
{ "create": { "_index": "testindex1", "_id": "2" } }
{ "passage_text": "hello world" }
{ "create": { "_index": "testindex1", "_id": "3" } }
{ "passage_text": "big apple" }
{ "create": { "_index": "testindex1", "_id": "4" } }
{ "passage_text": "golden gate bridge" }
{ "create": { "_index": "testindex1", "_id": "5" } }
{ "passage_text": "fine tune" }
{ "create": { "_index": "testindex1", "_id": "6" } }
{ "passage_text": "random test" }
{ "create": { "_index": "testindex1", "_id": "7" } }
{ "passage_text": "sun and moon" }
{ "create": { "_index": "testindex1", "_id": "8" } }
{ "passage_text": "windy" }
{ "create": { "_index": "testindex1", "_id": "9" } }
{ "passage_text": "new york" }
{ "create": { "_index": "testindex1", "_id": "10" } }
{ "passage_text": "fantastic" }

```
{% include copy-curl.html %}
