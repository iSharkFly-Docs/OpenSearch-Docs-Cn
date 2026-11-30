---
layout: default
title: 探索发现应用程序
parent: 入门指南
nav_order: 30
---

# 探索发现应用程序

**发现**应用程序允许您交互式地搜索、过滤和检查数据。使用它来了解有哪些可用字段、数据如何随时间分布以及存在哪些模式。

使用**发现**，您可以:

- 选择要分析的数据，设置该数据的时间范围，搜索数据并过滤结果。
- 分析数据: 查询和过滤数据，在表格中查看结果，并检查文档。
- 创建直方图以显示数据的分布。

在发现和仪表板应用程序的搜索栏中，您可以使用 [Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/dql/) 编写查询---这是一种简单的基于文本的语言，用于使用字段名和值过滤数据。您也可以切换到[查询字符串 (Lucene) 语法]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。

## 前提条件

本页面的示例使用 [**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory) 数据集，该数据集已安装在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中。

如果您正在使用本地安装的 OpenSearch Dashboards 且尚未添加示例数据，请参阅[准备数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 试一试: 搜索和过滤航班数据

按照以下步骤使用**发现**应用程序:

1. 在导航面板中，选择 **OpenSearch Dashboards** > **Discover**。

1. 在**发现**页面上，从左上角的下拉菜单中选择索引模式 `opensearch_dashboards_sample_data_flights`。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/calendar-icon.png" class="inline-icon" alt="日历图标"/>{:/} (日历) 图标，将[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)从默认的**最近 15 分钟**更改为**最近 7 天**。

1. 在 DQL 搜索栏中，输入以下查询: 

    ```sql
    FlightDelay:true AND DestCountry: US AND FlightDelayMin >= 60
    ```
    {% include copy.html %}

1. 选择**更新**。

    显示延误 60 分钟或更长时间的美国目的地航班结果。

1. 通过从 DQL **搜索栏**选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/plus-icon.png" class="inline-icon" alt="加号图标"/>{:/} (加号) **添加过滤器**来过滤数据，然后从**编辑过滤器**弹出窗口的下拉列表中选择**字段**、**运算符**和**值**。例如，选择 `FlightDelayType`、**is** 和 **Weather Delay**。

1. 选择**保存**。

    结果视图如下图所示。

    ![显示过滤后航班数据的发现输出]({{site.url}}{{site.baseurl}}/images/dashboards/opensearch-dashboards-discover.png)

## 进一步阅读

- 有关完整的发现参考，请参阅[使用发现探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。
- 有关 DQL 参考，请参阅 [Dashboards 查询语言]({{site.url}}{{site.baseurl}}/dashboards/dql/)。

## 后续步骤

- 使用[探索可视化应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)从数据创建可视化。
