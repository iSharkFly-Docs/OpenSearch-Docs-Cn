---
layout: default
title: 报告 CLI 选项
nav_order: 30
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-options/
  - /dashboards/reporting-cli/rep-cli-options/
---

# 报告 CLI 选项

`opensearch-reporting-cli` 工具支持以下选项。选项值区分大小写，必须为小写。命令行上提供的选项优先于环境变量。有关更多信息，请参阅[在报告 CLI 中使用环境变量]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-env-var/)。

| 选项 | 描述 | 环境变量 |
| :--- | :--- | :--- |
| `-u`, `--url` | 仪表板、可视化、笔记本或保存的搜索的 OpenSearch Dashboards URL。要获取 URL，请选择**共享** > **永久链接** > **复制链接**。必需。| `OPENSEARCH_URL` |
| `-a`, `--auth` | 身份验证类型。有效值为 `basic`、`cognito` 和 `saml`。需要凭据。要在没有身份验证的情况下连接，请省略此选项。| N/A |
| `-c`, `--credentials` | OpenSearch Dashboards 登录凭据，格式为 `<username>:<password>`。| `OPENSEARCH_USERNAME` 和 `OPENSEARCH_PASSWORD` |
| `-t`, `--tenant` | 启用多租户时登录后选择的租户。有效值为 `private`、`global` 或自定义租户的名称。URL 中指定的租户优先于此选项。默认为 `private`。| N/A |
| `--multitenancy` | 登录后是否选择租户。有效值为 `true` 和 `false`。默认为 `true`。| N/A |
| `-f`, `--format` | 报告的文件格式。有效值为 `pdf`、`png` 和 `csv`。`csv` 格式仅支持保存的搜索。默认为 `pdf`。| N/A |
| `-w`, `--width` | 浏览器窗口宽度，以像素为单位。默认为 `1680`。| N/A |
| `-l`, `--height` | 浏览器窗口最小高度，以像素为单位。默认为 `600`。| N/A |
| `-n`, `--filename` | 报告的文件名，不带扩展名。默认为 `opensearch-report-<timestamp>`。| `OPENSEARCH_FILENAME` |
| `-e`, `--transport` | 电子邮件传输。有效值为 `ses` (Amazon SES) 和 `smtp`。如果未指定，报告不会通过电子邮件发送。| `OPENSEARCH_TRANSPORT` |
| `-s`, `--from` | 发件人电子邮件地址。| `OPENSEARCH_FROM` |
| `-r`, `--to` | 收件人电子邮件地址。要指定多个收件人，请用逗号分隔地址。| `OPENSEARCH_TO` |
| `--smtphost` | SMTP 服务器的主机名。| `OPENSEARCH_SMTP_HOST` |
| `--smtpport` | SMTP 服务器的端口。| `OPENSEARCH_SMTP_PORT` |
| `--smtpsecure` | 指定 `true` 以在连接到 SMTP 服务器时使用 TLS。任何值都会启用 TLS，包括 `false`，因此要在没有 TLS 的情况下连接，请省略此选项。| `OPENSEARCH_SMTP_SECURE` |
| `--smtpusername` | SMTP 用户名。| `OPENSEARCH_SMTP_USERNAME` |
| `--smtppassword` | SMTP 密码。| `OPENSEARCH_SMTP_PASSWORD` |
| `--selfsignedcerts` | 是否接受来自 SMTP 服务器的自签名证书。有效值为 `true` 和 `false`。默认为 `false`。| N/A |
| `--subject` | 电子邮件主题。默认为 `This is an email containing your opensearch dashboard report`。| `OPENSEARCH_EMAIL_SUBJECT` |
| `--note` | 电子邮件正文，可以是字符串或文本文件的路径。默认为 `Hi,\nHere is the latest report!`。| `OPENSEARCH_EMAIL_NOTE` |
| `--timeout` | 等待页面加载的最长时间，以毫秒为单位。默认为 `300000` (5 分钟)。| `OPENSEARCH_TIMEOUT` |
| `-h`, `--help` | 显示选项列表。| N/A |

## 获取帮助

要获取所有可用选项的列表，请运行以下命令:

```bash
opensearch-reporting-cli -h
```
{% include copy.html %}
