---
layout: default
title: 导出数据
nav_order: 72
---

# 导出数据

OpenSearch Dashboards 提供了多种下载内容的方式。方法取决于您要导出的内容:文档本身、可视化背后的数据、仪表板的渲染副本或您创建的对象的定义。

下表列出了导出方法。

| 您要导出的内容 | 方法 | 格式 |
| :--- | :--- | :--- |
| 搜索返回的文档 | [从发现下载搜索结果](#exporting-search-results) | CSV |
| 单个文档 | [从发现复制文档](#exporting-search-results) | JSON |
| 可视化显示的数据 | [从检查面板下载数据](#exporting-visualization-data) | CSV |
| 仪表板、可视化、保存的搜索或笔记本作为文件共享，按需或按计划 | [生成报告](#generating-reports) | PDF、PNG、CSV 或 XLSX |
| 仪表板、可视化、索引模式和其他保存的对象，以备份或复制到另一个实例 | [导出保存的对象](#exporting-saved-objects) | NDJSON |

## 导出搜索结果

在**发现**中，过滤文档并选择要导出的字段，然后选择**下载为 CSV**。您可以下载页面上可见的文档或所有匹配的文档，最多 10,000 个。要复制单个文档，请展开文档并复制其 JSON 表示。

有关更多信息，请参阅[在发现中导出数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/#exporting-data)。

## 导出可视化数据

要下载可视化显示的数据，请执行以下步骤:

1. 打开可视化:
   - 在**可视化**应用程序中，打开可视化并在顶部菜单上选择**检查**。
   - 在仪表板上，打开可视化的面板菜单并选择**检查**。
1. 选择**下载 CSV**。
1. 选择以下选项之一:
   - **格式化的 CSV**: 使用索引模式的字段格式下载表中显示的数据。
   - **原始 CSV**: 按存储方式下载数据。例如，日期下载为时间戳。

## 生成报告

报告将仪表板、可视化或笔记本捕获为 PDF 或 PNG 文件，或将保存的搜索结果捕获为 CSV 或 XLSX 文件。生成一次报告或创建按计划生成报告的报告定义。要按计划或从脚本导出搜索结果，请在**发现**中保存搜索并从保存的搜索生成 CSV 或 XLSX 报告。

有关更多信息，请参阅[报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/)。

## 导出保存的对象

保存的对象是您在 OpenSearch Dashboards 中创建的仪表板、可视化、保存的搜索、索引模式和其他资源的定义。导出保存的对象会下载这些定义，而不是它们显示的数据。使用此方法备份您的对象或将它们导入另一个 OpenSearch Dashboards 实例。

有关更多信息，请参阅[保存的对象]({{site.url}}{{site.baseurl}}/dashboards/management/saved-objects/)。
