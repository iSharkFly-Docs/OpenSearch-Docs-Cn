---
layout: default
title: 批处理预测
parent: 模型 API
grand_parent: ML API
nav_order: 70
---

# 批处理预测 API

在离线和异步模式下使用部署在外部模型服务器上的模型对大型数据集运行推理。要使用批处理预测 API，请提供外部托管模型的 `model_id`。Amazon SageMaker、Cohere 和 OpenAI 是唯一经过验证支持此 API 的外部服务器。

有关此 API 的用户访问权限的信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

有关外部托管模型的信息，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。

有关如何设置批处理推理和连接器蓝图的说明，请参阅以下内容：

- [Amazon SageMaker 批处理预测连接器蓝图](https://github.com/opensearch-project/ml-commons/blob/main/docs/remote_inference_blueprints/batch_inference_sagemaker_connector_blueprint.md)

- [OpenAI 批处理预测连接器蓝图](https://github.com/opensearch-project/ml-commons/blob/main/docs/remote_inference_blueprints/batch_inference_openAI_connector_blueprint.md)

## 端点

```json
POST /_plugins/_ml/models/{model_id}/_batch_predict
```

## 前提条件

在使用批处理预测 API 之前，您需要创建到外部托管模型的连接器。对于每个操作，指定描述该操作的 `action_type` 参数：

- `batch_predict`：运行批处理预测操作。
- `batch_predict_status`：检查批处理预测操作状态。
- `cancel_batch_predict`：取消批处理预测操作。

例如，要创建到 OpenAI `text-embedding-ada-002` 模型的连接器，请发送以下请求。`cancel_batch_predict` 操作是可选的，支持取消在 OpenAI 上运行的批处理作业：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "OpenAI Embedding model",
  "description": "OpenAI embedding model for testing offline batch",
  "version": "1",
  "protocol": "http",
  "parameters": {
    "model": "text-embedding-ada-002",
    "input_file_id": "<your input file id in OpenAI>",
    "endpoint": "/v1/embeddings"
  },
  "credential": {
    "openAI_key": "<your openAI key>"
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
    },
    {
      "action_type": "batch_predict",
      "method": "POST",
      "url": "https://api.openai.com/v1/batches",
      "headers": {
        "Authorization": "Bearer ${credential.openAI_key}"
      },
      "request_body": "{ \"input_file_id\": \"${parameters.input_file_id}\", \"endpoint\": \"${parameters.endpoint}\", \"completion_window\": \"24h\" }"
    },
    {
      "action_type": "batch_predict_status",
      "method": "GET",
      "url": "https://api.openai.com/v1/batches/${parameters.id}",
      "headers": {
        "Authorization": "Bearer ${credential.openAI_key}"
      }
    },
    {
      "action_type": "cancel_batch_predict",
      "method": "POST",
      "url": "https://api.openai.com/v1/batches/${parameters.id}/cancel",
      "headers": {
        "Authorization": "Bearer ${credential.openAI_key}"
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应包含您将在下一步中使用的连接器 ID：

```json
{
  "connector_id": "XU5UiokBpXT9icfOM0vt"
}
```

接下来，注册外部托管模型并提供创建的连接器的连接器 ID：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
    "name": "OpenAI model for realtime embedding and offline batch inference",
    "function_name": "remote",
    "description": "OpenAI text embedding model",
    "connector_id": "XU5UiokBpXT9icfOM0vt"
}
```
{% include copy-curl.html %}

响应包含注册操作的任务 ID：

```json
{
  "task_id": "rMormY8B8aiZvtEZIO_j",
  "status": "CREATED",
  "model_id": "lyjxwZABNrAVdFa9zrcZ"
}
```

要检查操作的状态，请向[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 提供任务 ID。注册完成后，任务 `state` 将更改为 `COMPLETED`。

## 示例请求

完成前提条件步骤后，您可以调用批处理预测 API。批处理预测请求中的参数将覆盖连接器中定义的参数：

```json
POST /_plugins/_ml/models/lyjxwZABNrAVdFa9zrcZ/_batch_predict
{
  "parameters": {
    "model": "text-embedding-3-large"
  }
}
```
{% include copy-curl.html %}

## 示例响应

响应包含批处理预测操作的任务 ID：

```json
{
  "task_id": "KYZSv5EBqL2d0mFvs80C",
  "status": "CREATED"
}
```

要检查批处理预测作业的状态，请向[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 提供任务 ID。您可以在任务的 `remote_job` 字段中找到作业详细信息。预测完成后，任务 `state` 将更改为 `COMPLETED`。

## 示例请求

```json
GET /_plugins/_ml/tasks/KYZSv5EBqL2d0mFvs80C
```
{% include copy-curl.html %}

## 示例响应

响应在 `remote_job` 字段中包含批处理预测操作详细信息：

```json
{
  "model_id": "JYZRv5EBqL2d0mFvKs1E",
  "task_type": "BATCH_PREDICTION",
  "function_name": "REMOTE",
  "state": "RUNNING",
  "input_type": "REMOTE",
  "worker_node": [
    "Ee5OCIq0RAy05hqQsNI1rg"
  ],
  "create_time": 1725491751455,
  "last_update_time": 1725491751455,
  "is_async": false,
  "remote_job": {
    "cancelled_at": null,
    "metadata": null,
    "request_counts": {
      "total": 3,
      "completed": 3,
      "failed": 0
    },
    "input_file_id": "file-XXXXXXXXXXXX",
    "output_file_id": "file-XXXXXXXXXXXXX",
    "error_file_id": null,
    "created_at": 1725491753,
    "in_progress_at": 1725491753,
    "expired_at": null,
    "finalizing_at": 1725491757,
    "completed_at": null,
    "endpoint": "/v1/embeddings",
    "expires_at": 1725578153,
    "cancelling_at": null,
    "completion_window": "24h",
    "id": "batch_XXXXXXXXXXXXXXX",
    "failed_at": null,
    "errors": null,
    "object": "batch",
    "status": "in_progress"
  }
}
```

有关结果中每个字段的定义，请参阅 [OpenAI 批处理 API](https://platform.openai.com/docs/guides/batch)。批处理推理完成后，您可以通过调用 [OpenAI 文件 API](https://platform.openai.com/docs/api-reference/files) 并提供响应的 `id` 字段中指定的文件名来下载输出。

### 取消批处理预测作业

您还可以使用批处理预测请求返回的任务 ID 取消在远程平台上运行的批处理预测操作。要添加此功能，请在创建连接器时在连接器配置中将 `action_type` 设置为 `cancel_batch_predict`。

## 示例请求

```json
POST /_plugins/_ml/tasks/KYZSv5EBqL2d0mFvs80C/_cancel
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "status": "OK"
}
```
