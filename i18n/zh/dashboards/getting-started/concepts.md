---
layout: default
title: 概念
parent: 入门指南
nav_order: 60
---

# OpenSearch Dashboards 概念

本页定义了整个 OpenSearch Dashboards 文档中使用的关键术语。

## OpenSearch Dashboards 术语

- **_OpenSearch Dashboards_**: OpenSearch 的 Web UI。这是您在浏览器中访问的应用程序。
- **仪表板**应用程序: OpenSearch Dashboards 中用于将可视化组合到单个页面的应用程序。请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
- _仪表板_(小写): 在**仪表板**应用程序中创建的单个数据可视化页面。
- **可视化**应用程序: OpenSearch Dashboards 中用于创建单个图表、地图和表格的应用程序。请参阅[在可视化应用程序中创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)。
- _可视化_: 包含图形、图表、地图或其他数据可视化表示的单个面板。
- **发现**应用程序: OpenSearch Dashboards 中用于搜索、过滤和检查数据的应用程序。请参阅[使用发现探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。
- [**OpenSearch Playground**](https://playground.opensearch.org/app/home#/): 一个只读的、基于 Web 的 OpenSearch Dashboards 实例，带有预加载的示例数据。使用它可以在不安装任何东西的情况下探索 OpenSearch Dashboards。

## 数据概念

- _索引_: 存储在 OpenSearch 中的相关文档集合。请参阅[索引]({{site.url}}{{site.baseurl}}/getting-started/intro/#index)。
- _文档_: OpenSearch 中的基本信息单位，存储为 JSON 对象。请参阅[文档]({{site.url}}{{site.baseurl}}/getting-started/intro/#document)。
- _索引模式_: 指向一个或多个索引的视图，您可以将其用作 OpenSearch Dashboards 中的数据源。在某些上下文中也称为_数据源_。请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。
- _字段_: 文档中的单个命名值，相当于关系数据库表中的列。
- _桶_: 基于聚合的字段值分组。桶可以是分类的(基于文本值)、基于范围的(用户定义的数值范围)、基于直方图的(自动调整大小的数值间隔)或基于时间的(时间戳字段的片段)。
- _聚合_: 跨文档汇总数据的计算，例如计算计数、平均值、总和或将文档分组到桶中。请参阅[聚合]({{site.url}}{{site.baseurl}}/aggregations/)。
- _保存的对象_: 您在 OpenSearch Dashboards 中保存的任何项目，包括可视化、仪表板、索引模式和保存的搜索。

## 工作区

_工作区_是 OpenSearch Dashboards 中按用例(例如，分析或可观测性)组织应用程序和保存对象的隔离环境。请参阅[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)。

## 查询语言

OpenSearch Dashboards 支持多种查询语言:

- [**Dashboards 查询语言 (DQL)**]({{site.url}}{{site.baseurl}}/dashboards/dql/): 一种简单的基于文本的语言，用于在发现和仪表板搜索栏中过滤数据。
- [**管道处理语言 (PPL)**]({{site.url}}{{site.baseurl}}/sql-and-ppl/ppl/): 一种基于管道的数据处理和分析语言。用于查询工作台和可视化编辑器。
- [**Query DSL**]({{site.url}}{{site.baseurl}}/query-dsl/): 完整的 OpenSearch 查询语言，用于开发工具控制台和 API 请求。
- [**SQL**]({{site.url}}{{site.baseurl}}/sql-and-ppl/sql/): 用于查询 OpenSearch 数据的标准 SQL 语法。用于查询工作台。

## 后续步骤

探索每个应用程序的完整文档:

- [使用发现探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)
- [构建数据可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)
- [创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)
