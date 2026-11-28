---
layout: default
title: OpenSearch Dashboards
nav_order: 1
has_children: false
nav_exclude: true
permalink: /dashboards/
redirect_from:
  - /dashboards/index/
---

# OpenSearch Dashboards

OpenSearch Dashboards 是一个用户界面，让你可以可视化 OpenSearch 数据并运行和扩展 OpenSearch 集群。

## 入门

| 概念 | 描述 | 
|---------|-------------|
| [OpenSearch Dashboards 快速入门]({{site.url}}{{site.baseurl}}/dashboards/quickstart-dashboards/) | 了解 OpenSearch Dashboards 的基本概念和功能。 |
| [OpenSearch Playground](https://playground.opensearch.org/app/home#/) | 无需下载或安装任何内容即可探索 OpenSearch Dashboards 的功能。 |
| [安装和配置 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/) | 开始使用 OpenSearch Dashboards。 | 
| [创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/) | 了解如何在 OpenSearch Dashboards 中可视化数据。 |
| [探索和查询数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/) | 了解如何在 OpenSearch 中探索和查询数据。 |

## 查询语言

查询语言 | 使用场景 | 描述
:--- | :--- | :---
[Query DSL（查询领域特定语言）]({{site.url}}{{site.baseurl}}/query-dsl/index/) | [开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index-dev/) | OpenSearch 的主要查询语言，支持创建复杂的、完全可定制的查询。
[Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/) | [Discover]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/) 和 [Dashboard]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/) 搜索栏 | 一种简单的基于文本的查询语言，用于在 OpenSearch Dashboards 中过滤数据。
[查询字符串查询语言]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/) | [Discover]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/) 和 [Dashboard]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/) 搜索栏 | 一种精简的查询语言，其语法基于 Apache Lucene 查询语法。
[SQL]({{site.url}}{{site.baseurl}}/search-plugins/sql/sql/index/) | [查询工作台]({{site.url}}{{site.baseurl}}/dashboards/query-workbench/) | 一种传统的查询语言，连接关系数据库概念和 OpenSearch 面向文档的数据存储的灵活性。
[管道处理语言 (PPL)]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) | [查询工作台]({{site.url}}{{site.baseurl}}/dashboards/query-workbench/) | OpenSearch 中用于可观测性的主要语言。PPL 使用管道语法将命令链接成查询。

### Discover 和 Dashboard 搜索栏

使用 [Discover]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/) 和 [Dashboard]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/) 应用程序中的搜索栏，你可以使用以下两种语言搜索数据：

- [DQL]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/) 

- [查询字符串查询 (Lucene)]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)

下表比较了 DQL 和查询字符串查询语言的功能。

DQL 和查询字符串查询语言 | DQL | 查询字符串查询语言
:--- | :--- | :---
- 通配符表达式（DQL 仅支持 `*`）<br> - 范围<br> - 布尔运算<br> | - 查询嵌套字段 | - 正则表达式<br> - 模糊查询<br> - 邻近查询<br> - 提升权重

默认情况下，Discover 搜索工具栏中的查询语言是 DQL。要切换到查询字符串语法，请选择 **DQL**，然后关闭 **OpenSearch Dashboards 查询语言**。查询语言将更改为 `Lucene`，如下图所示。

![在 OpenSearch Dashboards Discover 中使用查询字符串语法]({{site.url}}{{site.baseurl}}/images/discover-lucene-syntax.png)

## 可观测性

| 概念 | 描述 | 
|---------|-------------|
| [OpenSearch Dashboards 中的可观测性]({{site.url}}{{site.baseurl}}//observing-your-data/index/) | 跨工具和工作流观察、监控和保护数据，并提高性能。 |


## Dashboards 管理

| 概念 | 描述 | 
|---------|-------------|
| [Dashboards 管理]({{site.url}}{{site.baseurl}}/dashboards/management/management-index/) | 了解自定义 OpenSearch Dashboards 行为、创建索引模式和配置数据源的命令中心。 |

## 开发工具 

| 概念 | 描述 |
|---------|-------------|
| [开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index-dev/) | 了解如何在集成控制台中运行 OpenSearch 查询。 |
