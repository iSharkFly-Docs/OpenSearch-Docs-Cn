---
layout: default
title: 创建和请求可视化报告
nav_order: 15
parent: 使用 CLI 进行报告
grand_parent: 报告
redirect_from:
  - /reporting/rep-cli-create/
  - /dashboards/reporting-cli/rep-cli-create/
---

# 创建和请求可视化报告

要生成报告，请向报告 CLI 提供要捕获的仪表板、可视化、笔记本或保存的搜索的 OpenSearch Dashboards URL。

## 获取 URL

要获取 URL，请执行以下步骤:

1. 在 OpenSearch Dashboards 中，打开仪表板、可视化、笔记本或保存的搜索。
1. 在顶部菜单中，选择**共享** > **永久链接**。
1. 在**生成链接为**中，选择**保存的对象**。
1. 选择**复制链接**。

   ![复制链接]({{site.url}}{{site.baseurl}}/images/dashboards/dash-url.png)

**保存的对象**链接是百分比编码的，包含页面的时间范围。**快照**链接还包含当前过滤器和查询，但它可能包含 shell 解释的字符，如 `'` 和 `!`。当您将其传递给 `-u` 选项时，请用单引号将 URL 括起来。要使用包含单引号的快照链接，请将 URL 保存在 `.env` 文件的 `OPENSEARCH_URL` 变量中。有关更多信息，请参阅[在报告 CLI 中使用环境变量]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-env-var/)。

不要使用**短 URL**选项生成的链接。报告 CLI 使用 URL 路径确定报告源，因此对于短 URL，报告包括 OpenSearch Dashboards 标题和按钮。
{: .note}

如果 URL 不包含时间范围，报告使用 OpenSearch Dashboards 的默认时间范围。

## 示例: 下载 PDF 报告

以下命令将仪表板的 PDF 报告下载到当前目录:

```bash
opensearch-reporting-cli -u '<dashboards-url>'
```
{% include copy.html %}

PDF 是默认格式。如果您不指定文件名，报告将保存为 `opensearch-report-<timestamp>.pdf`。下图显示了 PDF 报告示例。

![PDF 示例]({{site.url}}{{site.baseurl}}/images/dashboards/cli-pdf-report.png)

## 示例: 下载长仪表板的 PNG 报告

OpenSearch Dashboards 仅在仪表板面板在浏览器窗口中可见时才加载它们。默认情况下，窗口高度为 600 像素，因此长仪表板下部的面板在报告中可能显示为空。要捕获所有面板，请将 `-l` 选项设置为适合整个仪表板的高度:

```bash
opensearch-reporting-cli -u '<dashboards-url>' -f png -l 2200 -n web-traffic
```
{% include copy.html %}

报告保存为 `web-traffic.png`。如果当前目录中已存在同名文件，报告 CLI 不会覆盖它，命令将失败。

## 示例: 下载保存的搜索的 CSV 报告

CSV 报告仅支持保存的搜索。要下载 CSV 报告，请提供保存的搜索的 URL 并将窗口宽度设置为 `800`:

```bash
opensearch-reporting-cli -u '<saved-search-url>' -f csv -w 800 -n orders
```
{% include copy.html %}

报告 CLI 通过在**发现**中选择**报告** > **生成 CSV** 来生成 CSV 报告。当页面加载后窗口被调整为任何其他宽度时，**报告**菜单不会显示，命令将失败并显示错误 `No element found for selector: button[id="downloadReport"]`。
{: .note}

## 示例: 使用基本身份验证请求报告

如果启用了安全插件，请提供身份验证类型和凭据。以下命令使用基本身份验证请求 PDF 报告:

```bash
opensearch-reporting-cli -u '<dashboards-url>' -a basic -c '<username>:<password>'
```
{% include copy.html %}

为避免在命令行上传递密码，请设置 `OPENSEARCH_USERNAME` 和 `OPENSEARCH_PASSWORD` 环境变量而不是 `-c` 选项。

## 示例: 使用 SMTP 通过电子邮件发送报告

以下命令生成 PDF 报告并使用 SMTP 服务器将其作为附件发送到指定收件人:

```bash
opensearch-reporting-cli -u '<dashboards-url>' -e smtp --smtphost <smtp-host> --smtpport <smtp-port> --smtpusername <smtp-username> --smtppassword <smtp-password> -s <sender-email> -r <recipient-email>
```
{% include copy.html %}

电子邮件包含页面的图像、OpenSearch Dashboards 中页面的链接以及报告作为附件。报告也保存到当前目录。要将电子邮件发送给多个收件人，请用逗号分隔地址。要更改电子邮件主题和正文，请使用 `--subject` 和 `--note` 选项。`--note` 选项接受字符串或文本文件的路径。

## 示例: 使用 Amazon SES 通过电子邮件发送报告

以下命令生成 PNG 报告并使用 Amazon SES 发送:

```bash
opensearch-reporting-cli -u '<dashboards-url>' -f png -e ses -s <sender-email> -r <recipient-email>
```
{% include copy.html %}

Amazon SES 需要 AWS 凭据和经过验证的发件人地址。有关更多信息，请参阅[使用 Amazon SES 请求带有报告附件的电子邮件]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-env-var/#using-amazon-ses-to-request-an-email-with-a-report-attachment)。

有关所有可用选项，请参阅[报告 CLI 选项]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-options/)。
