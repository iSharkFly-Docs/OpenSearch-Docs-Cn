---
layout: default
title: 查询和可视化 Amazon S3 数据
parent: 将 Amazon S3 连接到 OpenSearch
grand_parent: 数据源
nav_order: 10
has_children: false
---

# 查询和可视化 Amazon S3 数据
引入于 2.11 版本
{: .label .label-purple }

本教程指导你使用 **查询数据** 用例，通过 OpenSearch Dashboards 查询和可视化你的 Amazon Simple Storage Service (Amazon S3) 数据。

## 前提条件

你必须使用 `opensearch-security` 插件并拥有适当的角色权限。请联系你的 IT 管理员为你分配必要的权限。

## 开始查询

要开始，请按照以下步骤操作：

1. 在 **管理数据源** 页面上，从列表中选择你的数据源。
2. 在数据源的详情页面上，选择 **查询数据** 卡片。此选项将带你进入 **可观测性** > **日志** 页面，如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/observability-logs-UI.png" alt="可观测性日志 UI" width="700">

3. 选择 **事件浏览器** 按钮。此选项使用[管道处理语言 (PPL)]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) 或 [SQL]({{site.url}}{{site.baseurl}}/search-plugins/sql/index/)（连接到 Spark SQL）创建和保存经常搜索的查询和可视化。
4. 从左上角的下拉菜单中选择 Amazon S3 数据源。示例如下图所示。

     <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-data-sources-UI-2.png" alt="可观测性日志 Amazon S3 下拉菜单" width="700">

5. 在 **输入 PPL 查询** 字段中输入查询。请注意，默认语言是 SQL。要更改语言，请从下拉菜单中选择 PPL。
6. 选择 **搜索** 按钮。将显示 **查询处理** 消息，确认你的查询正在处理中。
7. 查看结果，它们列在 **事件** 选项卡的表中。在此页面上，详细信息（如可用字段、源和时间）以表格格式显示。
8. （可选）创建数据可视化。

## 创建 Amazon S3 数据的可视化

要创建可视化，请按照以下步骤操作：

1. 在 **浏览器** 页面上，选择 **可视化** 选项卡。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/explorer-S3viz-UI.png" alt="浏览器 Amazon S3 可视化 UI" width="700">

2. 选择 **索引数据以可视化**。此选项目前仅创建[加速索引]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/)，它为你提供 **可视化** 选项卡中数据可视化的视图。要创建 Amazon S3 数据的可视化，请转到 **Discover**。有关信息和教程，请参阅 [Discover 文档]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。

## 在 Amazon S3 数据源中使用查询工作台

[查询工作台]({{site.url}}{{site.baseurl}}/search-plugins/sql/workbench/)运行按需 SQL 查询，将 SQL 转换为其等效的 REST 形式，以及以文本、JSON、JDBC 或 CSV 格式查看和保存结果。

要在 Amazon S3 数据中使用查询工作台，请按照以下步骤操作：

1. 从 OpenSearch Dashboards 主菜单中，选择 **OpenSearch 插件** > **查询工作台**。
2. 从左上角的 **数据源** 下拉菜单中，选择你的 Amazon S3 数据源。你的数据开始加载作为数据源一部分的数据库。示例如下图所示。

     <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-workbench-S3.png" alt="查询工作台 Amazon S3 数据加载 UI" width="700">

3. 查看左侧导航菜单中列出的数据库并选择一个数据库以查看其详情。有关加速索引的任何信息都列在 **加速索引目标** 下。
4. 选择 **描述索引** 按钮以了解更多关于数据在该特定索引中如何存储的信息。
5. 选择 **删除索引** 按钮以删除并清除 OpenSearch 索引和刷新数据的 Amazon S3 Spark 作业。
6. 输入你的 SQL 查询并选择 **运行**。

## 后续步骤

- 了解[加速外部数据源的查询性能]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/)。
