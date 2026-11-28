---
layout: default
title: kafka
parent: Buffers
grand_parent: 管道
nav_order: 80
---

# kafka

`kafka` buffer 将数据缓冲到 Apache Kafka 主题中。它使用 Kafka 主题在数据传输过程中持久化数据。

以下示例展示如何在 HTTP 管道中运行 Kafka buffer。
它针对本地运行的 Kafka 集群运行。

```
kafka-buffer-pipeline:
  source:
    http:
  buffer:
    kafka:
      bootstrap_servers: ["localhost:9092"]
      encryption:
        type: none
      topics:
        - name: my-buffer-topic
          group_id: data-prepper
          create_topic: true
  processor:
    - grok:
        match:
          message: [ "%{COMMONAPACHELOG}" ]
  sink:
    - stdout:
```

## 配置选项

将以下配置选项与 `kafka` buffer 一起使用。


选项 | 是否必需 | 类型 | 描述
--- | --- | --- | ---
`bootstrap_servers` | 是 | 字符串列表 | 初始连接到 Kafka 集群的主机和端口。你可以使用每个代理的 IP 地址或端口号配置多个 Kafka 代理。当使用 [Amazon Managed Streaming for Apache Kafka (Amazon MSK)](https://aws.amazon.com/msk/) 作为 Kafka 集群时，bootstrap 服务器信息是使用配置中提供的 Amazon Resource Name (ARN) 从 Amazon MSK 获取的。
`topics` | 是 | 列表 | 要使用的[主题](#主题)列表。每个 buffer 必须提供一个主题。
`authentication` | 否 | [身份验证](#身份验证) | 设置管道和 Kafka 的身份验证选项。有关更多信息，请参阅[身份验证](#身份验证)。
`encryption` | 否 | [加密](#加密) | 传输中加密的加密配置。有关更多信息，请参阅[加密](#加密)。
`aws` | 否 | [AWS](#aws) | AWS 配置。有关更多信息，请参阅 [aws](#aws)。


### 主题

`topic` 选项配置单个 Kafka 主题，并告诉 `kafka` buffer 如何使用该主题。


选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`name` | 是 | 字符串 | Kafka 主题的名称。
`group_id` | 是 | 字符串 | 设置 Kafka 的 `group.id` 选项。
`workers` | 否 | 整数 | 与每个主题关联的多线程消费者数量。默认为 `2`。最大值为 `200`。
`encryption_key` | 否 | 字符串 | 高级加密标准 (AES) 加密密钥，用于在将数据发送到 Kafka 之前在 Data Prepper 中加密和解密数据。此值必须是纯文本或使用 AWS Key Management Service (AWS KMS) 加密。
`kms` | 否 | AWS KMS 密钥 | 配置后，使用 AWS KMS 密钥加密数据。有关更多信息，请参阅 [`kms`](#kms)。
`auto_commit` | 否 | 布尔值 | 当为 `false` 时，消费者偏移量不会在后台定期提交到 Kafka。默认为 `false`。
`commit_interval` | 否 | 整数 | 当 `auto_commit` 设置为 `true` 时，通过 Kafka 的 `auto.commit.interval.ms` 选项设置消费者偏移量自动提交到 Kafka 的频率（以秒为单位）。默认为 `5s`。
`session_timeout` | 否 | 整数 | 使用 Kafka 的组管理功能时，source 检测客户端故障的时间量，可用于平衡数据流。默认为 `45s`。
`auto_offset_reset` | 否 | 字符串 | 通过 Kafka 的 `auto.offset.reset` 选项自动将偏移量重置为最早或最新的偏移量。默认为 `latest`。
`thread_waiting_time` | 否 | 整数 | 线程等待前一个线程完成其任务并向下一个线程发出信号的时间量。Kafka 消费者 API 轮询超时值设置为此设置的一半。默认为 `5s`。
`max_partition_fetch_bytes` | 否 | 整数 | 通过 Kafka 的 `max.partition.fetch.bytes` 设置，从每个分区返回的数据的最大限制（以兆字节为单位）。默认为 `1mb`。
`heart_beat_interval` | 否 | 整数 | 通过 Kafka 的 `heartbeat.interval.ms` 设置，使用 Kafka 的组管理功能时，向消费者协调器发送心跳的预期时间间隔。默认为 `5s`。
`fetch_max_wait` | 否 | 整数 | 当没有足够的数据满足 `fetch_min_bytes` 要求时，通过 Kafka 的 `fetch.max.wait.ms` 设置，服务器阻塞获取请求的最长时间。默认为 `500ms`。
`fetch_max_bytes` | 否 | 整数 | 通过 Kafka 的 `fetch.max.bytes` 设置，代理接受的最大记录大小。默认为 `50mb`。
`fetch_min_bytes` | 否 | 整数 | 通过 Kafka 的 `retry.backoff.ms` 设置，服务器在获取请求期间返回的最小数据量。默认为 `1b`。
`retry_backoff` | 否 | 整数 | 尝试重试对给定主题分区的失败请求之前等待的时间量。默认为 `10s`。
`max_poll_interval` | 否 | 整数 | 通过 Kafka 的 `max.poll.interval.ms` 选项，使用组管理时 `poll()` 调用之间的最大延迟。默认为 `300s`。
`consumer_max_poll_records` | 否 | 整数 | 通过 Kafka 的 `max.poll.records` 设置，单次 `poll()` 调用返回的最大记录数。默认为 `500`。


### kms

使用 AWS KMS 时，AWS KMS 密钥可以解密 `encryption_key`，使其不以纯文本形式存储。要使用 `kafka` buffer 配置 AWS KMS，请使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`key_id` | 是 | 字符串 | AWS KMS 密钥的 ID。它可以是完整的密钥 ARN 或密钥别名。
`region` | 否 | 字符串 | AWS KMS 密钥的 AWS 区域。
`sts_role_arn` | 否 | 字符串 | 用于访问 AWS KMS 密钥的 AWS Security Token Service (AWS STS) 角色 ARN。
`encryption_context` | 否 | 映射 | 提供时，发送到主题的消息将包含此映射作为 AWS KMS 加密上下文。


### 身份验证

以下选项在 `authentication` 对象内是必需的。

选项 | 类型 | 描述
:--- | :--- | :---
`sasl` | JSON 对象 | 简单身份验证和安全层 (SASL) 身份验证配置。


### SASL

配置 SASL 身份验证时使用以下选项之一。

选项 | 类型 | 描述
:--- | :--- | :---
`plaintext` | JSON 对象 | [PLAINTEXT](#sasl-plaintext) 身份验证配置。
`aws_msk_iam` | 字符串 | Amazon MSK AWS Identity and Access Management (IAM) 配置。如果设置为 `role`，则使用 `aws` 配置中设置的 `sts_role_arn`。默认为 `default`。

#### SASL PLAINTEXT

使用 [SASL PLAINTEXT](https://kafka.apache.org/10/javadoc/org/apache/kafka/common/security/auth/SecurityProtocol.html) 协议时需要以下选项。

选项 | 类型 | 描述
:--- | :--- | :---
`username` | 字符串 | PLAINTEXT 身份验证的用户名。
`password` | 字符串 | PLAINTEXT 身份验证的密码。

#### 加密

设置 SSL 加密时使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`type` | 否 | 字符串 | 加密类型。使用 `none` 禁用加密。默认为 `ssl`。
`insecure` | 否 | 布尔值 | 用于关闭 SSL 证书验证的布尔标志。如果设置为 `true`，则关闭证书颁发机构 (CA) 证书验证并发送不安全的 HTTP 请求。默认为 `false`。


#### aws

设置 `aws` 服务身份验证时使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`region` | 否 | 字符串 | 用于凭证的 AWS 区域。默认为[确定区域的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/region-selection.html)。
`sts_role_arn` | 否 | 字符串 | 用于 Amazon Simple Queue Service (Amazon SQS) 和 Amazon Simple Storage Service (Amazon S3) 请求的 AWS STS 角色。默认为 `null`，它将使用[凭证的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)。
`msk` | 否 | JSON 对象 | [Amazon MSK](#msk) 配置设置。

#### msk

在 `msk` 对象内使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`arn` | 是 | 字符串 | 要使用的 [Amazon MSK ARN](https://docs.aws.amazon.com/msk/1.0/apireference/configurations-arn.html)。
`broker_connection_type` 否 | 字符串 | 与 Amazon MSK 代理一起使用的连接器类型，可以是 `public`、`single_vpc` 或 `multi_vpc`。默认为 `single_vpc`。
