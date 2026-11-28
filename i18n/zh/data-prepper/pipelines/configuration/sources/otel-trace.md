---
layout: default
title: otel_trace_source source
parent: Sources
grand_parent: 管道
nav_order: 15
---


# otel_trace source 

## 概述

`otel_trace` source 是 OpenTelemetry Collector 的 source。下表描述了可用于配置 `otel_trace` source 的选项。


选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
port | 否 | 整数 | `otel_trace` source 运行的端口。默认值为 `21890`。
request_timeout | 否 | 整数 | 请求超时，以毫秒为单位。默认值为 `10000`。
health_check_service | 否 | 布尔值 | 在 `grpc.health.v1/Health/Check` 下启用 gRPC 健康检查服务。默认值为 `false`。
unauthenticated_health_check | 否 | 布尔值 | 确定健康检查端点是否需要身份验证。如果未定义身份验证，Data Prepper 将忽略此选项。默认值为 `false`。
proto_reflection_service | 否 | 布尔值 | 为 Protobuf 服务启用反射服务（请参阅 [gRPC reflection](https://github.com/grpc/grpc/blob/master/doc/server-reflection.md) 和 [gRPC Server Reflection Tutorial](https://github.com/grpc/grpc-java/blob/master/documentation/server-reflection-tutorial.md) 文档）。默认值为 `false`。
unframed_requests | 否 | 布尔值 | 启用未使用 gRPC wire 协议帧的请求。
thread_count | 否 | 整数 | 在 ScheduledThreadPool 中保持的线程数。默认值为 `200`。
max_connection_count | 否 | 整数 | 允许的最大打开连接数。默认值为 `500`。
ssl | 否 | 布尔值 | 启用通过 TLS/SSL 连接到 OTel source 端口。默认为 `true`。
sslKeyCertChainFile | 有条件 | 字符串 | 文件系统路径或 Amazon Simple Storage Service (Amazon S3) 路径指向安全证书（例如，`"config/demo-data-prepper.crt"` 或 `"s3://my-secrets-bucket/demo-data-prepper.crt"`）。如果 `ssl` 设置为 `true` 则必需。
sslKeyFile | 有条件 | 字符串 | 文件系统路径或 Amazon S3 路径指向安全密钥（例如，`"config/demo-data-prepper.key"` 或 `"s3://my-secrets-bucket/demo-data-prepper.key"`）。如果 `ssl` 设置为 `true` 则必需。
useAcmCertForSSL | 否 | 布尔值 | 是否使用 AWS Certificate Manager (ACM) 的证书和私钥启用 TLS/SSL。默认值为 `false`。
acmCertificateArn | 有条件 | 字符串 | 表示 ACM 证书 ARN。ACM 证书优先于 S3 或本地文件系统证书。如果 `useAcmCertForSSL` 设置为 `true` 则必需。
awsRegion | 有条件 | 字符串 | 表示 ACM 或 Amazon S3 使用的 AWS 区域。如果 `useAcmCertForSSL` 设置为 `true` 或 `sslKeyCertChainFile` 和 `sslKeyFile` 是 Amazon S3 路径则必需。
authentication | 否 | 对象 | 身份验证配置。默认情况下，会为管道创建一个未经身份验证的服务器。此参数使用可插拔的 HTTPS 身份验证。要使用基本身份验证，请使用 `username` 和 `password` 定义 `http_basic` 插件。要提供自定义身份验证，请使用或创建实现 [GrpcAuthenticationProvider](https://github.com/opensearch-project/data-prepper/blob/1.2.0/data-prepper-plugins/armeria-common/src/main/java/com/amazon/dataprepper/armeria/authentication/GrpcAuthenticationProvider.java) 的插件。


## 指标

### 计数器

- `requestTimeouts`：测量超时的请求总数。
- `requestsReceived`：测量 `otel_trace` source 接收的请求总数。
- `successRequests`：测量 `otel_trace` source 插件成功处理的请求总数。
- `badRequests`：测量 `otel_trace` source 插件处理的格式无效的请求总数。
- `requestsTooLarge`：测量 span 数量超过缓冲区容量的请求总数。
- `internalServerError`：测量 `otel_trace` source 处理的具有自定义异常类型的请求总数。

### 计时器

- `requestProcessDuration`：测量 `otel_trace` source 插件处理请求的延迟（以秒为单位）。

### 分布摘要

- `payloadSize`：测量传入请求负载大小分布（以字节为单位）。
