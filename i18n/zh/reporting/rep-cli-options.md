---
layout: default
title: Reporting CLI 选项
nav_order: 30
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-options/
---

# Reporting CLI 选项

你可以使用以下任何参数与 `opensearch-reporting-cli` 工具一起使用。

| 参数      | 描述       | 可接受的值和用法 | 环境变量
:--------------------- | :--- | :--- |
`-u`, `--url` | 可视化的 URL。 | 从 OpenSearch Dashboards > Visualize > Share > Permalinks > Copy link 获取。 | OPENSEARCH_URL
`-a`, `--auth` | 报告的身份验证类型。 | 你可以指定 Basic `basic`、Cognito `cognito`、SAML `saml` 或 No Auth `none`。如果未指定值，Reporting CLI 工具默认为无身份验证，类型 `none`。Basic、Cognito 和 SAML 需要使用 `-c` 标志提供凭据。 | N/A
`-c`, `--credentials` | OpenSearch 登录凭据。 | 输入用冒号分隔的用户名和密码。例如，username:password。Basic、Cognito 和 SAML 身份验证类型需要此参数。 | OPENSEARCH_USERNAME 和 OPENSEARCH_PASSWORD
`-t`, `--tenant` | OpenSearch Dashboards 中的租户。 | 默认租户是 private。| N/A
`-f`, `--format` | 报告的文件格式。 | 可以是 `pdf`、`png` 或 `csv`。默认是 `pdf`。| N/A
`-w`, `--width` | 报告的窗口宽度（以像素为单位）。 | 默认是 `1680`。| N/A
`-l`, `--height` | 报告的最小窗口高度（以像素为单位）。 | 默认是 `600`。 | N/A
`-n`, `--filename` | 报告的文件名。 | 默认是 `reporting`。 | opensearch-report-YYY-MM-DDTHH-mm-ss.sssZ
`-e`, `--transport` | 发送电子邮件的传输机制。 | 对于 Amazon SES，指定 `ses`。Amazon SES 需要在你的系统上配置 AWS 以存储凭据。对于 SMTP，使用 `smtp` 并同时使用 `--smtpusername` 和 `--smtppassword` 指定登录凭据。 | OPENSEARCH_TRANSPORT
`-s`, `--from` | 发件人的电子邮件地址。 | 例如，`user@amazon.com`。 | OPENSEARCH_FROM
`-r`, `--to` | 收件人的电子邮件地址。 | 例如，`user@amazon.com`。 | OPENSEARCH_TO
`--smtphost` | SMTP 服务器的主机名。 | 例如，`SMTP_HOST`。 | OPENSEARCH_SMTP_HOST
`--smtpport` | SMTP 连接的端口。 | 例如，`SMTP_PORT`。 | OPENSEARCH_SMTP_PORT
`--smtpsecure` | 指定连接到服务器时使用 TLS。 | 例如，`SMTP_SECURE`。 | OPENSEARCH_SMTP_SECURE
`--smtpusername` | SMTP 用户名。| 例如，`SMTP_USERNAME`。 | OPENSEARCH_SMTP_USERNAME
`--smtppassword` | SMTP 密码。| 例如，`SMTP_PASSWORD`。 | OPENSEARCH_SMTP_PASSWORD
`--subject` | 用引号括起来的电子邮件主题文本。 | 可以是任何字符串。默认是 "This is an email containing your dashboard report"。 | OPENSEARCH_EMAIL_SUBJECT
`--note` | 电子邮件正文，可以是字符串或文本文件的路径。 | 默认注释是 "Hi,\\nHere is the latest report!" | OPENSEARCH_EMAIL_NOTE
`-h`, `--help` | 指定从命令行显示可选参数列表。 | N/A

## 获取帮助

要获取所有可用 CLI 参数的列表，请运行以下命令：

``` 
$ opensearch-reporting-cli -h
```
