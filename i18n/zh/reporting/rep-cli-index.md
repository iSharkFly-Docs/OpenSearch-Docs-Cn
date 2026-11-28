---
layout: default
title: 使用 CLI 生成报告
nav_order: 10
has_children: true
redirect_from:
  - /dashboards/reporting-cli/rep-cli-index/
---

# 使用 CLI 生成报告

你可以使用 Reporting CLI 以编程方式创建 PDF 或 PNG 格式的仪表板报告，而无需使用 OpenSearch Dashboards 或 Reporting 插件。这允许你在电子邮件工作流程中自动创建报告。

如果你想下载 CSV 文件，需要安装 Reporting 插件。
{: .note }

对于任何仪表板视图，你可以请求 PNG 或 PDF 格式的报告发送到电子邮件地址。这对于使用电子邮件别名向多个电子邮件收件人发送报告很有用。唯一支持创建 CSV 报告的仪表板应用程序是 **Discover**。

使用 Reporting CLI，你可以在命令行中指定报告的选项。默认情况下，报告作为 PDF 附件发送到电子邮件地址。你还可以使用 `--formats` 参数请求 PNG 图像或 CSV 文件。

你可以将报告下载到运行 Reporting CLI 的目录中，或者通过为电子邮件传输选项指定 Amazon Simple Email Service（Amazon SES）或 SMTP 来通过电子邮件发送报告。

你可以使用以下任何身份验证类型连接到 OpenSearch：

- **Basic** – 基本 HTTP 身份验证。使用 `-a basic`。
- **Cognito** – 通过 Amazon Cognito 进行身份验证。使用 `-a cognito`。
- **SAML** – 身份提供者和服务提供者之间的身份验证。使用 `-a saml`。Okta 提供 SAML 第三方身份验证。
- **No auth** – 无身份验证。使用 `-a none`。如果未指定 `-a` 标志，身份验证默认为无身份验证。

要了解更多关于 Amazon Cognito 的信息，请参阅[什么是 Amazon Cognito？](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)。
