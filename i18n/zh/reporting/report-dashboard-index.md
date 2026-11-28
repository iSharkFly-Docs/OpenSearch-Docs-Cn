---
layout: default
title: 使用 OpenSearch Dashboards 生成报告
nav_order: 5
redirect_from:
  - /dashboards/reporting/
---


# 使用 OpenSearch Dashboards 生成报告

你可以使用 OpenSearch Dashboards 创建 PNG、PDF 和 CSV 报告。要创建报告，你必须拥有正确的权限。有关预定义角色及其授予的权限的摘要，请参阅[安全插件]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。

CSV 报告有不可配置的 10,000 行限制。它们没有明确的大小限制（例如 MB），但极大的文档可能会导致报告生成失败，并出现 V8 JavaScript 引擎的内存不足错误。
{: .tip }

## 生成报告

要从界面生成报告：

1. 从导航面板中，选择 **Reporting**。
2. 对于仪表板、可视化或笔记本，选择 **Download PDF** 或 **Download PNG**。如果你从 Discover 页面创建报告，请选择 **Generate CSV**。

报告在后台异步生成，可能需要几分钟，具体取决于报告的大小。当你的报告准备好下载时，会出现通知。
{: .note}

3. 要创建基于计划的报告，选择 **Create report definition**。然后继续[使用定义创建报告](#使用定义创建报告)。此选项根据你正在查看的可视化、仪表板或数据为你预填充许多字段。


## 使用定义创建报告

定义让你可以按定期计划生成报告。

1. 从导航面板中，选择 **Reporting**。
1. 选择 **Create**。
1. 在 **Report settings** 下，输入报告的名称和可选描述。
1. 选择 **Report source**（即生成报告的页面）。你可以从 **Dashboard**、**Visualize**、**Discover**（保存的搜索）或 **Notebooks** 页面生成报告。
1. 选择你的仪表板、可视化、保存的搜索或笔记本。然后为报告选择时间范围。
1. 为报告选择适当的文件格式。
1. （可选）为报告添加页眉或页脚。页眉和页脚仅适用于仪表板、可视化和笔记本报告。
1. 在 **Report trigger** 下，选择 **On demand** 或 **Schedule**。

   对于计划报告，选择 **Recurring** 或 **Cron based**。你可以每天或按其他时间间隔接收报告，Cron 表达式为你提供更大的灵活性。有关更多信息，请参阅 [Cron 表达式参考]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/cron/)。

2. 选择 **Create**。

## 故障排除

你可以使用以下主题来排除和解决报告问题。

### Chromium 无法在 OpenSearch Dashboards 中启动

在为仪表板或可视化创建报告时，你可能会看到以下错误：

![OpenSearch Dashboards 报告弹出错误消息]({{site.url}}{{site.baseurl}}/images/reporting-error.png)

此问题可能由两个原因造成：

- 你没有与运行 OpenSearch Dashboards 的操作系统匹配的正确版本的 `headless-chrome`。下载[正确版本](https://github.com/opensearch-project/reporting/releases/tag/chromium-1.12.0.0)。

- 你缺少其他依赖项。从[其他库](https://github.com/opensearch-project/dashboards-reports/blob/1.x/dashboards-reports/rendering-engine/headless-chrome/README.md#additional-libaries)部分为你的操作系统安装所需的依赖项。

### 报告中字符无法加载

你可能会遇到这样的问题：UTF-8 编码的字符在浏览器中看起来没问题，但它们不会在生成的报告中加载，因为你缺少所需的字体依赖项。安装[字体依赖项](https://github.com/opensearch-project/dashboards-reports#missing-font-dependencies)，然后再次生成报告。
