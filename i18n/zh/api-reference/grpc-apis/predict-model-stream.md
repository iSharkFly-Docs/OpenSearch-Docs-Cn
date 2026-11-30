---
layout: default
title: 流式预测模型（gRPC）
parent: gRPC APIs
nav_order: 40
---

# 流式预测模型 API（gRPC）
**3.8 版本引入**
{: .label .label-purple }

gRPC 流式预测模型 API 提供了一个二进制接口，用于使用 protocol buffers 通过 gRPC 从远程机器学习（ML）模型流式预测。服务器在底层模型生成响应块时将其流式传输到客户端，因此客户端可以在推理完成之前开始处理输出。对于大型语言模型（LLM）的逐令牌生成，请使用流式传输。

您可以通过 REST 或 gRPC 流式预测。两种传输方式都返回相同的增量生成模型输出，因此请选择最适合您客户端的方式：

- **REST 流式传输**使用 HTTP 上的服务器发送事件（SSE），浏览器、标准 HTTP 客户端和命令行工具（如 cURL）都直接支持。这是一个实验性功能，不建议在生产环境中使用。有关更多信息，请参阅[流式预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict-stream/)。
- **gRPC 流式传输**使用 HTTP/2 上的 protocol buffers。此传输提供更低的序列化开销和更小的有效负载、具有 HTTP/2 流量控制和连接多路复用的原生服务器流式传输语义，以及强类型 schema，您可以从中生成任何 [gRPC 支持语言](https://grpc.io/docs/languages/)的客户端。

支持以下外部托管模型的流式预测：

- [OpenAI Chat Completion](https://platform.openai.com/docs/api-reference/completions)
- [Amazon Bedrock Converse Stream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)

## 先决条件

在使用 gRPC 流式预测模型 API 之前，请确保您已满足以下先决条件：

- 在集群上启用 gRPC 传输。有关更多信息，请参阅[使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。
- 在客户端获取 ML Commons protobuf。有关获取 protobuf 的方法，请参阅[使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。
- 为支持的模型类型配置外部托管模型和流式连接器。有关模型和连接器配置，请参阅[流式预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict-stream/#step-2-register-a-compatible-externally-hosted-model)。

## gRPC 服务和方法

gRPC 流式预测模型 API 位于 [`MLService`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/services/ml_service.proto#L22) 服务中。

您可以通过在 `MLService` 中调用 [`PredictModelStream`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/services/ml_service.proto#L24) 方法来提交流式预测请求。该方法接受一个 [`MlPredictModelStreamRequest`](#mlpredictmodelstreamrequest-fields) 并返回一个 [`PredictResponse`](#response-fields) 消息流。

`PredictModelStream` 是一个服务器流式远程过程调用（RPC）：客户端发送单个请求，服务器返回一系列响应消息。最终消息将 `is_last` 设置为 `true`，然后服务器关闭流。
{: .note}

## 请求字段

gRPC 流式预测模型 API 支持以下请求字段。

### MlPredictModelStreamRequest 字段

[`MlPredictModelStreamRequest`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3406) 消息接受以下字段。

| 字段 | Protobuf 类型 | 必需 | 描述 |
| :---- | :---- | :---- | :---- |
| `model_id` | `string` | 必需 | 要运行预测的模型的 ID。该模型必须是支持的外部托管模型。 |
| `ml_predict_model_stream_request_body` | [`MLPredictModelStreamRequestBody`](#mlpredictmodelstreamrequestbody-fields) | 必需 | 包含预测参数的请求有效负载。 |

<!-- vale off -->
### MLPredictModelStreamRequestBody 字段
<!-- vale on -->

[`MLPredictModelStreamRequestBody`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3323) 消息接受以下字段。

| 字段 | Protobuf 类型 | 必需 | 描述 |
| :---- | :---- | :---- | :---- |
| `parameters` | [`Parameters`](#parameters-fields) | 必需 | 传递给远程模型的输入参数。 |

### Parameters 字段

对于流式预测，[`Parameters`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3356) 消息接受以下字段。提供与您的模型类型匹配的字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `messages` | `repeated` [`Messages`](#messages-fields) | 发送到聊天完成模型的对话消息，例如 OpenAI Chat Completion。 |
| `inputs` | `string` | 发送到模型的输入文本，例如使用 Amazon Bedrock Converse Stream 模型时。 |
| `x_llm_interface` | `string` | 与您的模型类型对应的 LLM 接口。有效值为 `openai/v1/chat/completions` 和 `bedrock/converse/claude`。 |

### Messages 字段

[`Messages`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3328) 消息接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `role` | `string` | 消息发送者的角色，例如 `system` 或 `user`。 |
| `content` | `string` | 消息内容。 |

## 响应字段

服务器流式传输一系列 [`PredictResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3367) 消息。每条消息携带一个生成输出的块，并提供以下字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `inference_results` | `repeated InferenceResults` | 该块的推理结果。 |
| `inference_results.output` | `repeated Output` | 每个推理结果的输出对象。 |
| `inference_results.output.name` | `string` | 输出字段的名称（通常是 `response`）。 |
| `inference_results.output.data_as_map` | `DataAsMap` | 该块的响应内容和元数据。 |
| `inference_results.output.data_as_map.content` | `string` | 该块的文本内容。连接各块的 `content` 值以重建完整响应。 |
| `inference_results.output.data_as_map.is_last` | `bool` | 这是否是流中的最后一个块。当为 `true` 时，不再发送更多消息。 |

## 示例请求

携带模型输入的字段和 `x_llm_interface` 值都取决于模型类型。以下示例显示了每种支持的模型类型的 gRPC 请求消息的 JSON 表示形式。在两个示例中，将 `model_id` 替换为您注册的模型的 ID。

对于 OpenAI Chat Completion 模型，在 `messages` 字段中提供对话，并将 `x_llm_interface` 设置为 `openai/v1/chat/completions`：

```json
{
  "model_id": "your_model_id",
  "ml_predict_model_stream_request_body": {
    "parameters": {
      "messages": [
        {
          "role": "system",
          "content": "You are a helpful assistant."
        },
        {
          "role": "user",
          "content": "Can you summarize Prince Hamlet of William Shakespeare in around 100 words?"
        }
      ],
      "x_llm_interface": "openai/v1/chat/completions"
    }
  }
}
```
{% include copy.html %}

对于 Amazon Bedrock Converse Stream 模型，在 `inputs` 字段中提供输入文本，并将 `x_llm_interface` 设置为 `bedrock/converse/claude`：

```json
{
  "model_id": "your_model_id",
  "ml_predict_model_stream_request_body": {
    "parameters": {
      "inputs": "Can you summarize Prince Hamlet of William Shakespeare in around 100 words?",
      "x_llm_interface": "bedrock/converse/claude"
    }
  }
}
```
{% include copy.html %}

以下示例显示了从 OpenAI Chat Completion 模型流式预测的 Java gRPC 客户端。将模型 ID 和消息替换为与您的模型配置匹配的值：

```java
import org.opensearch.protobufs.*;
import org.opensearch.protobufs.services.MLServiceGrpc;
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

import java.util.Iterator;

public class PredictModelStreamClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder.forAddress("localhost", 9400)
                .usePlaintext()
                .build();

        // 为 ML 操作创建 gRPC stub
        MLServiceGrpc.MLServiceBlockingStub mlStub = MLServiceGrpc.newBlockingStub(channel);

        // 为 OpenAI Chat Completion 模型构建请求参数
        Parameters parameters = Parameters.newBuilder()
            .addMessages(Messages.newBuilder()
                .setRole("system")
                .setContent("You are a helpful assistant.")
                .build())
            .addMessages(Messages.newBuilder()
                .setRole("user")
                .setContent("Can you summarize Prince Hamlet of William Shakespeare in around 100 words?")
                .build())
            .setXLlmInterface("openai/v1/chat/completions")
            .build();

        // 创建流式预测请求
        MlPredictModelStreamRequest request = MlPredictModelStreamRequest.newBuilder()
            .setModelId("your_model_id")
            .setMlPredictModelStreamRequestBody(MLPredictModelStreamRequestBody.newBuilder()
                .setParameters(parameters)
                .build())
            .build();

        // 执行请求并读取流式响应
        try {
            Iterator<PredictResponse> responses = mlStub.predictModelStream(request);
            while (responses.hasNext()) {
                PredictResponse response = responses.next();
                for (InferenceResults results : response.getInferenceResultsList()) {
                    for (Output output : results.getOutputList()) {
                        DataAsMap chunk = output.getDataAsMap();
                        System.out.print(chunk.getContent());
                        if (chunk.getIsLast()) {
                            System.out.println("\n[stream complete]");
                        }
                    }
                }
            }
        } catch (io.grpc.StatusRuntimeException e) {
            System.err.println("gRPC 预测流请求失败，状态: " + e.getStatus());
            System.err.println("错误消息: " + e.getMessage());
        }

        channel.shutdown();
    }
}
```
{% include copy.html %}

对于 Amazon Bedrock Converse Stream 模型，使用 `setInputs` 而不是 `addMessages` 构建请求参数。其余客户端代码保持不变：

```java
Parameters parameters = Parameters.newBuilder()
    .setInputs("Can you summarize Prince Hamlet of William Shakespeare in around 100 words?")
    .setXLlmInterface("bedrock/converse/claude")
    .build();

MlPredictModelStreamRequest request = MlPredictModelStreamRequest.newBuilder()
    .setModelId("your_model_id")
    .setMlPredictModelStreamRequestBody(MLPredictModelStreamRequestBody.newBuilder()
        .setParameters(parameters)
        .build())
    .build();
```
{% include copy.html %}

## 示例响应

服务器返回一系列 `PredictResponse` 消息。每条消息在 `content` 字段中携带一个生成文本块，最终消息将 `isLast` 设置为 `true`。以下示例显示了流式块的 JSON 表示形式：

```json
{
  "inferenceResults": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "content": "Hello",
            "isLast": false
          }
        }
      ]
    }
  ]
}
```

## 相关文档

- [流式预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict-stream/) -- 用于流式预测的 REST 等效项
- [使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/) -- gRPC 传输配置和客户端要求
