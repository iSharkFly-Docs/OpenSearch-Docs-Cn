---
layout: default
title: 导航 OpenSearch Dashboards
nav_order: 20
has_children: false
---

# 导航 OpenSearch Dashboards

您可以从[主页](#the-opensearch-dashboards-home-page)和[左侧导航面板](#the-left-navigation-panel)导航 OpenSearch Dashboards，它提供对所有 OpenSearch Dashboards 应用程序的访问。

## OpenSearch Dashboards 主页

OpenSearch Dashboards 主页有两个变体:经典主页和工作区主页。

### 经典主页

下图显示了经典导航中的主页，导航面板处于打开状态。

![OpenSearch Dashboards 主页]({{site.url}}{{site.baseurl}}/images/dashboards/osd-homepage.png)

- _标题栏_ (A) 从左到右包含以下元素:
  - {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/menu-icon.png" class="inline-icon" alt="菜单图标"/>{:/} (菜单) 菜单图标。
  - {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/home-icon.png" class="inline-icon" alt="主页图标"/>{:/} (主页) 主页图标。
  - 面包屑显示。在主页上只包含一个标签"Home"。
  - 菜单区域 (B)。此区域是标题栏的右侧部分，当应用程序在主面板中活动时包含上下文相关的_应用程序菜单_。
  - {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/help-icon.png" class="inline-icon" alt="帮助图标"/>{:/} (帮助) 帮助图标。
- 导航面板 (C) 是导航 OpenSearch Dashboards 的主要方式。它包含按功能分组的可折叠菜单(**最近查看**、**OpenSearch Dashboards** 应用、**可观测性**等)。请参阅[左侧导航面板](#the-left-navigation-panel)。
- _面板_或_主面板_ (D) 包含当前应用程序或 UI 页面。

### 工作区导航
**2.18.0 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 提供了一种称为工作区导航的替代导航模式。工作区将应用程序分组到专注的环境中，例如分析、可观测性或安全分析。在工作区导航中，主页列出您的工作区，如下图所示，您必须首先选择一个工作区才能访问应用程序。

![启用工作区的 OpenSearch Dashboards 主页]({{site.url}}{{site.baseurl}}/images/dashboards/getting-started-workspaces-nav.png)

选择工作区后，左侧导航面板提供对该工作区应用程序的访问，类似于经典导航，如下图所示。某些功能，例如[使用查询创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/)，仅在工作区中可用。

![工作区内的概览页面和左侧导航面板]({{site.url}}{{site.baseurl}}/images/dashboards/workspace-overview-nav.png)

工作区由 OpenSearch Dashboards 管理员启用。有关更多信息，请参阅[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)。

## 左侧导航面板

使用 UI 左侧的_左侧导航面板_来选择您要使用的任何应用程序或设置页面。要打开导航面板，请选择页面顶部的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/menu-icon.png" class="inline-icon" alt="菜单图标"/>{:/} (菜单) 图标。

下图显示了经典导航和工作区导航中最常用的功能。

经典导航面板 | 工作区导航面板
:--: | :--:
![经典导航面板]({{site.url}}{{site.baseurl}}/images/dashboards/os-nav-panel.png){: width="60%" } | ![工作区导航面板]({{site.url}}{{site.baseurl}}/images/dashboards/os-new-nav-panel.png){: width="57%" }

- _菜单图标_ (A) 打开和关闭导航面板。
- **发现** (B) 在主面板中打开发现应用程序。请参阅[使用发现探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。
- **仪表板** (C) 在主面板中打开仪表板应用程序。请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
- **可视化** (D) 在主面板中打开可视化应用程序。请参阅[构建数据可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)。
- **可观测性** (E) 在导航面板中打开可观测性菜单。请参阅[可观测性]({{site.url}}{{site.baseurl}}/observing-your-data/)。

## 相关文档

- [访问 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/dashboards/getting-started/access/)
