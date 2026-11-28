---
layout: default
title: 死信队列
parent: 管道
nav_order: 13
---

# 死信队列

Data Prepper 管道支持死信队列（DLQ），用于卸载失败的事件并使其可供分析。

截至 Data Prepper 2.3，只有 `s3` source 支持 DLQ。

## 配置 DLQ 写入器

要为 `s3` source 配置 DLQ 写入器，请将以下内容添加到你的 pipeline.yaml 文件：

```yaml
  sink:
    opensearch:
      dlq:
        s3:
          bucket: "my-dlq-bucket"
          key_path_prefix: "dlq-files/"
          region: "us-west-2"
          sts_role_arn: "arn:aws:iam::123456789012:role/dlq-role"
```

生成的 DLQ 文件输出为 DLQ 对象的 JSON 数组。写入 S3 DLQ 的任何文件都包含以下名称模式：

```
dlq-v${version}-${pipelineName}-${pluginId}-${timestampIso8601}-${uniqueId}
```
名称模式中的以下信息会被替换：


- `version`：Data Prepper 版本。
- `pipelineName`：pipeline.yaml 中指示的管道名称。
- `pluginId`：与 DLQ 事件关联的插件的 ID。

## 配置

DLQ 支持以下配置选项。

选项 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
bucket | 是 | String | DLQ 输出失败记录的存储桶名称。
key_path_prefix | 否 | String | S3 存储桶中使用的 `key_prefix`。默认为 `""`。支持时间值模式变量，如 `/%{yyyy}/%{MM}/%{dd}`，包括 [Java DateTimeFormatter](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html) 中列出的任何变量。例如，使用 `/%{yyyy}/%{MM}/%{dd}` 模式时，你可以将 `key_prefix` 设置为 `/2023/01/24`。
region | 否 | String | S3 存储桶的 AWS 区域。默认为 `us-east-1`。
sts_role_arn | 否 | String | DLQ 假设的 STS 角色，以便写入 AWS S3 存储桶。默认为 `null`，使用凭据的标准 SDK 行为。要使用此选项，S3 存储桶必须配置 `S3:PutObject` 权限。

当将 DLQ 与 OpenSearch sink 一起使用时，你可以配置 [max_retries]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/#configure-max_retries) 选项，以在 sink 达到最大重试次数时将失败数据发送到 DLQ。


## 指标

DLQ 支持以下指标。

### 计数器

- `dlqS3RecordsSuccess`：测量成功发送到 S3 的记录数。
- `dlqS3RecordsFailed`：测量发送到 S3 失败的记录数。
- `dlqS3RequestSuccess`：测量成功的 S3 请求数。
- `dlqS3RequestFailed`：测量失败的 S3 请求数。

### 分布摘要

- `dlqS3RequestSizeBytes`：测量 S3 请求负载大小（以字节为单位）的分布。

### 计时器

- `dlqS3RequestLatency`：测量发送每个 S3 请求的延迟，包括重试。

## DLQ 对象

DLQ 支持以下 DLQ 对象：

* `pluginId`：发起发送到 DLQ 的事件的插件的 ID。
* `pluginName`：插件的名称。
* `failedData`：包含失败对象及其选项的对象。此对象对每个插件是唯一的。
* `pipelineName`：事件失败的 Data Prepper 管道的名称。
* `timestamp`：`ISO8601` 格式的失败时间戳。
