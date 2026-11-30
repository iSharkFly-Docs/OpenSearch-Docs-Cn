---
layout: default
title: 搜索栏
parent: 使用发现探索数据
grand_parent: 探索数据
nav_order: 20
redirect_from: 
  - /dashboards/#discover-and-dashboard-search-bar
---

# 使用搜索栏

相同的搜索栏位于[发现]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)、[仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/)和[可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)应用程序的顶部。使用它来过滤这些应用程序中显示的数据。

在搜索栏中，您可以使用以下两种语言之一进行基于文本的搜索:

- [Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/): 一种具有嵌套字段查询的基本查询语言。

- [查询字符串查询语言 (Lucene)]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/): 一种基于 [Apache Lucene](https://lucene.apache.org/core/{{site.lucene_version}}/queryparser/org/apache/lucene/queryparser/classic/package-summary.html#package.description) 查询语言的查询语言。

在文档和 UI 中，_查询字符串查询语言_和 _Lucene_ 可互换使用。
{: .note}

查询字符串查询语言和 DQL 支持不同的功能。例如，DQL 有嵌套表达式；Lucene 有模糊搜索和正则表达式。有关完整比较，请参阅 [DQL 和查询字符串查询快速参考]({{site.url}}{{site.baseurl}}/dashboards/dql/#dql-and-query-string-query-quick-reference)。


## 导航搜索栏

   ![搜索栏界面]({{site.url}}{{site.baseurl}}/images/dashboards/search-bar-callouts.png)

以下组件组成搜索栏。

- {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标 (A) 保存当前查询。
- **搜索**框 (B) 接受当前选择的查询语言中的查询。
- 查询语言选择器 (C) 打开用于选择查询语言的**语法选项**弹出窗口。

## 更改查询语言

当前查询语言，OpenSearch Dashboards 查询语言 (DQL) 或查询字符串查询语言 (Lucene)，显示在**搜索**框的右侧。

要在 DQL 和查询字符串查询语言之间切换，请执行以下步骤:

1. 选择查询语言选择器(显示当前查询语言)。

1. 在**语法选项**对话框中，打开或关闭 **OpenSearch Dashboards 查询语言**切换。

   如果 **OpenSearch Dashboard 查询语言** (DQL) 被**关闭**，查询语言设置为 OpenSearch Dashboards 查询语言，查询语言选择器显示 **Lucene**。
   {: .note}

   ![在 OpenSearch Dashboards 发现中使用查询字符串语法]({{site.url}}{{site.baseurl}}/images/dashboards/discover-lucene-syntax.png){: width="97%" }


## 基于查询过滤

要使用**搜索**框过滤，请执行以下步骤:

1. 在**搜索**框中输入过滤条件。例如，使用 DQL 针对 OpenSearch 电商示例数据，输入 `category: "Men's Clothing"`。

   有关在 DQL 中查询的信息，请参阅 [Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/)。

   有关在 Lucene 中查询的信息，请参阅[查询字符串查询语言 (Lucene)]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。

1. 选择**刷新**。

   ![刷新按钮]({{site.url}}{{site.baseurl}}/images/dashboards/refresh-button.png){: width="100" }

   **结果**表已更新以反映按查询过滤。

## 编辑过滤查询

要更改查询，请执行以下步骤:

1. 在**搜索**框中编辑过滤条件。例如，要更改前一个示例中的 DQL 查询，请将查询更改为 `sales_by_category is "Women's Clothing"`。

1. 选择**刷新**。

   ![刷新按钮]({{site.url}}{{site.baseurl}}/images/dashboards/refresh-button.png){: width="100" }

   **结果**表已更新以反映更改后的查询。

## 保存查询

使用此过程保存以下任意组合:

- DQL 或 Lucene 查询。
- 过滤器。
- 时间过滤器。

要保存查询，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标。

**搜索**框中不必有查询。您可以使用此过程保存过滤器和/或时间过滤器而不保存查询。
{: .note}

1. 从**保存**弹出窗口中，选择**保存当前查询**或**另存为新**。

1. 在**保存查询**对话框中，输入查询的**名称**。

1. (可选) 在**描述**框中，输入查询的描述。

1. (可选) 激活**包含过滤器**切换以同时保存[过滤器列表]({{site.url}}{{site.baseurl}}/dashboards/discover/filter-tool/)中的过滤器。

1. (可选) 激活**包含时间过滤器**切换以同时保存当前活动的[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)。

1. 选择**保存**。


## 加载保存的搜索

要加载保存的搜索，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标。

1. 选择要加载的搜索。

   过滤器加载，**发现**应用程序中显示的数据已更新。


## 编辑查询

要更改现有查询，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标。

1. 选择要编辑的查询。

1. 使用要更新查询的搜索查询、过滤器和时间过滤器过滤数据。

1. 再次选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标。当前保存的查询在列表中被选中。

1. 选择**保存更改**。

1. (可选) 在**保存查询**对话框中，输入或更改**描述**。

1. 选择**保存**。


## 删除查询

要删除查询，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/save-icon.png" class="inline-icon" alt="保存图标"/>{:/} (保存) 图标。

1. 将鼠标悬停在要删除的查询上。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/trash-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/} (垃圾桶) 图标。

1. 在删除确认对话框中，选择**删除**。
