---
layout: default
title: 使用 OpenSearch Dashboards 进行报告
nav_order: 10
parent: 报告
redirect_from:
  - /reporting/report-dashboard-index/
---

# 使用 OpenSearch Dashboards 进行报告

使用 OpenSearch Dashboards 从您正在查看的页面生成报告，以及创建、管理和删除报告定义。有关报告定义、每种报告源可用的文件格式以及所需权限的信息，请参阅[报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/)。要以编程方式执行这些操作，请参阅[报告 API]({{site.url}}{{site.baseurl}}/dashboards/reporting/api/)。

## 生成报告

要从界面生成报告，请执行以下步骤:

1. 打开要报告的仪表板、可视化、笔记本或保存的搜索。
1. 在顶部菜单中，选择**报告**。
1. 选择格式:
   - 对于仪表板、可视化和笔记本，选择**下载 PDF** 或**下载 PNG**。
   - 对于**发现**中的保存的搜索，选择**生成 CSV** 或**生成 XLSX**。

   报告在后台异步生成，可能需要几分钟，具体取决于报告的大小。当您的报告准备就绪时会出现通知，文件将被下载。

要按计划生成报告，请在**报告**菜单中选择**创建报告定义**，然后继续[使用定义创建报告](#使用定义创建报告)。此选项会根据您正在查看的页面填充许多字段。

要查看您生成的报告，请在**报告**菜单中选择**查看报告**。

## 使用定义创建报告

定义允许您按定期计划生成报告。

1. 在顶部菜单中，转到 **OpenSearch 插件** > **报告**。
1. 在**报告定义**部分，选择**创建**。
1. 在**报告设置**中，输入报告的名称和可选描述。
1. 选择**报告源**: **仪表板**、**可视化**、**保存的搜索**或**笔记本**。
1. 选择您的仪表板、可视化、保存的搜索或笔记本。然后为报告选择时间范围。
1. 为报告选择文件格式。对于保存的搜索，您还可以设置**记录限制**。
1. (可选) 向报告添加页眉或页脚。页眉和页脚仅适用于仪表板、可视化和笔记本报告。
1. 在**报告触发器**中，选择**按需**或**计划**。

   对于计划报告，选择**重复**或**基于 Cron**。重复报告每天或按指定间隔运行。Cron 表达式为您提供更大的灵活性。有关更多信息，请参阅 [Cron 表达式]({{site.url}}{{site.baseurl}}/api-reference/cron-expressions/)。

1. 选择**创建**。

## 删除报告定义

您可以从 OpenSearch Dashboards 或使用 API 删除报告定义。删除报告定义不会删除之前生成的报告。

无法单独删除生成的报告。
{: .note}

### 从 OpenSearch Dashboards 删除

要删除报告定义，请执行以下步骤:

1. 在顶部菜单中，转到 **OpenSearch 插件** > **报告**。
1. 在**报告定义**部分，选择要删除的报告定义的名称。
1. 在报告定义详细信息页面上，选择**删除**。
1. 在确认对话框中，选择**删除**。

### 使用 API 删除

要删除报告定义，请发送以下请求:

```json
DELETE _plugins/_reports/definition/{report_definition_id}
```
{% include copy-curl.html %}

要查找报告定义 ID，请列出所有定义:

```json
GET _plugins/_reports/definitions
```
{% include copy-curl.html %}

有关完整的报告端点集，请参阅[报告 API]({{site.url}}{{site.baseurl}}/dashboards/reporting/api/)。

## 故障排除

您可以使用以下主题排除和解决报告问题。

### Chromium 无法与 OpenSearch Dashboards 一起启动

在为仪表板或可视化创建报告时，您可能会看到以下错误:

![OpenSearch Dashboards 报告弹出错误消息]({{site.url}}{{site.baseurl}}/images/reporting-error.png)

此问题可能由于两个原因发生:

- 您没有与 OpenSearch Dashboards 运行的操作系统匹配的正确版本的 headless-chrome。下载[正确版本](https://github.com/opensearch-project/reporting/releases/tag/chromium-1.12.0.0)。

- 您缺少其他依赖项。从[其他库](https://github.com/opensearch-project/dashboards-reports/blob/1.x/dashboards-reports/rendering-engine/headless-chrome/README.md#additional-libaries)部分为您的操作系统安装所需的依赖项。

### 报告中字符不加载

您可能会遇到 UTF-8 编码字符在浏览器中看起来正常，但在生成的报告中不加载的问题，因为您缺少所需的字体依赖项。安装[字体依赖项](https://github.com/opensearch-project/dashboards-reports#missing-font-dependencies)，然后再次生成报告。
