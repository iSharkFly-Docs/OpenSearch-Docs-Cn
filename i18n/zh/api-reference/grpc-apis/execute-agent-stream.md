---
layout: default
title: 流式执行代理（gRPC）
parent: gRPC APIs
nav_order: 50
---

# 流式执行代理 API（gRPC）
**3.8 版本引入**
{: .label .label-purple }

gRPC 流式执行代理 API 提供了一个二进制接口，用于使用 protocol buffers 通过 gRPC 流式执行代理。服务器在代理生成响应块时将其流式传输到客户端，因此客户端可以在执行完成之前开始处理输出。对于从大型语言模型（LLM）生成逐令牌输出的对话代理，请使用流式传输。

您可以通过 REST 或 gRPC 流式执行代理。两种传输方式都返回相同的增量生成输出，因此请选择最适合您客户端的方式：

- **REST 流式传输**使用 HTTP 上的服务器发送事件（SSE），浏览器、标准 HTTP 客户端和命令行工具（如 cURL）都直接支持。这是一个实验性功能，不建议在生产环境中使用。有关更多信息，请参阅[流式执行代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-stream-agent/)。
- **gRPC 流式传输**使用 HTTP/2 上的 protocol buffers。此传输提供更低的序列化开销和更小的有效负载、具有 HTTP/2 流量控制和连接多路复用的原生服务器流式传输语义，以及强类型 schema，您可以从中生成任何 [gRPC 支持语言](https://grpc.io/docs/languages/)的客户端。

支持以下外部托管模型的流式代理执行：

- [OpenAI Chat Completion](https://platform.openai.com/docs/api-reference/completions)
- [Amazon Bedrock Converse Stream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)

## 先决条件

在使用 gRPC 流式执行代理 API 之前，请确保您已满足以下先决条件：

- 在集群上启用 gRPC 传输。有关更多信息，请参阅[使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。
- 在客户端获取 ML Commons protobuf。有关获取 protobuf 的方法，请参阅[使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。
- 注册使用支持流式传输模型的代理。有关代理和连接器配置，请参阅[流式执行代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-stream-agent/#step-2-register-a-compatible-externally-hosted-model)。

## gRPC 服务和方法

gRPC 流式执行代理 API 位于 [`MLService`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/services/ml_service.proto#L22) 服务中。

您可以通过在 `MLService` 中调用 [`ExecuteAgentStream`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/services/ml_service.proto#L27) 方法来提交流式代理执行请求。该方法接受一个 [`MlExecuteAgentStreamRequest`](#mlexecuteagentstreamrequest-fields) 并返回一个 [`PredictResponse`](#response-fields) 消息流。

`ExecuteAgentStream` 是一个服务器流式远程过程调用（RPC）：客户端发送单个请求，服务器返回一系列响应消息。最终消息将 `is_last` 设置为 `true`，然后服务器关闭流。
{: .note}

## 请求字段

gRPC 流式执行代理 API 支持以下请求字段。

### MlExecuteAgentStreamRequest 字段

[`MlExecuteAgentStreamRequest`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3396) 消息接受以下字段。

| 字段 | Protobuf 类型 | 必需 | 描述 |
| :---- | :---- | :---- | :---- |
| `agent_id` | `string` | 必需 | 要执行的代理的 ID。 |
| `ml_execute_agent_stream_request_body` | [`MLExecuteAgentStreamRequestBody`](#mlexecuteagentstreamrequestbody-fields) | 必需 | 包含执行参数的请求有效负载。 |

<!-- vale off -->
### MLExecuteAgentStreamRequestBody 字段
<!-- vale on -->

[`MLExecuteAgentStreamRequestBody`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3318) 消息接受以下字段。

| 字段 | Protobuf 类型 | 必需 | 描述 |
| :---- | :---- | :---- | :---- |
| `parameters` | [`Parameters`](#parameters-fields) | 必需 | 传递给代理的输入参数。 |

### Parameters 字段

对于代理执行，[`Parameters`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3356) 消息接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `question` | `string` | 发送给代理的输入问题。 |

## 响应字段

服务器流式传输一系列 [`PredictResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.6.0/protos/schemas/common.proto#L3367) 消息。每条消息携带一个生成输出的块，并提供以下字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `inference_results` | `repeated InferenceResults` | 该块的推理结果。 |
| `inference_results.output` | `repeated Output` | 每个推理结果的输出对象。 |
| `inference_results.output.name` | `string` | 输出字段的名称（通常是 `response`）。 |
| `inference_results.output.result` | `string` | `memory_id` 和 `parent_interaction_id` 字段的值。 |
| `inference_results.output.data_as_map` | `DataAsMap` | 该块的响应内容和元数据。 |
| `inference_results.output.data_as_map.content` | `string` | 该块的文本内容。连接各块的 `content` 值以重建完整响应。 |
| `inference_results.output.data_as_map.is_last` | `bool` | 这是否是流中的最后一个块。当为 `true` 时，不再发送更多消息。 |

## 示例请求

以下示例显示了 gRPC 请求消息的 JSON 表示形式。将 `agent_id` 和 `question` 替换为与您的代理配置匹配的值：

```json
{
  "agent_id": "your_agent_id",
  "ml_execute_agent_stream_request_body": {
    "parameters": {
      "question": "List indices in my cluster"
    }
  }
}
```
{% include copy.html %}

以下示例显示了流式执行对话代理的 Java gRPC 客户端。将代理 ID 和问题替换为与您的代理配置匹配的值：

```java
import org.opensearch.protobufs.*;
import org.opensearch.protobufs.services.MLServiceGrpc;
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

import java.util.Iterator;

public class ExecuteAgentStreamClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder.forAddress("localhost", 9400)
                .usePlaintext()
                .build();

        // 为 ML 操作创建 gRPC stub
        MLServiceGrpc.MLServiceBlockingStub mlStub = MLServiceGrpc.newBlockingStub(channel);

        // 为代理构建请求参数
        Parameters parameters = Parameters.newBuilder()
            .setQuestion("List indices in my cluster")
            .build();

        // 创建流式代理执行请求
        MlExecuteAgentStreamRequest request = MlExecuteAgentStreamRequest.newBuilder()
            .setAgentId("your_agent_id")
            .setMlExecuteAgentStreamRequestBody(MLExecuteAgentStreamRequestBody.newBuilder()
                .setParameters(parameters)
                .build())
            .build();

        // 执行请求并读取流式响应
        try {
            Iterator<PredictResponse> responses = mlStub.executeAgentStream(request);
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
            System.err.println("gRPC 执行代理流请求失败，状态: " + e.getStatus());
            System.err.println("错误消息: " + e.getMessage());
        }

        channel.shutdown();
    }
}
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
          "name": "memory_id",
          "result": "6CMnkJ8BLGHoqtB13ipp"
        },
        {
          "name": "parent_interaction_id",
          "result": "6SMnkJ8BLGHoqtB13irB"
        },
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

- [流式执行代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-stream-agent/) -- 用于流式代理执行的 REST 等效项
- [使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/) -- gRPC 传输配置和客户端要求
