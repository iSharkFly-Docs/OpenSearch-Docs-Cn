---
layout: default
title: 入门指南
nav_order: 10
has_children: true
has_toc: false
redirect_from:
  - /dashboards/getting-started/
  - /dashboards/get-started/quickstart-dashboards/
  - /dashboards/quickstart-dashboards/
  - /dashboards/browser-compatibility/
  - /dashboards/quickstart/
install_items:
  - heading: "安装 OpenSearch Dashboards"
    link: "/dashboards/getting-started/install/"
  - heading: "访问 OpenSearch Dashboards"
    link: "/dashboards/getting-started/access/"
  - heading: "准备数据"
    link: "/dashboards/getting-started/data-setup/"
learn_items:
  - heading: "了解主要应用程序"
    description: "探索每个应用程序的功能和使用时机。"
    link: "/dashboards/getting-started/learn-dashboards/"
  - heading: "探索发现应用程序"
    description: "搜索和过滤数据。"
    link: "/dashboards/getting-started/explore-discover/"
  - heading: "探索可视化应用程序"
    description: "创建可视化。"
    link: "/dashboards/getting-started/explore-visualize/"
  - heading: "探索仪表板应用程序"
    description: "查看和过滤仪表板。"
    link: "/dashboards/getting-started/explore-dashboards/"
  - heading: "在开发工具控制台中运行查询"
    description: "使用 Query DSL 发送 OpenSearch API 请求。"
    link: "/dashboards/getting-started/explore-dev-tools/"
workflow_items:
  - heading: "使用发现探索数据"
    description: "交互式搜索、过滤和检查数据。了解有哪些可用字段、数据如何随时间分布以及存在哪些模式。"
    link: "/dashboards/discover/index-discover/"
  - heading: "构建可视化"
    description: "了解创建图表、地图、表格和其他数据可视化表示的方法。"
    link: "/dashboards/visualize/"
  - heading: "组装仪表板"
    description: "将多个可视化组合到一个页面中进行监控和分析。"
    link: "/dashboards/dashboard/"
---

# OpenSearch Dashboards 入门指南

OpenSearch Dashboards 是 OpenSearch 的 Web 界面。使用它来探索数据、构建可视化、组装仪表板和运行查询。

在开始之前，请确保您熟悉基本的 OpenSearch 概念，如文档和索引。有关更多信息，请参阅 [OpenSearch 简介]({{site.url}}{{site.baseurl}}/getting-started/intro/)。
{: .note}

## 步骤 1: 设置 OpenSearch Dashboards

选择以下选项之一。

### 选项 1: 使用 OpenSearch Playground

在浏览器中打开 [OpenSearch Playground](https://playground.opensearch.org/app/home#/)。Playground 是只读的，已经包含示例航班数据，因此您可以在[步骤 2](#step-2-explore-opensearch-dashboards-applications) 中开始了解 OpenSearch Dashboards 应用程序。

### 选项 2: 使用您自己的安装

要安装 OpenSearch Dashboards 并添加示例数据，请执行以下步骤:

{% include list.html list_items=page.install_items %}

## 步骤 2: 探索 OpenSearch Dashboards 应用程序

{% include list.html list_items=page.learn_items %}

## 后续步骤

一旦您熟悉了应用程序，构建仪表板的标准方法遵循三个步骤:探索数据、构建单个可视化，然后将这些可视化组装到仪表板中。要详细了解每个步骤，请使用以下链接探索完整文档。

{% include list.html list_items=page.workflow_items %}
