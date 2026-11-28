---
layout: default
title: 通知
nav_order: 90
has_children: true
redirect_from:
  - /notifications-plugin/
  - /notifications-plugin/index/
---

# 通知

通知插件为来自 OpenSearch 插件的所有通知提供了一个中心位置。使用该插件，你可以配置要使用的通信服务并查看相关统计信息和故障排除信息。目前，告警和 ISM 插件已与通知插件集成。

你可以使用 OpenSearch Dashboards 或 REST API 来配置通知。Dashboards 提供了一种更有组织的方式来选择渠道类型和选择要使用的 OpenSearch 插件源，而 REST API 允许你以编程方式定义通知渠道，以便稍后进行更好的版本控制和重用。

1. 使用 Dashboards UI 首先创建一个从其他插件接收通知的渠道。支持的通信渠道包括 Amazon Chime、Amazon Simple Notification Service（Amazon SNS）、Amazon Simple Email Service（Amazon SES）、通过 SMTP 的电子邮件、Slack、Microsoft Teams 和自定义 webhook。配置渠道和插件源后，从通知插件的仪表板发送消息并开始跟踪你的通知。

2. 使用通知 REST API 配置渠道的所有设置。要使用 API，你必须有通知的名称、描述、渠道类型、要用作源的 OpenSearch 插件以及其他关联的 URL 或组。

## 创建渠道

在 OpenSearch Dashboards 中，选择 **通知**、**渠道** 和 **创建渠道**。

1. 在 **名称和描述** 部分，为渠道指定名称和可选描述。
2. 在 **配置** 部分，选择渠道类型并为每种类型输入必要的信息。有关配置使用 Amazon SNS 或电子邮件的渠道的更多信息，请参阅以下部分。如果你想使用 Amazon Chime 或 Slack，你需要指定 webhook URL。有关使用 webhook 的更多信息，请参阅 [Slack](https://api.slack.com/messaging/webhooks)、[Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/what-are-webhooks-and-connectors) 或 [Amazon Chime](https://docs.aws.amazon.com/chime/latest/ug/webhooks.html) 的文档。

如果你想使用自定义 webhook，你必须指定更多信息：参数和头。例如，如果你的端点需要基本认证，你可能需要添加一个带有授权键和 `Basic <Base64-编码的凭据字符串>` 值的头。你可能还需要将 `Content-Type` 更改为你的 webhook 要求的内容。常用值有 `application/json`、`application/xml` 和 `text/plain`。

此信息以纯文本形式存储在 OpenSearch 集群中。我们将在未来改进此设计，但目前，编码的凭据（既未加密也未哈希）可能对其他 OpenSearch 用户可见。

1. 在 **可用性** 部分，选择你想与通知渠道一起使用的 OpenSearch 插件。
2. 选择 **创建**。

### Amazon SNS 作为渠道类型

OpenSearch 支持 Amazon SNS 用于通知。与 Amazon SNS 的这种集成意味着，除了其他渠道类型之外，通知插件还可以使用 SNS 主题发送电子邮件消息、文本消息，甚至运行 AWS Lambda 函数。有关 Amazon SNS 的更多信息，请参阅 [Amazon Simple Notification Service 开发者指南](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)。

通知插件目前支持两种认证用户的方式：

1. 为用户提供对 Amazon SNS 的完全访问权限。
2. 让用户承担具有访问 Amazon SNS 权限的 AWS Identity and Access Management（IAM）角色。配置通知渠道以使用正确的 Amazon SNS 权限后，选择可以触发通知的 OpenSearch 插件。

### 提供完全 Amazon SNS 访问权限

如果你想为 IAM 用户提供完全 Amazon SNS 访问权限，请确保用户具有以下权限：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": [
        "sns:*"
      ],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```

### 承担具有 Amazon SNS 权限的 IAM 角色

如果你想让用户在没有直接拥有 Amazon SNS 完全权限的情况下发送通知，请让用户承担具有必要权限的角色。

IAM 用户必须具有以下权限才能承担角色：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "iam:ListRoles",
        "sts:AssumeRole"
      ],
      "Resource": "*"
    }
  ]
}
```

然后将此策略添加到 IAM 用户的信任关系中以实际承担角色：

```json
{
  "Version": "2012-10-17",
  "Statement": [
  {
    "Effect": "Allow",
    "Principal": {
    "AWS": "arn:aws:iam::<arn_number>:user/<iam_username>",
    },
    "Action": "sts:AssumeRole"
  }
  ]
}
```

### 主机拒绝列表

定义 OpenSearch 节点不应发起请求的 IP 范围或主机名。

## 电子邮件作为渠道类型

要使用电子邮件发送或接收通知，请选择 **电子邮件** 作为渠道类型。接下来，选择至少一个发件人和默认收件人。要一次向多人发送通知，请指定多个电子邮件地址或选择收件人组。如果通知插件当前没有必要的发件人或组，你可以通过首先选择 **SMTP 发件人**，然后选择 **创建 SMTP 发件人** 或 **创建收件人组** 来添加它们。选择 **SES 发件人** 以使用 Amazon Simple Email Service（Amazon SES）。

### 创建电子邮件发件人

1. 指定与发件人关联的唯一名称。
2. 输入电子邮件地址，如适用，还包括其主机（例如，smtp.gmail.com）和端口。如果你使用 Amazon SES，请输入要从中发送通知的 AWS 账户的 IAM 角色 Amazon 资源名称（ARN）以及 AWS 区域。
3. 选择加密方法。大多数电子邮件提供商需要安全套接字层（SSL）或传输层安全（TLS），这需要在 OpenSearch 密钥库中有用户名和密码。请参阅[验证发件人账户](#验证发件人账户)了解更多信息。选择加密方法仅在你创建 SMTP 发件人时适用。
4. 选择 **创建** 以保存配置并创建发件人。你可以在将凭据添加到 OpenSearch 密钥库之前创建发件人；但是，在渠道配置中使用发件人之前，你必须[验证每个发件人账户](#验证发件人账户)。

### 创建电子邮件收件人组

1. 选择 **创建收件人组** 后，输入与电子邮件组关联的唯一名称和可选描述。
2. 选择或输入要添加到收件人组的电子邮件地址。
3. 选择 **创建**。

### 验证发件人账户

如果你的电子邮件提供商需要 SSL 或 TLS，你必须在发送电子邮件之前验证每个发件人账户。使用命令行界面（CLI）在 OpenSearch 密钥库中输入发件人账户凭据。运行以下命令（在你的 OpenSearch 目录中）以输入用户名和密码。&lt;sender_name&gt; 是你之前为 **发件人** 输入的名称。

```json
/usr/share/opensearch/bin/opensearch-keystore add opensearch.notifications.core.email.<sender_name>.username
/usr/share/opensearch/bin/opensearch-keystore add opensearch.notifications.core.email.<sender_name>.password
```

要更改或更新凭据（在你将它们添加到每个节点的密钥库之后），调用 reload API 以自动更新这些凭据而无需重启 OpenSearch。

```json
POST _nodes/reload_secure_settings
{
  "secure_settings_password": "1234"
}
```
