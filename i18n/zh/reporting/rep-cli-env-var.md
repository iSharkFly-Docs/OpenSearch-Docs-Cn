---
layout: default
title: 在 Reporting CLI 中使用环境变量
nav_order: 35
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-env-var/
---

# 在 Reporting CLI 中使用环境变量

你可以将值保存为环境变量，而不是在命令行中显式提供值。Reporting CLI 从项目内当前目录读取环境变量。

要在 Linux 中设置环境变量，请使用以下命令：

```
export NAME=VALUE
```

每行应使用 `NAME=VALUE` 格式。
每行以井号（#）开头的被视为注释。
引号（"）不会得到任何特殊处理。

命令行参数的值优先级高于环境文件。例如，如果你在 *.env* 文件中将文件名添加为 *test*，同时添加 `--filename report` 命令选项，生成的报告名称将为 *report*。
{: .note }

#### 示例：使用设置的环境变量请求 PNG 报告

以下命令请求 PNG 格式的基本身份验证报告：

```
opensearch-reporting-cli --url https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d --format png --auth basic --credentials admin:<custom-admin-password>
```

成功后，报告将下载到当前目录。

## 使用 Amazon SES 请求带有报告附件的电子邮件

要使用 Amazon SES 作为电子邮件传输机制，需要满足以下先决条件：

- 发件人的电子邮件地址必须经过 [Amazon SES](https://aws.amazon.com/ses/) 验证。需要 [AWS Command Line Interface（AWS CLI）](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)与 Amazon SES 交互。要配置 AWS CLI 使用的基本设置，请参阅 AWS Command Line Interface 用户指南中的[使用 `aws configure` 进行快速配置](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config)。
- Amazon SES 传输需要 `ses:SendRawEmail` 角色：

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

以下命令请求带有报告附件的电子邮件：

```
opensearch-reporting-cli --url https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d --transport ses --from <sender_email_id> --to <recipient_email_id>
```

以下命令对所有其他选项使用默认值。你也可以在 .env 文件中设置 `OPENSEARCH_FROM`、`OPENSEARCH_TO` 和 `OPENSEARCH_TRANSPORT`，然后使用以下命令：

```
opensearch-reporting-cli --url https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d
```

要修改电子邮件正文，你可以编辑 *index.hbs* 文件。

#### 示例：使用 SMTP 将报告发送到电子邮件地址

要使用 SMTP 传输将报告发送到电子邮件地址，你需要在 .env 文件中设置选项 `OPENSEARCH_SMTP_HOST`、`OPENSEARCH_SMTP_PORT`、`OPENSEARCH_SMTP_USER`、`OPENSEARCH_SMTP_PASSWORD` 和 `OPENSEARCH_SMTP_SECURE`。

在 .env 文件中设置传输选项后，你可以使用以下命令发送电子邮件：

```
opensearch-reporting-cli --url https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d --transport smtp --from <sender_email_id> --to <recipient_email_id>
```

你可以选择使用 *.env* 文件或任意组合的命令行参数值来设置选项。确保指定所有必需的值以避免错误。

要修改电子邮件正文，你可以编辑 *index.hbs* 文件。

## 限制

以下限制适用于 Reporting CLI 中环境变量的使用：

- 支持的平台是 Windows x86、Windows x64、Mac Intel、Mac ARM、Linux x86 和 Linux x64。
  
  对于任何其他平台，用户可以利用 *CHROMIUM_PATH* 环境变量来使用自定义 Chromium。

- 如果 URL 包含感叹号（!），则需要临时禁用历史扩展。根据你使用的 shell，可以使用以下命令之一禁用历史扩展：

  * 对于 bash，使用 `set +H`。
  * 对于 zsh，使用 `setopt nobanghist`。

  或者，你可以使用以下格式将 URL 值添加为环境变量：`URL="<url-with-!>"`。

- 所有命令选项只接受小写字母。

## 故障排除

要解决 **MessageRejected: Email address is not verified**，请参阅 AWS 知识中心中的[为什么我从 Amazon SES 收到带有消息 "Email address is not verified" 的 400 "message rejected" 错误？](https://repost.aws/knowledge-center/ses-554-400-message-rejected-error)。
