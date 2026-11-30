---
layout: default
title: 流式预测
parent: 模型 API
grand_parent: ML API
nav_order: 65
---

# 流式预测 API
**3.3 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能的进展更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

流式预测 API 提供与[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 相同的功能，但以流式格式返回响应，在数据可用时以块的形式传递数据。这种流式方法对于具有冗长响应的大型语言模型交互特别有益，允许您立即查看部分结果，而不是等待完整响应。

或者，您可以通过 gRPC 进行流式预测。有关更多信息，请参阅 [gRPC 预测模型流 API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/predict-model-stream/)。
{: .note}

此 API 支持以下远程模型类型：
- [OpenAI 聊天完成](https://platform.openai.com/docs/api-reference/completions)
- [Amazon Bedrock Converse Stream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)

## 端点

```json
POST /_plugins/_ml/models/{model_id}/_predict/stream
```

## 前提条件

在使用此 API 之前，请确保您已满足以下前提条件。

### 设置您的集群

按照以下步骤设置您的集群。

#### 步骤 1：安装所需的插件

流式预测 API 依赖于以下插件，这些插件包含在 OpenSearch 发行版中，但必须按如下方式显式安装：

```bash
bin/opensearch-plugin install transport-reactor-netty4
bin/opensearch-plugin install arrow-base
bin/opensearch-plugin install arrow-flight-rpc
```

有关更多信息，请参阅[管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。

#### 步骤 2：配置 OpenSearch 设置

将这些设置添加到您的 `opensearch.yml` 文件或 Docker Compose 配置中：

```yaml
opensearch.experimental.feature.transport.stream.enabled: true

# 根据您的安全设置选择一个
http.type: reactor-netty4        # 禁用安全性
http.type: reactor-netty4-secure # 启用安全性

# 多节点集群设置（如果适用）
# 对于 opensearch.yml 使用 network.host IP，对于 Docker 使用节点名称
arrow.flight.publish_host: <ip>
arrow.flight.bind_host: <ip>

# 启用安全性的集群设置（如果适用）
transport.stream.type.default: FLIGHT-SECURE
flight.ssl.enable: true
transport.ssl.enforce_hostname_verification: false
```
{% include copy.html %}

如果您使用安全演示证书，请在 `opensearch.yml` 文件中将 `plugins.security.ssl.transport.enforce_hostname_verification: false` 更改为 `transport.ssl.enforce_hostname_verification: false`。
{: .note}

有关启用实验性功能的更多信息，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。

#### 步骤 3：配置 JVM 选项

将这些设置添加到您的 `jvm.options` 文件中：

```yaml
-Dio.netty.allocator.numDirectArenas=1
-Dio.netty.noUnsafe=false
-Dio.netty.tryUnsafe=true
-Dio.netty.tryReflectionSetAccessible=true
--add-opens=java.base/java.nio=org.apache.arrow.memory.core,ALL-UNNAMED
```
{% include copy.html %}

### 配置必要的 API

使用以下步骤配置 API。

#### 步骤 1：启用流式功能标志

要启用流式功能标志，请按如下方式更新集群设置：

```json
PUT _cluster/settings
{
  "persistent" : {
    "plugins.ml_commons.stream_enabled": true
  }
}
```
{% include copy-curl.html %}

#### 步骤 2：注册兼容的外部托管模型

要注册 OpenAI 聊天完成模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "OpenAI gpt-4o-mini",
    "function_name": "remote",
    "description": "OpenAI model",
    "connector": {
        "name": "OpenAI Chat Connector",
        "description": "The connector to OpenAI model service for gpt-4o-mini",
        "version": 1,
        "protocol": "http",
        "parameters": {
            "endpoint": "api.openai.com",
            "model": "gpt-4o-mini"
        },
        "credential": {
            "openAI_key": "<your_api_key>"
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "url": "https://${parameters.endpoint}/v1/chat/completions",
                "headers": {
                    "Authorization": "Bearer ${credential.openAI_key}"
                },
                "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": ${parameters.messages} }",
                "response_filter": "$.choices[0].delta.content"
            }
        ]
    }
}
```
{% include copy-curl.html %}

要注册 Amazon Bedrock Converse Stream 模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "Amazon Bedrock Converse Stream model",
    "function_name": "remote",
    "description": "Amazon Bedrock Claude model",
    "connector": {
        "name": "Amazon Bedrock Converse",
        "description": "The connector to Amazon Bedrock Converse",
        "version": 1,
        "protocol": "aws_sigv4",
        "credential": {
            "access_key": "<your_aws_access_key>",
            "secret_key": "<your_aws_secret_key>",
            "session_token": "<your_aws_session_token>"
        },
        "parameters": {
            "region": "<your_aws_region>",
            "service_name": "bedrock",
            "response_filter": "$.output.message.content[0].text",
            "model": "us.anthropic.claude-sonnet-4-6"
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "headers": {
                    "content-type": "application/json"
                },
                "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
                "request_body": "{\"messages\":[{\"role\":\"user\",\"content\":[{\"type\":\"text\",\"text\":\"${parameters.inputs}\"}]}]}"
            }
        ]
    }
}
```
{% include copy-curl.html %}

## 示例请求

要使用流式预测 API，您必须包含与您的模型类型对应的 `_llm_interface` 参数：
- OpenAI 聊天完成：`openai/v1/chat/completions`
- Amazon Bedrock Converse Stream：`bedrock/converse/claude`

对于 OpenAI 聊天完成，请发送以下请求：

```json
POST /_plugins/_ml/models/{model_id}/_predict/stream
{
  "parameters": {
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "Can you summarize Prince Hamlet of William Shakespeare in around 1000 words?"
      }
    ],
    "_llm_interface": "openai/v1/chat/completions"
  }
}
```
{% include copy-curl.html %}

对于 Amazon Bedrock Converse Stream，请发送以下请求：

```json
POST /_plugins/_ml/models/{model_id}/_predict/stream
{
  "parameters": {
    "inputs": "Can you summarize Prince Hamlet of William Shakespeare in around 1000 words?",
    "_llm_interface": "bedrock/converse/claude"
  }
}
```
{% include copy-curl.html %}

## 示例响应

流式格式使用服务器发送事件 (SSE)，每个块包含模型响应的一部分，以及一个 `is_last` 标志来指示完成。

```json
data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":"Sure","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":"!","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":"Ham","is_last":false}}]}]}

...

data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":" psyche","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":".","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"response","dataAsMap":{"content":"","is_last":true}}]}]}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述                                                                                                 |
| :--- | :--- |:------------------------------------------------------------------------------------------------------------|
| `inference_results` | 数组 | 包含模型返回的流式响应数据。                                                        |
| `inference_results.output` | 数组 | 包含每个推理结果的输出对象。                                                      |
| `inference_results.output.name` | 字符串 | 输出字段的名称（通常为 `response`）。                                                         |
| `inference_results.output.dataAsMap` | 对象 | 包含响应内容和元数据。                                                             |
| `inference_results.output.dataAsMap.content` | 字符串 | 来自模型响应的文本内容块。                                                           |
| `inference_results.output.dataAsMap.is_last` | 布尔值 | 指示这是否是流中的最后一个块：最后一个块为 `true`，如果还有更多块则为 `false`。 |
