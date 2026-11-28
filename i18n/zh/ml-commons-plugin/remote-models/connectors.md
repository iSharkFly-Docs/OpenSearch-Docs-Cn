---
layout: default
title: 连接器
has_children: false
has_toc: false
nav_order: 61
parent: 连接外部托管模型 
grand_parent: 集成机器学习模型
redirect_from: 
  - /ml-commons-plugin/extensibility/connectors/
---

# 为第三方 ML 平台创建连接器
**2.9 版本引入**
{: .label .label-purple }

连接器用于访问第三方机器学习（ML）平台上托管的模型。

OpenSearch 为多个平台提供连接器，例如：

- [Amazon SageMaker](https://aws.amazon.com/sagemaker/) 允许您托管和管理文本嵌入模型的生命周期，为 OpenSearch 中的语义搜索查询提供支持。连接后，Amazon SageMaker 托管您的模型，而 OpenSearch 用于查询推理。这对于重视其功能（如模型监控、无服务器托管以及持续训练和部署的工作流自动化）的 Amazon SageMaker 用户很有好处。
- [OpenAI ChatGPT](https://openai.com/blog/chatgpt) 使您能够从 OpenSearch 集群内部调用 OpenAI 聊天模型。
- [Cohere](https://cohere.com/) 允许您使用 OpenSearch 中的数据为 Cohere 大型语言模型提供支持。
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) 支持 [Bedrock Titan Embeddings](https://aws.amazon.com/bedrock/titan/) 等模型，这些模型可以在 OpenSearch 中驱动语义搜索和检索增强生成。

## 连接器蓝图

_连接器蓝图_定义了在发送 API 请求以创建特定连接器时需要提供的参数集（请求体）。连接器蓝图可能因您访问的平台和模型而异。

OpenSearch 为多个 ML 平台和模型提供连接器蓝图。有关 OpenSearch 提供的连接器蓝图的完整列表，请参阅[支持的连接器](#支持的连接器)。

作为 ML 开发人员，您还可以为其他平台和模型创建连接器蓝图。然后，数据科学家和管理员可以使用蓝图创建连接器。他们只需要输入连接服务的 `credential` 设置，如 `openAI_key`。有关创建连接器蓝图的信息，包括所有参数的描述，请参阅[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。

## 支持的连接器

下表列出了 OpenSearch 提供的所有连接器蓝图。请按照每个连接器蓝图的链接获取可用于创建连接器的示例请求（包括所有参数）以及示例预测 API 请求。

平台 | 模型 | 连接器蓝图
:--- | :--- | :---
[Amazon Bedrock](https://aws.amazon.com/bedrock/) | [AI21 Labs Jurassic-2 Mid](https://aws.amazon.com/bedrock/jurassic/) | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/bedrock_connector_ai21labs_jurassic_blueprint.md)
[Amazon Bedrock](https://aws.amazon.com/bedrock/) | [Anthropic Claude v2](https://aws.amazon.com/bedrock/claude/) | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/bedrock_connector_anthropic_claude_blueprint.md)
[Amazon Bedrock](https://aws.amazon.com/bedrock/) | [Titan Text Embeddings](https://aws.amazon.com/bedrock/titan/) | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/bedrock_connector_titan_embedding_blueprint.md)
[Amazon SageMaker](https://aws.amazon.com/sagemaker/) | 文本嵌入模型 | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/sagemaker_connector_blueprint.md)
[Cohere](https://cohere.com/) | [文本嵌入模型](https://docs.cohere.com/reference/embed) | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/cohere_connector_embedding_blueprint.md)
[Cohere](https://cohere.com/) | [聊天模型](https://docs.cohere.com/reference/chat) | [蓝图](https://github.com/opensearch-project/ml-commons/blob/main/docs/remote_inference_blueprints/cohere_connector_chat_blueprint.md)
[OpenAI](https://openai.com/) | 聊天模型（例如 `gpt-3.5-turbo`） | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/open_ai_connector_chat_blueprint.md)
[OpenAI](https://openai.com/) | 补全模型（例如 `text-davinci-003`） | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/open_ai_connector_completion_blueprint.md)
[OpenAI](https://openai.com/) | 文本嵌入模型（例如 `text-embedding-ada-002`） | [蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/openai_connector_embedding_blueprint.md)

## 创建连接器

您可以通过两种方式配置连接器：

1. [创建独立连接器](#创建独立连接器)：独立连接器可以被多个模型重用和共享，但需要同时访问 OpenSearch 中的模型和连接器，以及连接器正在访问的第三方平台（如 OpenAI 或 Amazon SageMaker）。独立连接器保存在连接器索引中。

2. [为特定外部托管模型创建连接器](#为特定模型创建连接器)：或者，您可以创建一个只能与其创建时关联的模型一起使用的连接器。要访问此类连接器，您只需要访问模型本身，因为连接是在模型内部建立的。这些连接器保存在模型索引中。

## 创建独立连接器

独立连接器可以被多个模型使用。要创建独立连接器，请向 `connectors/_create` 端点发送请求，并提供[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)中描述的所有参数：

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

## 为特定模型创建连接器

要为特定模型创建连接器，请在向 `models/_register` 端点发送的请求的 `connector` 对象中提供[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)中描述的所有参数：

```json
POST /_plugins/_ml/models/_register
{
    "name": "openAI-GPT-3.5 model with a connector",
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

## 连接器示例

以下部分包含流行 ML 平台的连接器示例。有关支持的连接器的完整列表，请参阅[支持的连接器](#支持的连接器)。

### OpenAI 聊天连接器

您可以使用以下示例请求创建独立的 OpenAI 聊天连接器：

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

### Amazon SageMaker 连接器

您可以使用以下示例请求创建独立的 Amazon SageMaker 连接器：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "sagemaker: embedding",
    "description": "Test connector for Sagemaker embedding model",
    "version": 1,
    "protocol": "aws_sigv4",
    "credential": {
        "access_key": "...",
        "secret_key": "...",
        "session_token": "..."
    },
    "parameters": {
        "region": "us-west-2",
        "service_name": "sagemaker"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "headers": {
                "content-type": "application/json"
            },
            "url": "https://runtime.sagemaker.${parameters.region}.amazonaws.com/endpoints/lmi-model-2023-06-24-01-35-32-275/invocations",
            "request_body": "[\"${parameters.inputs}\"]"
        }
    ]
}
```
{% include copy-curl.html %}

`credential` 参数包含以下为 `aws_sigv4` 认证保留的选项：

- `access_key`：必需。提供 AWS 实例的访问密钥。
- `secret_key`：必需。提供 AWS 实例的密钥。
- `session_token`：可选。为 AWS 实例提供临时凭证集。

使用 `aws_sigv4` 认证时，`parameters` 部分需要以下选项：

- `region`：AWS 实例所在的 AWS 区域。
- `service_name`：连接器的 AWS 服务名称。

### Cohere 连接器

您可以使用以下示例请求使用 Embed V3 模型创建独立的 Cohere 连接器。有关更多信息，请参阅 [Cohere 连接器蓝图](https://github.com/opensearch-project/ml-commons/blob/2.x/docs/remote_inference_blueprints/cohere_connector_embedding_blueprint.md)。

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Cohere Embed Model",
  "description": "The connector to Cohere's public embed API",
  "version": "1",
  "protocol": "http",
  "credential": {
    "cohere_key": "<ENTER_COHERE_API_KEY_HERE>"
  },
  "parameters": {
    "model": "embed-english-v3.0",
    "input_type":"search_document",
    "truncate": "END"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://api.cohere.ai/v1/embed",
      "headers": {
        "Authorization": "Bearer ${credential.cohere_key}",
        "Request-Source": "unspecified:opensearch"
      },
      "request_body": "{ \"texts\": ${parameters.texts}, \"truncate\": \"${parameters.truncate}\", \"model\": \"${parameters.model}\", \"input_type\": \"${parameters.input_type}\" }",
      "pre_process_function": "connector.pre_process.cohere.embedding",
      "post_process_function": "connector.post_process.cohere.embedding"
    }
  ]
}
```
{% include copy-curl.html %}

### Amazon Bedrock 连接器

您可以使用以下示例请求创建独立的 Amazon Bedrock 连接器：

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

## 更新连接器凭证

在某些情况下，您可能需要更新用于连接外部托管模型的凭证，如 `access_key`。您可以在不取消部署模型的情况下更新凭证，方法是在以下请求中提供新凭证：

```json
PUT /_plugins/_ml/models/<model_id>
{
  "connector": {
    "credential": {
      "openAI_key": "YOUR NEW OPENAI KEY"
    }
  }
}
```

## 后续步骤

- 要了解更多关于连接外部模型的信息，请参阅[连接外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
- 要了解更多关于模型访问控制和模型组的信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。
