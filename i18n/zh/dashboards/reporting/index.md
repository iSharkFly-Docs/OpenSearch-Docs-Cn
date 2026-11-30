---
layout: default
title: 报告
nav_order: 75
has_children: true
has_toc: false
redirect_from:
  - /dashboards/reporting/
  - /reporting/
  - /reporting/index/
---

# 报告

使用报告功能从仪表板、可视化、保存的搜索和笔记本生成 PDF、PNG、CSV 和 XLSX 报告，可以按需生成或按计划生成。OpenSearch Dashboards 渲染每个报告，因此即使您使用 API 或 CLI 生成报告，报告功能也需要一个正在运行的 OpenSearch Dashboards 实例。

要下载搜索结果或保存的对象而不创建报告，请参阅[导出数据]({{site.url}}{{site.baseurl}}/dashboards/exporting-data/)。

## 报告定义和报告

报告使用两个概念:

- **报告定义**是一个保存的配置，指定要捕获的仪表板、可视化、保存的搜索或笔记本、文件格式、时间范围和可选计划。您可以重用报告定义按需或按重复计划生成报告。
- **报告**是从报告定义或一次性下载生成的文件。

删除报告定义不会删除从中生成的报告。

## 报告源和文件格式

可用的文件格式取决于报告源。仪表板、可视化和笔记本被捕获为渲染图像。保存的搜索被导出为查询返回的行。

| 报告源 | 文件格式 |
| :--- | :--- |
| 仪表板 | PDF, PNG |
| 可视化 | PDF, PNG |
| 笔记本 | PDF, PNG |
| 保存的搜索 | CSV, XLSX |

要下载可视化背后的数据，请参阅[导出可视化数据]({{site.url}}{{site.baseurl}}/dashboards/exporting-data/#exporting-visualization-data)。

默认情况下，CSV 和 XLSX 报告最多包含 10,000 行。要更改此限制，请在创建报告定义时设置记录限制。报告没有明确的大小限制，但极大的文档可能会导致 V8 JavaScript 引擎出现内存不足错误而导致报告生成失败。
{: .tip }

## 选择方法

下表列出了生成报告的方法。

| 方法 | 用途 | 需要报告插件 |
| :--- | :--- | :--- |
| [OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-dashboard-index/) | 从您正在查看的页面生成报告，以及创建和管理报告定义。| 是 |
| [报告 CLI]({{site.url}}{{site.baseurl}}/dashboards/reporting/rep-cli-index/) | 从脚本、cron 作业或 AWS Lambda 函数生成报告，并使用 Amazon SES 或 SMTP 通过电子邮件发送。| 仅用于 CSV 报告 |
| [报告 API]({{site.url}}{{site.baseurl}}/dashboards/reporting/api/) | 以编程方式创建报告定义并生成报告。| 是 |

## 访问控制

要创建报告，您必须具有正确的权限。有关预定义角色及其授予权限的摘要，请参阅[预定义角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#predefined-roles)。

当为报告启用资源共享时，报告定义和报告的所有者以及具有共享权限的用户可以向特定用户、角色和后端角色授予访问权限。有关更多信息，请参阅[报告定义访问控制]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-definition-access-control/)和[报告实例访问控制]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-instance-access-control/)。
