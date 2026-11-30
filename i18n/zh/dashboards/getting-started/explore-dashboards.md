---
layout: default
title: 探索仪表板应用程序
parent: 入门指南
nav_order: 40
---

# 探索仪表板应用程序

**仪表板**应用程序允许您将多个可视化组合到单个页面中进行监控和分析。

使用**仪表板**，您可以:

- 在单个视图中显示多个数据可视化。
- 构建动态仪表板。
- 创建和共享报告。
- 嵌入分析以区分您的应用程序。

## 前提条件

本页面的示例使用 [**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory) 数据集，该数据集已安装在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中。

如果您正在使用本地安装的 OpenSearch Dashboards 且尚未添加示例数据，请参阅[准备数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 试一试: 探索预构建的仪表板

1. 在导航面板中，选择 **OpenSearch Dashboards** > **Dashboards**。面板显示现有仪表板的列表。

1. 在搜索工具栏中，搜索并选择 **[Flights] Global Flight Dashboard**。

    面板显示预加载了可视化的仪表板，包括图表、地图和数据表。

1. 要向仪表板添加其他面板，请选择**编辑**按钮，然后从工具栏中选择**添加**。

1. 在**添加面板**窗口的搜索工具栏中，输入 `flights`。

1. 从缩小的列表中，选择 **[Flights] Delay Buckets**。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="叉号图标"/>{:/} (叉号) 退出确认对话框。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="叉号图标"/>{:/} (叉号) 退出**添加面板**窗口。

1. 向下滚动以确认新添加的面板现在显示为仪表板上的最后一个面板。

    结果视图如下图所示。

    ![添加面板视图]({{site.url}}{{site.baseurl}}/images/dashboards/add-dash-panel.png)

### 添加您自己的可视化

如果您正在使用本地安装并在[探索可视化应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-visualize/)中保存了 `Flight count over time` 可视化，您可以将其添加到此仪表板。由于 OpenSearch Playground 是只读的，因此无法在其中保存可视化。

要添加可视化，请执行以下步骤:

1. 从工具栏选择**添加**。
1. 在搜索工具栏中，输入 `Flight count over time`。
1. 从列表中选择可视化。

    可视化作为仪表板上的最后一个面板添加，如下图所示。

    ![Flight count over time 面板添加到仪表板末尾]({{site.url}}{{site.baseurl}}/images/dashboards/add-flight-count-panel.png)

## 在仪表板应用程序中过滤数据

您可以与可视化交互来过滤数据。

使用 **[Flights] Global Flight Dashboard** 仪表板，按照以下步骤过滤示例航班数据:

1. 在 **[Flights] Airline Carrier** 面板上，选择左下角的**切换图例**图标。然后选择 **OpenSearch-Air**，然后选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/plus-icon.png" class="inline-icon" alt="加号图标"/>{:/} (加号) 图标。

    仪表板自动更新，将过滤器 `Carrier: OpenSearch-Air` 添加到左上角的过滤器栏，如下图所示。

    ![按 OpenSearch-Air 航空公司过滤的仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/airline-carrier-filter.png)

1. 选择**保存**以保存仪表板。

或者，您可以使用仪表板工具栏应用过滤器:

1. 如果您使用前面的说明添加了过滤器，请首先选择过滤器栏中 `Carrier: OpenSearch-Air` 过滤器中的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="叉号图标"/>{:/} (叉号) 以移除过滤器。

1. 在仪表板工具栏中，选择 **+ 添加过滤器**。

1. 从**字段**、**运算符**和**值**下拉列表中，分别选择 **Carrier**、**is** 和 **OpenSearch-Air**。

1. 选择**保存**。

## 进一步阅读

- 有关完整的仪表板参考，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。

## 后续步骤

- 在[在开发工具控制台中运行查询]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dev-tools/)中了解如何运行 API 查询。
