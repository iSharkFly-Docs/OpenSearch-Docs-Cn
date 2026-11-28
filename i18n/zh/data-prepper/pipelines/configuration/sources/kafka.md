---
layout: default
title: kafka
parent: Sources
grand_parent: 管道
nav_order: 6
---

# kafka

你可以在 Data Prepper 中使用 Apache Kafka source (`kafka`) 从一个或多个 Kafka [主题](https://kafka.apache.org/intro#intro_concepts_and_terms)读取记录。这些记录包含你的 Data Prepper 管道可以摄取的事件。`kafka` source 使用 Kafka 的 [Consumer API](https://kafka.apache.org/documentation/#consumerapi) 从 Kafka 代理消费消息，然后创建 Data Prepper 事件以供 Data Prepper 管道进一步处理。

## 用法

以下示例展示了 Data Prepper 管道中的 `kafka` source：

```json
kafka-pipeline:
  source:
    kafka:
      bootstrap_servers:
        - 127.0.0.1:9093
      topics:
        - name: Topic1
          group_id: groupID1
        - name: Topic2
          group_id: groupID1
```

## 配置

将以下配置选项与 `kafka` source 一起使用。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`bootstrap_servers` | 是，当不使用 Amazon Managed Streaming for Apache Kafka (Amazon MSK) 作为集群时。 | IP 地址 | 初始连接到 Kafka 集群的主机或端口。你可以使用每个代理的 IP 地址或端口号配置多个 Kafka 代理。当使用 [Amazon MSK](https://aws.amazon.com/msk/) 作为 Kafka 集群时，bootstrap 服务器信息是使用配置中提供的 MSK Amazon Resource Name (ARN) 从 MSK 获取的。
`topics` | 是 | JSON 数组 | Data Prepper `kafka` source 用于读取消息的 Kafka 主题。你最多可以配置 10 个主题。有关 `topics` 配置选项的更多信息，请参阅[主题](#主题)。
`schema` | 否 | JSON 对象 | 模式注册表配置。有关更多信息，请参阅[模式](#模式)。
`authentication` | 否 | JSON 对象 | 设置管道和 Kafka 的身份验证选项。有关更多信息，请参阅[身份验证](#身份验证)。
`encryption` | 否 | JSON 对象 | 加密配置。有关更多信息，请参阅[加密](#加密)。
`aws` | 否 | JSON 对象 | AWS 配置。有关更多信息，请参阅 [aws](#aws)。
`acknowledgments` | 否 | 布尔值 | 如果为 `true`，则启用 `kafka` source 在 OpenSearch sink 接收事件时接收[端到端确认]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/pipelines/#end-to-end-acknowledgments)。默认为 `false`。
`client_dns_lookup` | 是，当使用 DNS 别名时。 | 字符串 | 设置 Kafka 的 `client.dns.lookup` 选项。默认为 `default`。

### 主题

在 `topics` 数组中使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`name` | 是 | 字符串 | 每个 Kafka 主题的名称。
`group_id` | 是 | 字符串 | 设置 Kafka 的 `group.id` 选项。
`workers` | 否 | 整数 | 与每个主题关联的多线程消费者数量。默认为 `2`。最大值为 `200`。
`serde_format` | 否 | 字符串 | 表示主题中消息的序列化和反序列化格式。默认为 `plaintext`。
`auto_commit` | 否 | 布尔值 | 当为 `false` 时，消费者的偏移量不会在后台定期提交到 Kafka。默认为 `false`。
`commit_interval` | 否 | 整数 | 当 `auto_commit` 设置为 `true` 时，通过 Kafka 的 `auto.commit.interval.ms` 选项设置消费者偏移量自动提交到 Kafka 的频率（以秒为单位）。默认为 `5s`。
`session_timeout` | 否 | 整数 | 使用 Kafka 的组管理功能时，source 检测客户端故障的时间量，可用于平衡数据流。默认为 `45s`。
`auto_offset_reset` | 否 | 字符串 | 通过 Kafka 的 `auto.offset.reset` 选项自动将偏移量重置为更早或最新的偏移量。默认为 `latest`。
`thread_waiting_time` | 否 | 整数 | 线程等待前一个线程完成其任务并向下一个线程发出信号的时间量。Kafka 消费者 API 轮询超时值设置为此设置的一半。默认为 `5s`。
`max_partition_fetch_bytes` | 否 | 整数 | 通过 Kafka 的 `max.partition.fetch.bytes` 设置，从每个分区返回的数据的最大限制（以兆字节为单位）。默认为 `1mb`。
`heart_beat_interval` | 否 | 整数 | 通过 Kafka 的 `heartbeat.interval.ms` 设置，使用 Kafka 的组管理功能时，向消费者协调器发送心跳的预期时间间隔。默认为 `5s`。
`fetch_max_wait` | 否 | 整数 | 当没有足够的数据满足 `fetch_min_bytes` 要求时，通过 Kafka 的 `fetch.max.wait.ms` 设置，服务器阻塞获取请求的最长时间。默认为 `500ms`。
`fetch_max_bytes` | 否 | 整数 | 通过 Kafka 的 `fetch.max.bytes` 设置，代理接受的最大记录大小。默认为 `50mb`。
`fetch_min_bytes` | 否 | 整数 | 通过 Kafka 的 `retry.backoff.ms` 设置，服务器在获取请求期间返回的最小数据量。默认为 `1b`。
`retry_backoff` | 否 | 整数 | 尝试重试对给定主题分区的失败请求之前等待的时间量。默认为 `10s`。
`max_poll_interval` | 否 | 整数 | 通过 Kafka 的 `max.poll.interval.ms` 选项，使用组管理时 `poll()` 调用之间的最大延迟。默认为 `300s`。
`consumer_max_poll_records` | 否 | 整数 | 通过 Kafka 的 `max.poll.records` 设置，单次 `poll()` 调用返回的最大记录数。默认为 `500`。
`key_mode` | 否 | 字符串 | 表示应如何处理 Kafka 消息的键字段。默认设置为 `include_as_field`，将键包含在 `kafka_key` 事件中。`include_as_metadata` 设置将键包含在事件的元数据中。`discard` 设置丢弃键。

### 模式

以下选项在 `schema` 配置中是必需的。

选项 | 类型 | 描述
:--- | :--- | :---
`type` | 字符串 | 根据你的注册表设置模式类型，可以是 AWS Glue Schema Registry `aws_glue` 或 Confluent Schema Registry `confluent`。使用 `aws_glue` 注册表时，请设置任何 [AWS](#aws) 配置选项。

以下配置选项仅在使用 `confluent` 注册表时是必需的。

选项 | 类型 | 描述
:--- | :--- | :---
`registry_url` | 字符串 | 将记录值从 `bytearray` 反序列化为字符串。默认为 `org.apache.kafka.common.serialization.StringDeserializer`。
`version` | 字符串 | 将记录键从 `bytearray` 反序列化为字符串。默认为 `org.apache.kafka.common.serialization.StringDeserializer`。
`schema_registry_api_key` | 字符串 | 模式注册表 API 密钥。
`schema_registry_api_secret` | 字符串 | 模式注册表 API 密钥。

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
`aws_msk_iam` | 字符串 | Amazon MSK AWS Identity and Access Management (IAM) 配置。如果设置为 `role`，则使用 `aws` 配置中设置的 `sts_role_arm`。默认为 `default`。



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
`Insecure` | 否 | 布尔值 | 用于关闭 SSL 证书验证的布尔标志。如果设置为 `true`，则关闭证书颁发机构 (CA) 证书验证并发送不安全的 HTTP 请求。默认为 `false`。


#### AWS

设置 `aws` 服务身份验证时使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`region` | 否 | 字符串 | 用于凭证的 AWS 区域。默认为[确定区域的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/region-selection.html)。
`sts_role_arn` | 否 | 字符串 | 用于 Amazon Simple Queue Service (Amazon SQS) 和 Amazon Simple Storage Service (Amazon S3) 请求的 AWS Security Token Service (AWS STS) 角色。默认为 `null`，它将使用[凭证的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)。
`msk` | 否 | JSON 对象 | [MSK](#msk) 配置设置。

#### MSK

在 `msk` 对象内使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`arn` | 是 | 字符串 | 要使用的 [MSK ARN](https://docs.aws.amazon.com/msk/1.0/apireference/configurations-arn.html)。
`broker_connection_type` 否 | 字符串 | 与 MSK 代理一起使用的连接器类型，可以是 `public`、`single_vpc` 或 `multip_vpc`。默认为 `single_vpc`。
