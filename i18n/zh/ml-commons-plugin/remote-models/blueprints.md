---
layout: default
title: 连接器蓝图
has_children: false
nav_order: 65
parent: 连接外部托管模型 
grand_parent: 集成机器学习模型
redirect_from: 
  - /ml-commons-plugin/extensibility/blueprints/
---

# 连接器蓝图
**2.9 版本引入**
{: .label .label-purple }

每个[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)都由_连接器蓝图_指定。蓝图定义了创建连接器时需要提供的所有参数。

例如，以下蓝图是 Amazon SageMaker 连接器的规范：

```json
{
  "name": "<YOUR CONNECTOR NAME>",
  "description": "<YOUR CONNECTOR DESCRIPTION>",
  "version": "<YOUR CONNECTOR VERSION>",
  "protocol": "aws_sigv4",
  "credential": {
    "access_key": "<YOUR AWS ACCESS KEY>",
    "secret_key": "<YOUR AWS SECRET KEY>",
    "session_token": "<YOUR AWS SECURITY TOKEN>"
  },
  "parameters": {
    "region": "<YOUR AWS REGION>",
    "service_name": "sagemaker"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "headers": {
        "content-type": "application/json"
      },
      "url": "<YOUR SAGEMAKER MODEL ENDPOINT URL>",
      "request_body": "<YOUR REQUEST BODY. Example: ${parameters.inputs}>"
    }
  ]
}
```
{% include copy-curl.html %} 

## OpenSearch 提供的连接器蓝图

OpenSearch 为多个机器学习（ML）平台和模型提供连接器蓝图。有关 OpenSearch 提供的所有连接器蓝图的列表，请参阅[支持的连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#supported-connectors)。

作为 ML 开发人员，您可以为其他平台构建连接器蓝图。使用这些蓝图，管理员和数据科学家可以为在这些平台上托管的模型创建连接器。

## 配置参数

以下配置参数是构建连接器蓝图**必需**的。

| 字段 | 数据类型 | 描述 |
| :---  | :--- | :--- |
| `name` | 字符串 | 连接器的名称。 |
| `description` | 字符串 | 连接器的描述。 |
| `version` | 整数 | 连接器的版本。 |
| `protocol` | 字符串 | 连接协议。对于 Amazon SageMaker 和 Amazon Bedrock 等 AWS 服务，使用 `aws_sigv4`。对于所有其他服务，使用 `http`。 |
| `parameters` | JSON 对象 | 默认连接器参数，包括 `endpoint` 和 `model`。此字段中指示的任何参数都可以被预测请求中指定的参数覆盖。 |
| `credential` | JSON 对象 | 定义连接到所选端点所需的任何凭证变量。ML Commons 使用 **AES/GCM/NoPadding** 对称加密来加密您的凭证。当与集群的连接首次启动时，OpenSearch 会创建一个随机的 32 字节加密密钥，该密钥持久保存在 OpenSearch 的系统索引中。因此，您不需要手动设置加密密钥。 |
| `actions` | JSON 数组 | 定义可以在连接器内运行的操作。如果您是创建连接的管理员，请添加所需连接的[蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。 |
| `backend_roles` | JSON 数组 | OpenSearch 后端角色列表。有关设置后端角色的更多信息，请参阅[为用户分配后端角色]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control#assigning-backend-roles-to-users)。 |
| `access_mode` | 字符串 | 设置模型的访问模式，可以是 `public`、`restricted` 或 `private`。默认为 `private`。有关 `access_mode` 的更多信息，请参阅[模型组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control#model-groups)。 |
| `add_all_backend_roles` | 布尔值 | 当设置为 `true` 时，将所有 `backend_roles` 添加到访问列表中，只有具有管理员权限的用户才能调整。当设置为 `false` 时，非管理员可以添加 `backend_roles`。 |

`action` 参数支持以下选项。

| 字段 | 数据类型 | 描述 |
| :---  | :--- | :--- |
| `action_type` | 字符串 | 必需。设置连接时要使用的 ML Commons API 操作。截至 OpenSearch 2.9，仅支持 `predict`。 |
| `method` | 字符串 | 必需。定义 API 调用的 HTTP 方法。支持 `POST` 和 `GET`。 |
| `url` | 字符串 | 必需。设置执行操作的连接端点。这必须与[添加可信端点]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index#adding-trusted-endpoints)时使用的连接的正则表达式匹配。 |
| `headers` | JSON 对象 | 设置请求或响应体内使用的标头。默认为 `ContentType: application/json`。如果您的第三方 ML 工具需要访问控制，请在 `headers` 参数中定义所需的 `credential` 参数。 |
| `request_body` | 字符串 | 必需。设置操作请求体中包含的参数。参数必须包含 `\"inputText\`，它指定连接器用户应如何为 `action_type` 构造请求负载。 |
| `pre_process_function` | 字符串 | 可选。用于预处理输入数据的内置或自定义 Painless 脚本。OpenSearch 提供以下内置预处理函数，您可以直接调用：<br> - `connector.pre_process.cohere.embedding` 用于 [Cohere](https://cohere.com/) 嵌入模型<br> - `connector.pre_process.openai.embedding` 用于 [OpenAI](https://openai.com/) 嵌入模型 <br> - `connector.pre_process.default.embedding`，您可以使用它预处理神经搜索请求中的文档，使其符合 ML Commons 可以使用默认预处理器处理的格式（OpenSearch 2.11 或更高版本）。有关更多信息，请参阅[内置函数](#内置预处理和后处理函数)。  |
| `post_process_function` | 字符串 | 可选。用于后处理模型输出数据的内置或自定义 Painless 脚本。OpenSearch 提供以下内置后处理函数，您可以直接调用：<br> - `connector.pre_process.cohere.embedding` 用于 [Cohere 文本嵌入模型](https://docs.cohere.com/reference/embed)<br> - `connector.pre_process.openai.embedding` 用于 [OpenAI 文本嵌入模型](https://platform.openai.com/docs/api-reference/embeddings) <br> - `connector.post_process.default.embedding`，您可以使用它后处理模型响应中的文档，使其符合神经搜索期望的格式（OpenSearch 2.11 或更高版本）。有关更多信息，请参阅[内置函数](#内置预处理和后处理函数)。  |

## 内置预处理和后处理函数

在连接到以下文本嵌入模型或您自己部署在远程服务器（例如 Amazon SageMaker）上的文本嵌入模型时，调用内置预处理和后处理函数，而不是编写自定义 Painless 脚本：

- [OpenAI 模型](https://platform.openai.com/docs/api-reference/embeddings)
- [Cohere 模型](https://docs.cohere.com/reference/embed)

OpenSearch 提供以下预处理和后处理函数：

- OpenAI：`connector.pre_process.openai.embedding` 和 `connector.post_process.openai.embedding`
- Cohere：`connector.pre_process.cohere.embedding` 和 `connector.post_process.cohere.embedding`
- [Amazon SageMaker 神经搜索默认函数](#amazon-sagemaker-神经搜索默认预处理和后处理函数)：`connector.pre_process.default.embedding` 和 `connector.post_process.default.embedding`

### Amazon SageMaker 神经搜索默认预处理和后处理函数

当您使用[神经搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-search/)执行向量搜索时，神经搜索请求首先路由到 ML Commons，然后路由到模型。如果模型是 [OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)之一，它可以解析 ML Commons 请求并以 ML Commons 期望的格式返回响应。但是，对于托管在外部平台上的模型，期望的格式可能与 ML Commons 格式不同。默认预处理和后处理函数在模型期望的格式和神经搜索期望的格式之间进行转换。

要应用默认函数，模型输入和输出必须符合以下部分描述的格式。

#### 示例请求

以下示例请求创建一个 SageMaker 文本嵌入连接器并调用默认后处理函数：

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
      "url": "sagemaker.ap-northeast-1.amazonaws.com/endpoints/",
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

`request_body` 模板必须是 `${parameters.input}`。
{: .important}

### 预处理函数

`connector.pre_process.default.embedding` 默认预处理函数解析神经搜索请求并将其转换为模型期望的输入格式。

ML Commons [预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 以以下格式提供参数：

```json
{
  "parameters": {
    "input": ["hello", "world"]
  }
}
```

默认预处理函数将 `input` 字段内容发送到模型。因此，模型输入格式必须是字符串列表，例如：

```json
["hello", "world"]
```

### 后处理函数

`connector.post_process.default.embedding` 默认后处理函数解析模型响应并将其转换为神经搜索期望的输入格式。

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

您可以专门为您的模型格式编写自己的预处理和后处理函数。例如，以下 Amazon Bedrock 连接器定义包含 Amazon Bedrock Titan 嵌入模型的自定义预处理和后处理函数：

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

## 后续步骤

- 要了解更多关于连接外部模型的信息，请参阅[连接外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
- 有关连接器示例，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。
