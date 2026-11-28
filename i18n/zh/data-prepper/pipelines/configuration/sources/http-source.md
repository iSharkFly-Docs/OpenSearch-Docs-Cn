---
layout: default
title: http_source
parent: Sources
grand_parent: 管道
nav_order: 5
---

# http_source

`http_source` 是一个支持 HTTP 的 source 插件。目前，`http_source` 仅支持用于传入请求的 JSON UTF-8 编解码器，例如 `[{"key1": "value1"}, {"key2": "value2"}]`。下表描述了可用于配置 `http_source` source 的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
port | 否 | 整数 | source 运行的端口。默认值为 `2021`。有效选项在 `0` 到 `65535` 之间。
health_check_service | 否 | 布尔值 | 在定义的端口上的 `/health` 端点上启用健康检查服务。默认值为 `false`。
unauthenticated_health_check | 否 | 布尔值 | 确定健康检查端点是否需要身份验证。如果未定义身份验证，Data Prepper 将忽略此选项。默认值为 `false`。
request_timeout | 否 | 整数 | 请求超时，以毫秒为单位。默认值为 `10000`。
thread_count | 否 | 整数 | 在 ScheduledThreadPool 中保持的线程数。默认值为 `200`。
max_connection_count | 否 | 整数 | 允许的最大打开连接数。默认值为 `500`。
max_pending_requests | 否 | 整数 | `ScheduledThreadPool` 工作队列中允许的最大任务数。默认值为 `1024`。
authentication | 否 | 对象 | 身份验证配置。默认情况下，这会为管道创建一个未经身份验证的服务器。这使用可插拔的 HTTPS 身份验证。要使用基本身份验证，请使用 `username` 和 `password` 定义 `http_basic` 插件。要提供自定义身份验证，请使用或创建实现 [ArmeriaHttpAuthenticationProvider](https://github.com/opensearch-project/data-prepper/blob/1.2.0/data-prepper-plugins/armeria-common/src/main/java/com/amazon/dataprepper/armeria/authentication/ArmeriaHttpAuthenticationProvider.java) 的插件。
ssl | 否 | 布尔值 | 启用 TLS/SSL。默认值为 false。
ssl_certificate_file | 有条件 | 字符串 | SSL 证书链文件路径或 Amazon Simple Storage Service (Amazon S3) 路径。Amazon S3 路径示例 `s3://<bucketName>/<path>`。如果 `ssl` 设置为 true 且 `use_acm_certificate_for_ssl` 设置为 false 则必需。
ssl_key_file | 有条件 | 字符串 | SSL 密钥文件路径或 Amazon S3 路径。Amazon S3 路径示例 `s3://<bucketName>/<path>`。如果 `ssl` 设置为 true 且 `use_acm_certificate_for_ssl` 设置为 false 则必需。
use_acm_certificate_for_ssl | 否 | 布尔值 | 使用 AWS Certificate Manager (ACM) 的证书和私钥启用 TLS/SSL。默认值为 false。
acm_certificate_arn | 有条件 | 字符串 | ACM 证书 Amazon Resource Name (ARN)。ACM 证书优先于 Amazon S3 或本地文件系统证书。如果 `use_acm_certificate_for_ssl` 设置为 true 则必需。
acm_private_key_password | 否 | 字符串 | 解密私钥的 ACM 私钥密码。如果未提供，Data Prepper 生成随机密码。
acm_certificate_timeout_millis | 否 | 整数 | ACM 获取证书的超时时间（以毫秒为单位）。默认值为 120000。
aws_region | 有条件 | 字符串 | ACM 或 Amazon S3 使用的 AWS 区域。如果 `use_acm_certificate_for_ssl` 设置为 true 或 `ssl_certificate_file` 和 `ssl_key_file` 是 Amazon S3 路径则必需。

<!--- ## 配置

将在此部分添加内容。--->

## 指标

`http_source` source 包含以下指标。

### 计数器

- `requestsReceived`：测量 `/log/ingest` 端点接收的请求总数。
- `requestsRejected`：测量 HTTP Source 插件拒绝的请求总数（429 响应状态代码）。
- `successRequests`：测量 HTTP Source 插件成功处理的请求总数（200 响应状态代码）。
- `badRequests`：测量 HTTP Source 插件处理的内容类型或格式无效的请求总数（400 响应状态代码）。
- `requestTimeouts`：测量在 HTTP source 服务器中超时的请求总数（415 响应状态代码）。
- `requestsTooLarge`：测量事件大小大于缓冲区容量的请求总数（413 响应状态代码）。
- `internalServerError`：测量 HTTP Source 处理的具有自定义异常类型的请求总数（500 响应状态代码）。

### 计时器

- `requestProcessDuration`：测量 HTTP Source 插件处理请求的延迟（以秒为单位）。

### 分布摘要

- `payloadSize`：测量传入请求负载大小（以字节为单位）。
