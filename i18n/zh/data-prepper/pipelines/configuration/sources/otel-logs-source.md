---
layout: default
title: otel_logs_source 
parent: Sources
grand_parent: 管道
nav_order: 25
---

# otel_logs_source


`otel_logs_source` source 是一个 OpenTelemetry source，遵循 [OpenTelemetry Protocol Specification](https://github.com/open-telemetry/oteps/blob/master/text/0035-opentelemetry-protocol.md)，并以 `ExportLogsServiceRequest` 记录的形式从 OTel Collector 接收日志。

此 source 支持 `OTLP/gRPC` 协议。
{: .note}

## 配置

你可以使用以下选项配置 `otel_logs_source` source。

| 选项 | 类型 | 描述 |
| :--- | :--- | :--- |
| port | int | 表示 `otel_logs_source` source 运行的端口。默认值为 `21892`。 |
| path | string | 表示发送未帧 HTTP 请求的路径。你可以使用此选项支持具有可配置路径的 HTTP 惯用路径的未帧 gRPC 请求。路径应以 `/` 开头，其长度至少为 1。如果配置了路径，则 `/opentelemetry.proto.collector.logs.v1.LogsService/Export` 端点对 gRPC 和 HTTP 请求都被禁用。路径可以包含 `${pipelineName}` 占位符，该占位符将被管道名称替换。如果值为空且 `unframed_requests` 为 `true`，则 source 提供的路径为 `/opentelemetry.proto.collector.logs.v1.LogsService/Export`。 | 
| request_timeout | int | 表示请求超时持续时间（以毫秒为单位）。默认值为 `10000`。 |
| health_check_service | 布尔值 | 在 `grpc.health.v1/Health/Check` 下启用 gRPC 健康检查服务。默认值为 `false`。 |
| proto_reflection_service | 布尔值 | 为 Protobuf 服务启用反射服务（请参阅 [ProtoReflectionService](https://grpc.github.io/grpc-java/javadoc/io/grpc/protobuf/services/ProtoReflectionService.html) 和 [gRPC reflection](https://github.com/grpc/grpc-java/blob/master/documentation/server-reflection-tutorial.md)）。默认值为 `false`。 |
| unframed_requests | 布尔值 | 启用未使用 gRPC wire 协议帧的请求。默认值为 `false`。 |
| thread_count  | int | `ScheduledThreadPool` 中保持的线程数。默认值为 `500`。 |
| max_connection_count | int | 允许的最大打开连接数。默认值为 `500`。 |

### SSL

你可以使用以下选项在 `otel_logs_source` source 中配置 SSL。

| 选项 | 类型 | 描述 |
| :--- | :--- | :--- |
| ssl | 布尔值 | 启用 TLS/SSL。默认值为 `true`。 |
| sslKeyCertChainFile | string | 表示 SSL 证书链文件路径或 Amazon Simple Storage Service (Amazon S3) 路径。例如，请参阅 Amazon S3 路径 `s3://<bucketName>/<path>`。如果 `ssl` 设置为 `true` 则必需。  |
| sslKeyFile | string | 表示 SSL 密钥文件路径或 Amazon S3 路径。例如，请参阅 Amazon S3 路径 `s3://<bucketName>/<path>`。如果 `ssl` 设置为 `true` 则必需。  |
| useAcmCertForSSL | 布尔值 | 使用 AWS Certificate Manager (ACM) 的证书和私钥启用 TLS/SSL。默认值为 `false`。 |
| acmCertificateArn | string | 表示 ACM 证书 Amazon Resource Name (ARN)。ACM 证书优先于 Amazon S3 或本地文件系统证书。如果 `useAcmCertForSSL` 设置为 `true` 则必需。 |
| awsRegion | string | 表示 ACM 或 Amazon S3 使用的 AWS 区域。如果 `useAcmCertForSSL` 设置为 `true` 或 `sslKeyCertChainFile` 或 `sslKeyFile` 是 Amazon S3 路径则必需。 |

## 用法

要开始，请创建 `pipeline.yaml` 文件并添加 `otel_logs_source` 作为 source：

```
source:
    - otel_logs_source:
```

## 指标

你可以将以下指标与 `otel_logs_source` source 一起使用。

| 选项 | 类型 | 描述 |
| :--- | :--- | :--- | 
| `requestTimeouts` | 计数器 | 测量超时的请求总数。 | 
| `requestsReceived` | 计数器 | 测量 `otel_logs_source` source 接收的请求总数。 |
| `badRequests` | 计数器 | 测量无法解析的请求总数。 |
| `requestsTooLarge` | 计数器 | 测量超过最大允许大小的请求总数。表示写入缓冲区的数据大小超出了缓冲区的最大容量。 |
| `internalServerError` | 计数器 | 测量由于 `requestTimeouts` 或 `requestsTooLarge` 以外的错误而出错的请求总数。 |
| `successRequests` | 计数器 | 测量成功写入缓冲区的请求总数。 |
| `payloadSize` | 分布摘要 | 测量所有传入负载大小的分布。 |
| `requestProcessDuration` | 计时器 | 测量请求处理的持续时间。 |
