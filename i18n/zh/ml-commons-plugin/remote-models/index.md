---
layout: default
title: 连接外部托管模型 
parent: 集成机器学习模型
has_children: true
has_toc: false
nav_order: 60
redirect_from: 
  - /ml-commons-plugin/extensibility/index/
---

# 连接外部托管模型
**2.9 版本引入**
{: .label .label-purple }

与第三方平台上托管的机器学习（ML）模型的集成允许系统管理员和数据科学家在 OpenSearch 集群之外运行 ML 工作负载。连接外部托管模型使 ML 开发人员能够创建与其他 ML 服务（如 Amazon SageMaker 或 OpenAI）的集成。

要集成第三方平台上托管的模型，请从以下选项中选择：

- 如果您是希望创建与特定 ML 服务集成的 ML 开发人员，请参阅[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。
- 如果您是希望创建与 ML 服务连接的系统管理员或数据科学家，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。

## 前提条件

如果您是部署 ML 连接器的管理员，请确保连接器的目标模型已在您选择的平台上部署。此外，请确保您具有向连接器的第三方 API 发送和接收数据的权限。

当您的第三方平台启用访问控制时，您可以在连接器 API 内使用 `authorization` 或 `credential` 设置输入您的安全设置。

### 添加可信端点

要在 OpenSearch 中配置连接器，请使用 `plugins.ml_commons.trusted_connector_endpoints_regex` 设置将可信端点添加到您的集群设置中，该设置支持 Java 正则表达式：

```json
PUT /_cluster/settings
{
    "persistent": {
        "plugins.ml_commons.trusted_connector_endpoints_regex": [
          "^https://runtime\\.sagemaker\\..*[a-z0-9-]\\.amazonaws\\.com/.*$",
          "^https://api\\.openai\\.com/.*$",
          "^https://api\\.cohere\\.ai/.*$",
          "^https://bedrock-runtime\\..*[a-z0-9-]\\.amazonaws\\.com/.*$"
        ]
    }
}
```
{% include copy-curl.html %}



### 设置连接器访问控制

如果您计划使用远程连接器，请确保使用启用了安全插件的 OpenSearch 集群。使用安全插件可让您访问连接器访问控制，这是使用远程连接器时所必需的。
{: .warning}

如果您需要对连接器进行细粒度访问控制，请使用以下集群设置：

```json
PUT /_cluster/settings
{
    "persistent": {
        "plugins.ml_commons.connector_access_control_enabled": true
    }
}
```
{% include copy-curl.html %}

启用访问控制后，您可以安装[安全插件]({{site.url}}{{site.baseurl}}/security/index/)。这使得 `backend_roles`、`add_all_backend_roles` 或 `access_model` 选项在使用连接器 API 时成为必需。如果成功，OpenSearch 将返回以下响应：

```json
{
  "acknowledged": true,
  "persistent": {
    "plugins": {
      "ml_commons": {
        "connector_access_control_enabled": "true"
      }
    }
  },
  "transient": {}
}
```

## 步骤 1：注册模型组

要注册模型，您有以下选项：

- 您可以使用 `model_group_id` 将模型版本注册到现有模型组。
- 如果您不使用 `model_group_id`，ML Commons 将创建一个带有新模型组的模型。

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

要了解更多关于模型组的信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 步骤 2：创建连接器

您可以创建一个可供多个模型重用的独立连接器。或者，您可以在创建模型时指定连接器，以便它只能用于该模型。有关更多信息和示例连接器，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。

连接器创建 API `/_plugins/_ml/connectors/_create` 用于创建连接器，以便在 OpenSearch 中注册和部署外部模型。使用 `endpoint` 参数，您可以通过使用特定的 API 端点将 ML Commons 连接到任何支持的 ML 工具。例如，您可以使用 `api.openai.com` 端点连接到 ChatGPT 模型：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "OpenAI Chat Connector",
    "description": "The connector to public OpenAI model service for GPT 3.5",
    "version": 1,
    "protocol": "http",
    "parameters": {
        "endpoint": "api.openai.com",
        "model": "gpt-3.5-turbo"
    },
    "credential": {
        "openAI_key": "..."
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.endpoint}/v1/chat/completions",
            "headers": {
                "Authorization": "Bearer ${credential.openAI_key}"
            },
            "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": ${parameters.messages} }"
        }
    ]
}
```
{% include copy-curl.html %}

响应包含新创建的连接器的连接器 ID：

```json
{
  "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```

## 步骤 3：注册外部托管模型

要将外部托管模型注册到步骤 1 中创建的模型组，请在以下请求中提供步骤 1 中的模型组 ID 和步骤 2 中的连接器 ID。您必须将 `function_name` 指定为 `remote`：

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

OpenSearch 返回注册操作的任务 ID：

```json
{
  "task_id": "cVeMb4kBJ1eYAeTMFFgj",
  "status": "CREATED"
}
```

要检查操作状态，请将任务 ID 提供给[任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/)：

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

请记下返回的 `model_id`，因为您需要它来部署模型。

## 步骤 4：部署模型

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

与上一步一样，通过调用任务 API 检查操作状态：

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

## 步骤 5（可选）：测试模型

使用[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 测试模型：

```json
POST /_plugins/_ml/models/cleMb4kBJ1eYAeTMFFg4/_predict
{
  "parameters": {
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "Hello!"
      }
    ]
  }
}
```
{% include copy-curl.html %}

要了解更多关于 OpenAI 中的聊天功能，请参阅 [OpenAI Chat API](https://platform.openai.com/docs/api-reference/chat)。

响应包含 OpenAI 模型提供的推理结果：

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
            "created": 1689793889,
            "model": "gpt-3.5-turbo-0613",
            "choices": [
              {
                "index": 0,
                "message": {
                  "role": "assistant",
                  "content": "Hello! How can I assist you today?"
                },
                "finish_reason": "stop"
              }
            ],
            "usage": {
              "prompt_tokens": 19,
              "completion_tokens": 9,
              "total_tokens": 28
            }
          }
        }
      ]
    }
  ]
}
```

## 步骤 6：使用模型进行搜索

要了解如何使用模型进行向量搜索，请参阅[使用 ML 模型进行神经搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-search/#using-an-ml-model-for-neural-search)。

## 后续步骤

- 有关连接器的更多信息，包括示例连接器，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。
- 有关连接器参数的更多信息，请参阅[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。
- 有关在 OpenSearch 中管理 ML 模型的更多信息，请参阅[在 OpenSearch 中使用 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-serving-framework/)。
- 有关在 OpenSearch 中与 ML 模型交互的更多信息，请参阅[在 OpenSearch Dashboards 中管理 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/ml-dashboard/)
