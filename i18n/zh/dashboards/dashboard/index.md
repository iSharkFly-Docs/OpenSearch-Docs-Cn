---
layout: default
title: 创建仪表板
nav_order: 30
has_children: false
---

# 创建仪表板

OpenSearch Dashboards 中的 **Dashboard** 应用程序让你可以直观地展示分析、运营和战略数据，帮助你快速了解数据趋势，提供关键指标的高级视图，简化数据探索，并在你需要时提供洞察。

在本教程中，你将学习使用 **Dashboard** 应用程序和 OpenSearch 示例数据创建仪表板的基础知识。示例数据集有现有的示例可视化，你可以使用这些可视化或为仪表板创建新的可视化。在本教程中，你将同时执行这两种操作。完成本教程后，你将学会在 OpenSearch Dashboards 中创建具有多个面板的新仪表板的基础知识。

此 OpenSearch Playground [仪表板示例](https://playground.opensearch.org/app/dashboards#/view/722b74f0-b882-11e8-a6d9-e546fe2bba5f?_g=(filters:!(),refreshInterval:(pause:!f,value:900000),time:(from:now-7d,to:now))&_a=(description:'Analyze%20mock%20eCommerce%20orders%20and%20revenue',filters:!(),fullScreenMode:!f,options:(hidePanelTitles:!f,useMargins:!t),query:(language:kuery,query:''),timeRestore:!t,title:'%5BeCommerce%5D%20Revenue%20Dashboard',viewMode:view))向你展示了 OpenSearch Dashboards 的可能性。
{: .note}

## 熟悉 UI

在开始之前，让我们熟悉 **Dashboard** UI。UI 包含以下主要组件：

![仪表板用户界面]({{site.url}}{{site.baseurl}}/images/dashboards/dashboard-UI.png)

- 左侧的 **导航面板** (A) 包含 OpenSearch Dashboards 应用程序。
- **搜索** 栏 (B) 让你搜索文档和其他对象并添加过滤器。
- **过滤器** (C) 让你缩小仪表板结果的范围。
- **工具栏** (D) 包含常用命令和快捷方式。
- **时间过滤器** (E) 让你自定义时间和日期。
- **面板** (F) 允许你将现有可视化添加到仪表板或为仪表板创建新的可视化。

## 术语定义

以下是使用 OpenSearch Dashboards 和 **Dashboard** 应用程序时的一些有用术语：

- _Dashboards_ 是 OpenSearch Dashboards 的缩写名称。OpenSearch Dashboards 是一个开源可视化工具，旨在与 OpenSearch 配合使用。
- _Dashboard_ 是用于跟踪、分析和显示数据的 OpenSearch Dashboards 应用程序。
- _仪表板_ 是用于直观显示数据的工具的通用名称。
- _面板_ 是用于指代仪表板上显示的可视化的术语。在本文档和其他 Dashboards 文档中，_面板_ 和 _可视化_ 这两个术语可以互换使用。

以下教程假设你使用的是现有的 OpenSearch Dashboards 安装或使用 [OpenSearch Playground](https://playground.opensearch.org/app/home#/)。根据你使用的是哪一个，某些功能可能不可用。例如，示例数据集可能不包含在你现有的安装中，并且在 OpenSearch Playground 中不能保存仪表板。
{: .note}

## 创建仪表板并添加现有可视化

要创建仪表板并添加示例可视化：

1. 连接到 `https://localhost:5601`。用户名和密码是 `admin`。或者，转到 [OpenSearch Playground](https://playground.opensearch.org/app/home#/)。
1. 在顶部菜单上，转到 **OpenSearch Dashboards > Dashboard**。
1. 从 **Dashboards** 面板中，选择 **创建仪表板**。
1. 选择日历图标并将时间过滤器设置为 **最近 30 天**。
1. 从面板中，选择 **添加现有的**。
1. 从 **添加面板** 窗口中，选择 **[eCommerce] Promotion Tracking**，然后选择 `x` 关闭面板。

你现在已经创建了以下带有单个面板的基本仪表板，你将在本教程中继续使用它。

![带有单个面板的基本仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/dashboard-basic.png)

## 创建可视化

继续使用你在前面步骤中创建的仪表板，你将创建一个新的可视化并将其保存到仪表板：

1. 从仪表板工具栏中，选择 **新建**。
1. 从 **新建可视化** 窗口中，选择 **仪表盘** 然后选择索引模式 **opensearch_dashboards_sample_data_ecommerce**。
1. 从工具栏中，选择 **保存**。
1. 在 **保存可视化** 窗口中，输入可视化的标题。例如，仪表盘图表面板的标题是 [eCommerce] Orders。
1. 选择 **保存并返回**。

仪表盘图表可视化现在已保存，你将返回到仪表板。你将在仪表板上看到两个可视化，如下所示。

![仪表板显示在单个视图中组合的可视化]({{site.url}}{{site.baseurl}}/images/dashboards/dashboard-combined.png)

## 添加后续面板

继续使用你在前面步骤中创建的仪表板，你将向仪表板添加一个现有的可视化：

1. 从仪表板工具栏中，选择 **添加**。
1. 从 **添加面板** 窗口中，选择 **[eCommerce] Sales by Category**。
1. 选择 `x` 关闭 **添加面板** 窗口。

你将看到一个面积图可视化显示在仪表板上，如下图所示。

![向仪表板添加另一个面板]({{site.url}}{{site.baseurl}}/images/dashboards/dashboard-adding-panels.png)

## 保存仪表板

当你完成仪表板后，保存它。如果你要保存新仪表板：

1. 在工具栏中，选择 **保存**。
2. 在 **保存仪表板** 窗口中，输入 **标题**。**描述** 是可选的。
3. 要将时间过滤器保存到仪表板，请选择 **将时间与仪表板一起存储**。
4. 选择 **保存**。

## 自定义面板的外观

要自定义面板，你需要处于编辑模式：

- 在工具栏右上角选择 **编辑**。

如果你在工具栏右上角看到 **新建**，则你已经处于编辑模式。
{: .note}

显示图例可以为读者提供更多信息，而隐藏图例可以使面板看起来更整洁。如果你想显示或隐藏面板图例：

- 选择面板左下角的列表图标。

如果你想更改面板图例的颜色：

- 从可视化图例中，选择一个类别，然后从弹出窗口中选择一种颜色。面积图将根据你的更改进行更新。

此颜色更改仅保存到当前面板和仪表板，不会影响保存的可视化。
{: .note}

如果你想在可视化中更改面板图例的颜色：

1. 选择面积图面板上的齿轮图标。
2. 从 **选项** 窗口中，选择 **编辑可视化**。
3. 从可视化图例中，选择一个类别，然后从弹出窗口中选择一种颜色。面积图将根据你的更改进行更新。
4. 选择 **保存并返回**。

此颜色更改会影响保存的可视化以及任何链接到该可视化的仪表板。
{: .note}

如果你想显示、隐藏或自定义面板标题：

1. 选择面板上的齿轮图标。
2. 从 **选项** 窗口中，选择 **编辑面板标题**。
3. 从 **自定义面板** 中，在 **面板标题** 下输入标题或切换 **显示面板标题** 以隐藏标题。
4. 选择 **保存**。

更改面板标题仅影响特定仪表板上的特定面板，不会影响包含相同可视化的任何其他面板或任何其他仪表板。
{: .note}

## 排列面板

要组织面板、将它们并排排列或调整大小，你可以使用以下选项：

- 要移动面板，请选择并按住面板标题或面板顶部，然后拖动到新位置。
- 要调整面板大小，请选择面板右下角的调整大小图标并拖动到新尺寸。
- 要全屏查看面板，请选择面板右上角的齿轮图标（编辑模式）或垂直省略号（⋮）并选择 **最大化面板**。要最小化全屏模式，请选择齿轮图标或垂直省略号并选择 **最小化**。

以下是使用本教程创建的自定义仪表板示例。

![自定义仪表板，面板并排排列且没有图例]({{site.url}}{{site.baseurl}}/images/dashboards/dashboard-customized.png)
