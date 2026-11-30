---
layout: default
title: 使用 CLI 进行报告
nav_order: 20
parent: 报告
has_children: true
redirect_from:
  - /reporting/rep-cli-index/
  - /dashboards/reporting-cli/rep-cli-index/
---

# 使用 CLI 进行报告

使用报告 CLI 从脚本或调度程序生成报告，而无需在浏览器中打开 OpenSearch Dashboards。报告 CLI 在无头 Chromium 浏览器中打开仪表板、可视化、笔记本或保存的搜索的 URL，捕获页面，然后将报告保存到当前目录或使用 Amazon Simple Email Service (Amazon SES) 或 SMTP 作为电子邮件附件发送。

报告 CLI 从正在运行的 OpenSearch Dashboards 实例加载页面，因此该实例必须可从运行报告 CLI 的机器访问。

报告 CLI 支持以下报告格式:

- 仪表板、可视化和笔记本的 PDF 和 PNG 报告。这些报告不需要报告插件。
- 保存的搜索的 CSV 报告。报告 CLI 使用**发现**中的**报告**菜单生成 CSV 报告，因此 CSV 报告需要在 OpenSearch Dashboards 中安装报告插件。

要连接到 OpenSearch Dashboards，报告 CLI 支持以下身份验证类型:

- 基本 HTTP 身份验证: 指定 `-a basic` 并提供凭据。
- Amazon Cognito 身份验证: 指定 `-a cognito` 并提供凭据。要了解有关 Amazon Cognito 的更多信息，请参阅[什么是 Amazon Cognito?](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)。
- 使用 Okta 作为身份提供者的 SAML 身份验证: 指定 `-a saml` 并提供凭据。
- 无身份验证: 省略 `-a` 选项。

要开始使用，请参阅[下载并安装报告 CLI 工具]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-install/)。
