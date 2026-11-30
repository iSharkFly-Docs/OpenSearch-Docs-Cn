---
layout: default
title: 在报告 CLI 中使用环境变量
nav_order: 35
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-env-var/
  - /dashboards/reporting-cli/rep-cli-env-var/
---

# 在报告 CLI 中使用环境变量

您可以将值设置为环境变量，而不是在命令行上提供。有关具有对应环境变量的选项列表，请参阅[报告 CLI 选项]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-options/)。

通过以下方式之一设置环境变量:

- 在 shell 中导出它们，例如 `export OPENSEARCH_FROM=reports@example.com`。
- 将它们保存在您运行报告 CLI 的目录中名为 `.env` 的文件中。报告 CLI 仅从当前目录读取 `.env` 文件。

在 `.env` 文件中，使用 `NAME=VALUE` 格式，每行一个变量。以 `#` 开头的行是注释。要在值中包含 `#`、`'` 或 `!` 等字符，请用双引号将值括起来。引号不包含在值中。

当在多个地方设置相同的值时，报告 CLI 使用以下优先级顺序:

1. 命令行选项
1. 在 shell 中导出的环境变量
1. `.env` 文件中的变量

例如，如果 `.env` 文件设置 `OPENSEARCH_FILENAME=test` 而您使用 `--filename report` 选项运行命令，报告将保存为 `report.pdf`。

## 示例: 使用 .env 文件请求报告

以下 `.env` 文件指定 URL、报告文件名和凭据:

```
OPENSEARCH_URL="<dashboards-url>"
OPENSEARCH_FILENAME=daily-traffic
OPENSEARCH_USERNAME=<username>
OPENSEARCH_PASSWORD=<password>
```

要使用 `.env` 文件中的值请求 PNG 报告，请从包含该文件的目录运行以下命令:

```bash
opensearch-reporting-cli --format png --auth basic
```
{% include copy.html %}

报告保存到当前目录为 `daily-traffic.png`。

## 使用 SMTP 通过电子邮件发送报告

要使用 SMTP 通过电子邮件发送报告，请在 `.env` 文件中设置以下变量:

```
OPENSEARCH_TRANSPORT=smtp
OPENSEARCH_SMTP_HOST=<smtp-host>
OPENSEARCH_SMTP_PORT=<smtp-port>
OPENSEARCH_SMTP_SECURE=true
OPENSEARCH_SMTP_USERNAME=<smtp-username>
OPENSEARCH_SMTP_PASSWORD=<smtp-password>
OPENSEARCH_FROM=<sender-email>
OPENSEARCH_TO=<recipient-email>
```

然后运行以下命令:

```bash
opensearch-reporting-cli --url '<dashboards-url>'
```
{% include copy.html %}

如果您的 SMTP 服务器不需要身份验证，请省略 `OPENSEARCH_SMTP_USERNAME` 和 `OPENSEARCH_SMTP_PASSWORD`。

## 使用 Amazon SES 请求带有报告附件的电子邮件

要使用 Amazon SES 作为电子邮件传输，适用以下前提条件:

- 发件人的电子邮件地址必须经过 [Amazon SES](https://aws.amazon.com/ses/) 验证。
- 报告 CLI 从您的 AWS 配置中读取 AWS 凭据和 AWS 区域。要使用 [AWS 命令行界面 (AWS CLI)](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) 配置它们，请参阅 AWS 命令行界面用户指南中的[使用 `aws configure` 进行快速配置](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config)。
- AWS 凭据必须授予 `ses:SendRawEmail` 权限:

  ```json
  {
    "Statement": [
      {
        "Effect": "Allow",
        "Action": "ses:SendRawEmail",
        "Resource": "*"
      }
    ]
  }
  ```

以下命令请求带有报告附件的电子邮件:

```bash
opensearch-reporting-cli --url '<dashboards-url>' --transport ses --from <sender-email> --to <recipient-email>
```
{% include copy.html %}

或者，在 `.env` 文件中设置 `OPENSEARCH_TRANSPORT`、`OPENSEARCH_FROM` 和 `OPENSEARCH_TO`，然后仅提供 URL:

```bash
opensearch-reporting-cli --url '<dashboards-url>'
```
{% include copy.html %}

## 自定义电子邮件

要更改电子邮件主题和正文，请使用 `--subject` 和 `--note` 选项或 `OPENSEARCH_EMAIL_SUBJECT` 和 `OPENSEARCH_EMAIL_NOTE` 变量。要更改电子邮件布局，请在报告 CLI 安装目录中编辑 `src/views/index.hbs` 模板。

## 故障排除

要解决 **MessageRejected: Email address is not verified**，请参阅 AWS 知识中心中的[为什么我从 Amazon SES 收到 400 "message rejected" 错误，消息为 "Email address is not verified"?](https://repost.aws/knowledge-center/ses-554-400-message-rejected-error)
