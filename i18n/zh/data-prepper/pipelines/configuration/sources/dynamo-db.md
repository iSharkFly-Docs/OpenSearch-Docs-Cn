---
layout: default
title: dynamodb
parent: Sources
grand_parent: 管道
nav_order: 3
---

# dynamodb

`dynamodb` source 在 [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) 表上启用变更数据捕获 (CDC)。它可以使用 DynamoDB 流接收表事件，如 `create`、`update` 或 `delete`，并支持使用[时间点恢复 (PITR)](https://aws.amazon.com/dynamodb/pitr/) 进行初始快照。

source 包含两个用于流式传输 DynamoDB 事件的摄取选项：

1. 使用 [PITR](https://aws.amazon.com/dynamodb/pitr/) 的_完整初始快照_获取 DynamoDB 表当前状态的初始快照。这需要在 DynamoDB 表上启用 PITR 快照和 DynamoDB 选项。
2. 从 DynamoDB 流传输事件而不进行完整初始快照。如果你已在管道中拥有快照机制，这将非常有用。这需要在 DynamoDB 表上启用 DynamoDB 流选项。

## 用法

以下示例管道将 DynamoDB 指定为 source。它通过 PITR 快照从名为 `table-a` 的 DynamoDB 表摄取数据。它还指示 `start_position`，告诉管道如何读取 DynamoDB 流事件：

```yaml
version: "2"
cdc-pipeline:
  source:
    dynamodb:
      tables:
        - table_arn: "arn:aws:dynamodb:us-west-2:123456789012:table/table-a"
          export:
            s3_bucket: "test-bucket"
            s3_prefix: "myprefix"
          stream:
            start_position: "LATEST" # 从流中读取最新数据（默认）
      aws:
        region: "us-west-2"
        sts_role_arn: "arn:aws:iam::123456789012:role/my-iam-role"
```

## 配置选项

下表描述了 `dynamodb` source 的配置选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`aws` | 是 | AWS | AWS 配置。有关更多信息，请参阅 [aws](#aws)。
`acknowledgments` | 否 | 布尔值  | 当为 `true` 时，启用 `s3` source 在 OpenSearch sink 接收事件时接收[端到端确认]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/pipelines#end-to-end-acknowledgments)。
`shared_acknowledgement_timeout` | 否 | 持续时间 | 与确认一起使用时，从 DynamoDB 流读取的数据过期之前经过的时间量。默认为 10 分钟。
`s3_data_file_acknowledgment_timeout` | 否 | 持续时间 | 与确认一起使用时，从 DynamoDB 导出读取的数据过期之前经过的时间量。默认为 5 分钟。
`tables` | 是 | 列表 | DynamoDB 表的配置。有关更多信息，请参阅 [tables](#tables)。

### aws

在 AWS 配置中使用以下选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`region` | 否 | 字符串 | 用于凭证的 AWS 区域。默认为[确定区域的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/region-selection.html)。
`sts_role_arn` | 否 | 字符串 | 用于 Amazon Simple Queue Service (Amazon SQS) 和 Amazon Simple Storage Service (Amazon S3) 请求的 AWS Security Token Service (AWS STS) 角色。默认为 `null`，它将使用[凭证的标准 SDK 行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)。
`aws_sts_header_overrides` | 否 | 映射 | AWS Identity and Access Management (IAM) 角色为 sink 插件假设的标头覆盖映射。


### tables

将以下选项与 `tables` 配置一起使用。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`table_arn` | 是 | 字符串 | 源 DynamoDB 表的 Amazon Resource Name (ARN)。
`export` | 否 | Export | 确定如何导出 DynamoDB 事件。有关更多信息，请参阅 [export](#导出选项)。
`stream` | 否 | Stream | 确定管道如何从 DynamoDB 表读取数据。有关更多信息，请参阅 [stream](#流选项)。

#### 导出选项

以下选项允许你自定义 DynamoDB 事件的导出目标。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`s3_bucket` | 是 | 字符串 | 存储导出数据文件的目标存储桶。
`s3_prefix` | 否 | 字符串 | S3 存储桶的自定义前缀。
`s3_sse_kms_key_id` | 否 | 字符串 |  加密导出数据文件的 AWS Key Management Service (AWS KMS) 密钥。`key_id` 是 KMS 密钥的 ARN，例如 `arn:aws:kms:us-west-2:123456789012:key/0a4bc22f-bb96-4ad4-80ca-63b12b3ec147`。
`s3_region` | 否 | 字符串 | S3 存储桶的区域。

#### 流选项

以下选项允许你自定义管道如何从 DynamoDB 表读取事件。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`start_position` | 否 | 字符串 | 启用 DynamoDB 流选项时，source 开始读取流事件的位置。`LATEST` 从最新的流记录开始读取事件。
