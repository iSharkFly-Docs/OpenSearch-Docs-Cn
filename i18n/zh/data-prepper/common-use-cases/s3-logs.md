---
layout: default
title: S3 日志
parent: 常见用例
nav_order: 40
---

# S3 日志

Data Prepper 允许你从 [Amazon Simple Storage Service](https://aws.amazon.com/s3/)（Amazon S3）加载日志，包括传统日志、JSON 文档和 CSV 日志。


## 架构

Data Prepper 可以使用 [Amazon Simple Queue Service (SQS)](https://aws.amazon.com/sqs/)（Amazon SQS）队列和 [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html) 从 S3 存储桶读取对象。

Data Prepper 轮询 Amazon SQS 队列以获取 S3 事件通知。当 Data Prepper 收到 S3 对象已创建的通知时，Data Prepper 会读取并解析该 S3 对象。

以下图表显示了所涉及组件的整体架构。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper/s3-source/s3-architecture.jpg" alt="S3 source architecture">{: .img-fluid}

数据流程如下：

1. 系统将日志生成到 S3 存储桶。
2. S3 在 SQS 队列中创建 S3 事件通知。
3. Data Prepper 轮询 Amazon SQS 以获取消息，然后接收消息。
4. Data Prepper 从 S3 对象下载内容。
5. Data Prepper 将 S3 对象中的内容作为文档发送到 OpenSearch。


## 管道概述

Data Prepper 支持使用 [`s3` source]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3/) 从 S3 读取数据。

以下图表显示了从 S3 读取的 Data Prepper 管道的概念轮廓。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper/s3-source/s3-pipeline.jpg" alt="S3 source architecture">{: .img-fluid}

## 先决条件

在 Data Prepper 可以从 S3 读取日志数据之前，你需要以下先决条件：

- 一个 S3 存储桶。
- 将日志写入 S3 的日志生产者。确切的日志生产者将根据你的具体用例而有所不同，但可能包括将日志写入 S3 或像 Amazon CloudWatch 这样的服务。


## 入门

使用以下步骤开始使用 Data Prepper 从 S3 加载日志。

1. 为你的 S3 事件通知创建一个 [SQS 标准队列](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/step-create-queue.html)。
2. 为 SQS 配置[存储桶通知](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ways-to-add-notification-config-to-bucket.html)。使用 `s3:ObjectCreated:*` 事件类型。
3. 授予 Data Prepper 访问 SQS 和 S3 的 [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) 权限。
4. （推荐）创建一个 [SQS 死信队列](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)（DLQ）。
5. （推荐）配置 SQS 重试策略以将失败的消息移动到 DLQ。

### 为 Data Prepper 设置权限

要查看 S3 日志，Data Prepper 需要访问 Amazon SQS 和 S3。
使用以下示例设置权限：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "s3-access",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<YOUR-BUCKET>/*"
        },
        {
            "Sid": "sqs-access",
            "Effect": "Allow",
            "Action": [
                "sqs:DeleteMessage",
                "sqs:ReceiveMessage"
            ],
            "Resource": "arn:aws:sqs:<YOUR-REGION>:<123456789012>:<YOUR-SQS-QUEUE>"
        },
        {
            "Sid": "kms-access",
            "Effect": "Allow",
            "Action": "kms:Decrypt",
            "Resource": "arn:aws:kms:<YOUR-REGION>:<123456789012>:key/<YOUR-KMS-KEY>"
        }
    ]
}
```

如果你的 S3 对象或 SQS 队列不使用 KMS，你可以删除 `kms:Decrypt` 权限。

### SQS 死信队列

有两个选项用于处理处理 S3 对象时产生的错误：

- 使用 SQS 死信队列（DLQ）来跟踪故障。这是推荐的方法。
- 从 SQS 删除消息。你必须手动找到 S3 对象并纠正错误。

以下图表显示了使用带有 DLQ 的 SQS 时的系统架构。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper/s3-source/s3-architecture-dlq.jpg" alt="S3 source architecture with dlq">{: .img-fluid}

要使用 SQS 死信队列，请执行以下步骤：

1. 创建一个新的 SQS 标准队列作为你的 DLQ。
2. 配置你的 SQS 重试策略[以使用你的 DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue.html)。考虑对"最大接收次数"设置使用较低的值，如 2 或 3。
3. 配置 Data Prepper `s3` source 对 `on_error` 使用 `retain_messages`。这是默认行为。

## 管道设计

创建管道以从 S3 读取日志，从 [`s3`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3/) source 插件开始。使用以下示例作为指导。

```yaml
s3-log-pipeline:
   source:
     s3:
       notification_type: sqs
       compression: gzip
       codec:
         newline:
       sqs:
         # 将此值更改为你的 SQS 队列 URL
         queue_url: "arn:aws:sqs:<YOUR-REGION>:<123456789012>:<YOUR-SQS-QUEUE>"
         visibility_timeout: "2m"
```

根据你的用例配置以下选项：

* `queue_url`：这是 SQS 队列 URL，对于你的管道始终是唯一的。
* `codec`：编解码器确定如何解析传入数据。
* `visibility_timeout`：将此值配置得足够大，以便 Data Prepper 处理 10 个 S3 对象。但是，如果将此值设置得太大，则在 Data Prepper 重试之前，处理失败的消息将至少需要指定的时间。

每个选项的默认值适用于大多数用例。有关 S3 source 的所有可用选项，请参阅 [`s3`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3/)。

```yaml
s3-log-pipeline:
   source:
     s3:
       notification_type: sqs
       compression: gzip
       codec:
         newline:
       sqs:
         # 将此值更改为你的 SQS 队列 URL
         queue_url: "arn:aws:sqs:<YOUR-REGION>:<123456789012>:<YOUR-SQS-QUEUE>"
         visibility_timeout: "2m"
       aws:
         # 指定正确的区域
         region: "<YOUR-REGION>"
         # 这显示使用 STS 角色，但你也可以使用系统的默认权限。
         sts_role_arn: "arn:aws:iam::<123456789012>:role/<DATA-PREPPER-ROLE>"
   processor:
     # 你可以配置 grok 模式以在 OpenSearch 中丰富你的文档。
     #- grok:
     #    match:
     #      message: [ "%{COMMONAPACHELOG}" ]
   sink:
     - opensearch:
         hosts: [ "https://localhost:9200" ]
         # 更改为你的凭据
         username: "admin"
         password: "admin"
         index: s3_logs
```

## 多个 Data Prepper 管道

我们建议每个 Data Prepper 管道有一个 SQS 队列。此外，你可以让同一集群中的多个节点从同一个 SQS 队列读取，这不需要对 Data Prepper 进行额外配置。

如果你有多个管道，则必须为每个管道创建多个 SQS 队列，即使两个管道使用相同的 S3 存储桶。

## Amazon SNS 扇出模式

为了满足 S3 生成的日志规模，一些用户需要多个 SQS 队列来存储他们的日志。你可以使用 [Amazon Simple Notification Service](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)（Amazon SNS）将事件通知从 S3 路由到 SQS [扇出模式](https://docs.aws.amazon.com/sns/latest/dg/sns-common-scenarios.html)。使用 SNS，所有 S3 事件通知直接发送到单个 SNS 主题，你可以在其中订阅多个 SQS 队列。

为了确保 Data Prepper 可以直接解析来自 SNS 主题的事件，请在 SNS 到 SQS 订阅上配置[原始消息传递](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html)。设置此选项不会影响订阅该 SNS 主题的其他 SQS 队列。
