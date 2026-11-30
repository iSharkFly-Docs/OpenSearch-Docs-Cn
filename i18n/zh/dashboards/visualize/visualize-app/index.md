---
layout: default
title: 在可视化应用中创建可视化
nav_order: 40
parent: 构建数据可视化
grand_parent: OpenSearch Dashboards
has_children: true
has_toc: false
redirect_from:
  - /dashboards/visualize/visualize-app/
  - /dashboards/visualize/viz-index/
---

# 在可视化应用中创建可视化

**可视化**应用使用点击式界面从聚合创建数据可视化。您选择可视化类型，配置指标和分桶，并调整显示设置来构建图表、表格、地图和数据的其他可视化表示。

如果您是可视化应用的新手，请参阅[探索可视化应用]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)以获取使用示例数据的实践介绍。
{: .tip}

## 先决条件

本页面上的示例使用已安装在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中的[**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory)数据集。

如果您已安装本地 OpenSearch Dashboards 实例，请按照以下步骤添加示例数据：

1. 在 OpenSearch Dashboards 主页上，选择**添加示例数据**。
2. 在**示例航班数据**面板中，选择**添加数据**。

有关更多信息，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

要使用您自己的数据，您需要一个索引模式。请参阅[设置您的数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/)。

## 导航可视化应用 UI

下图显示了**可视化**应用的主要组件。

![可视化应用界面]({{site.url}}{{site.baseurl}}/images/dashboards/viz-app-panel-callouts.png)

- _搜索栏_（A）使用查询语言搜索启用数据选择。请参阅[使用搜索栏]({{site.url}}{{site.baseurl}}/dashboards/discover/search-bar/)。
- _时间过滤器_（B）提供用于选择数据值和范围的图形界面。请参阅[使用时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)。
- _过滤工具_（C）包含常用命令和快捷方式。请参阅[使用过滤工具]({{site.url}}{{site.baseurl}}/dashboards/discover/filter-tool/)。
- _可视化面板_（D）显示可视化。
- _配置面板_（E）包含用于选择和配置可视化的所有控件。其内容取决于可视化类型。请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

## 创建可视化

要创建可视化，请按照以下步骤操作：

1. 在左侧导航菜单中，选择 **OpenSearch Dashboards** > **可视化**。

   应用显示**可视化**列表，这是一个已保存可视化的表格。

1. 在右上角，选择**创建可视化**。

   应用显示**新建可视化**对话框，如下图所示。

   ![新建可视化对话框]({{site.url}}{{site.baseurl}}/images/dashboards/new-viz-dialog.png){: width=500 }

1. 通过选择其图标来选择可视化类型。有关选择类型的帮助，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。

1. 如果出现提示，请在**选择数据源**对话框中选择索引模式。并非所有可视化类型都显示此对话框。有关创建每种可视化类型的示例，请参阅各个可视化类型页面。
   
   默认可视化显示当前数据集的单个值，即文档计数。

   如果可视化显示无数据，或计数与预期不同，请验证[搜索栏]({{site.url}}{{site.baseurl}}/dashboards/discover/search-bar/)、[过滤工具]({{site.url}}{{site.baseurl}}/dashboards/discover/filter-tool/)，尤其是[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)是否过滤掉了缺失的文档。
   {: .tip}

1. 配置可视化。有关更多信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)或各个可视化类型页面。有关完整示例，请参阅[探索可视化应用]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)。

## 创建可视化的其他方式

除了**可视化**应用外，您还可以从以下位置开始创建新的可视化：

- 要从[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)创建可视化（如果启用了工作区），请按照以下步骤操作：

    1. 在主页上，选择或创建一个[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)。
    1. 在左侧导航菜单中，展开**可视化和报告**并选择**可视化**。
    1. 选择**创建新可视化**。

- 要从仪表板创建可视化，请按照以下步骤操作：

    1. 在左侧导航菜单中，选择 **OpenSearch Dashboards** > **仪表板**。
    1. 打开现有仪表板或创建新仪表板。
    1. 选择**编辑**。
    1. 在工具栏中选择**新建**，或选择**添加**（或加号图标），然后在**添加面板**对话框中选择**新建**。

    当您从仪表板创建可视化时，保存时它会自动添加到该仪表板。
    {: .note}

## 保存可视化

如果您离开应用，您的可视化将保留在**可视化**应用中。但是，如果您在不保存可视化的情况下再次选择**可视化**应用，对可视化的更改将丢失。我们建议您在离开**可视化**应用之前始终保存您的可视化。
{: .warning}

### 保存新可视化

要保存新可视化，请按照以下步骤操作：

1. 在**创建**面板的右上角选择**保存**。

   应用显示**保存可视化**对话框。

1. 在**标题**框中输入可视化的标题。

1. （可选）输入**描述**。

1. 选择**保存**。

### 保存现有可视化

您可以随时保存可视化，次数不限。

要保存现有可视化，请按照以下步骤操作：

1. 在**创建**面板的右上角选择**保存**。

   如果您之前已保存可视化，**保存可视化**的**标题**框将包含可视化标题。

1. （可选）要更改可视化名称，请在**标题**框中输入新标题。

1. （可选）更新**描述**。

1. （可选）要保持已保存可视化的当前状态并将更改保存为新可视化，请选择**另存为新可视化**。

   在不选择**另存为新可视化**的情况下保存现有可视化将覆盖可视化的先前状态，即使您已重命名可视化也是如此。
   {: .warning}

1. 要保存当前更改，请选择**保存**按钮。

## 将可视化添加到仪表板

要将已保存的可视化添加到仪表板，请按照以下步骤操作：

1. 打开一个[仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
1. 选择**编辑**。
1. 在工具栏中选择**添加**或加号图标。如果出现提示，选择**从库中**。
1. 从列表中选择已保存的可视化。

可视化将作为面板显示在仪表板上。您可以调整其大小、重新定位，并与其他面板一起配置它。

## 试一试

有关使用示例数据创建折线图的实践演练，请参阅[探索可视化应用]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)。

## 后续步骤

- 要了解如何使用示例数据创建各种可视化，请参阅[创建基于聚合的可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/aggregation-based-viz/)。
- 有关选择可视化类型的帮助，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要了解如何将可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
