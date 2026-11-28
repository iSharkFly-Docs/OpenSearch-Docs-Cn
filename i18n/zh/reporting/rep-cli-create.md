---
layout: default
title: 创建并请求可视化报告
nav_order: 15
parent: 使用 CLI 生成报告
grand_parent: 报告
redirect_from:
  - /dashboards/reporting-cli/rep-cli-create/
---

# 创建并请求可视化报告

首先，你需要获取要下载为图像文件或 PDF 的可视化的 URL。

要生成可视化报告，你需要指定 Dashboards URL。

打开要生成报告的可视化，然后选择 **Share > Permalinks > Generate link as Shapshot > Short URL > Copy link**，如下图所示。

![复制链接]({{site.url}}{{site.baseurl}}/images/dashboards/dash-url.png)

在 CLI 中请求报告时，你需要使用 `-u` 参数添加 URL。

#### 示例：请求 PNG 文件

以下命令请求 PNG 格式的报告，使用基本身份验证并通过 Amazon SES 将报告发送到电子邮件地址：

```
opensearch-reporting-cli -u https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d -a basic -c admin:Test@1234 -e ses -s <email address>  -r <email address> -f png
```

#### 示例：请求 PDF 文件

以下命令请求 PDF 文件并指定收件人的电子邮件地址：

```
opensearch-reporting-cli -u https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d -a basic -c admin:Test@1234 -e ses -s <email address> -r <email address> -f pdf
```

成功后，文件将发送到指定的电子邮件地址。下图显示了一个 PDF 报告示例。

![PDF 示例]({{site.url}}{{site.baseurl}}/images/dashboards/cli-pdf-report.png)

#### 示例：请求 CSV 文件

以下命令生成包含 CSV 格式所有表格内容的报告，并使用 Amazon SES 传输将报告发送到电子邮件地址：

```
opensearch-reporting-cli -u https://localhost:5601/app/dashboards#/view/7adfa750-4c81-11e8-b3d7-01146121b73d -f csv -a basic -c admin:Test@1234 -e ses -s <email address> -r <email address>
```

成功后，电子邮件将发送到指定的电子邮件地址，并附带 CSV 文件。
