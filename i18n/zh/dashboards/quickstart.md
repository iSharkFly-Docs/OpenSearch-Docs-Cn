---
layout: default
title: OpenSearch Dashboards 快速入门指南
nav_order: 2
has_children: false
redirect_from:
   - /dashboards/quickstart-dashboards/
---

# OpenSearch Dashboards 快速入门指南

本快速入门指南提供了使用 OpenSearch Dashboards 应用程序和工具的教程。你可以使用这些教程在自己的环境中或在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 上学习以下基本概念：

- **添加示例数据：** 使用预加载的可视化、仪表板和其他工具来探索 OpenSearch Dashboards，然后再添加你自己的数据。
- **使用 Discover 应用程序：** 分析数据以获取洞察。
- **使用 Dashboards 应用程序：** 创建和存储数据可视化。
- **打开或关闭深色模式：** 更改 Dashboards 主题。

要停靠或取消停靠导航窗格，请选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/menu-icon.png" class="inline-icon" alt="菜单图标"/>{:/} 图标，然后选择 **停靠导航** 或 **取消停靠导航**。OpenSearch Dashboards 主页如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-dashboards-home.png" alt="OpenSearch Dashboards 主页" width="700">

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/alert-icon.png" class="inline-icon" alt="警告图标"/>{:/} **注意**<br>在开始之前，请确保你已安装 OpenSearch 和 OpenSearch Dashboards。有关安装和配置的信息，请参阅[安装和配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/) 和[安装和配置 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/)。
{: .note}

## 添加示例数据

以下教程使用 [**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory) 数据集。
{: .note}

要添加示例数据，请按照以下步骤操作：

1. 在 OpenSearch Dashboards **主页**上，选择 **添加示例数据**。或者，在右上角工具栏上选择 **添加数据**。
2. 在 **添加示例数据** 页面上，选择要添加到 Dashboards 的数据集。下图显示了可用的示例数据集。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/add-sample-data-2.png" alt="添加示例数据窗口" width="700">

## 使用 Discover 应用程序

使用 [**Discover**]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)，你可以：

- 选择要分析的数据，设置该数据的时间范围，使用 [Dashboards 查询语言 (DQL)]({{site.url}}{{site.baseurl}}/dashboards/dql/) 搜索它，并过滤结果。
- 通过查询和过滤来分析数据，在表格中查看结果，并检查文档。
- 创建直方图以显示数据的分布。

按照以下步骤使用 Discover 工具：

1. 从 OpenSearch Dashboards 导航菜单中，选择 **Discover**。
2. 在 **Discover** 页面上，从左上角的下拉菜单中选择索引模式 `opensearch_dashboards_sample_data_flights`。
3. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/calendar-oui.png" class="inline-icon" alt="日历图标"/>{:/} 图标，将[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)从默认的 **最近 15 分钟** 更改为 **最近 7 天**。
4. 在 DQL 搜索栏中，输入 `FlightDelay:true AND DestCountry: US AND FlightDelayMin >= 60` 并选择 **更新**。将显示延误 60 分钟或更长时间的美国航班结果。
5. 通过从 DQL 搜索栏选择 **添加过滤器**，然后从 **编辑过滤器** 弹出窗口中的下拉列表中选择 **字段**、**运算符** 和 **值** 来过滤数据。例如，选择 `FlightDelayType`、**是** 和 **Weather Delay**。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/opensearch-dashboards-discover.png" alt="步骤 1 至 6 的 Discover 输出" width="700">

## 使用 Dashboards 应用程序

使用 **Dashboards**，你可以：

- 在单个视图中显示数据。
- 构建动态仪表板。
- 创建和共享报告。
- 嵌入分析以区分你的应用程序。

**Dashboards** 应用程序创建和存储从数据生成的可视化。按照以下步骤使用该应用程序：

1. 在 OpenSearch Dashboards **主页**上，选择 **Dashboards**。将出现从示例数据生成的仪表板列表。
2. 在搜索工具栏中，搜索并选择 **[Flights] Global Flight Dashboard**。你将看到预加载了可视化的仪表板，包括图表、地图和数据表。
3. 要向仪表板添加其他面板，请选择 **编辑** 按钮，然后从工具栏中选择 **添加**。**添加面板** 窗口将打开。
4. 在 **添加面板** 窗口的搜索工具栏中，搜索并选择现有面板 **[Flights] Delay Buckets**。弹出消息确认你已添加面板。
5. 选择关闭 `x` 以退出 **添加面板** 窗口。
6. 新添加的面板现在显示在仪表板上。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/add-panel2.png" alt="添加面板教程屏幕视图" width="700">

有关使用特定数据可视化类型（如 VisBuilder）的信息，请转到[构建数据可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)。有关在 **可观测性** 中使用仪表板和可视化的信息，请转到[可观测性]({{site.url}}{{site.baseurl}}/observing-your-data/)。
{: .note}

### 使用仪表板与数据交互

交互式仪表板允许你更深入地分析数据并以多种方式过滤它。使用 **Dashboards**，你可以使用仪表板级别的过滤器直接与数据交互。

使用 **[Flights] Global Flight Dashboard** 仪表板，按照以下步骤进一步分析和过滤示例航班数据：

1. 在 **[Flights] Airline Carrier** 面板上，选择 **OpenSearch-Air**。仪表板会自动更新。
2. 选择 **保存** 以保存仪表板。

或者，你可以按照以下步骤使用仪表板工具栏应用过滤器：

1. 在仪表板工具栏中，选择 **添加过滤器**。
2. 从 **字段**、**运算符** 和 **值** 下拉列表中，分别选择 **Carrier**、**是** 和 **OpenSearch-Air**，如下图所示。
3. 选择 **保存**。仪表板会自动更新。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}//images/<insert image>" alt="仪表板教程面板视图截图" width="700">

## 打开或关闭深色模式

更改 Dashboards 主题需要管理员权限。如果你是管理员，请按照以下步骤操作：

1. 导航到 **管理** > **Dashboards 管理** > **高级设置**。
2. 向下滚动到 **外观** 部分并找到 **深色模式** 选项。
3. 使用切换开关为 Dashboards 实例的所有用户打开或关闭深色模式，如以下步骤后的图像所示。
4. 选择 **保存更改** 按钮，然后选择 **重新加载** 按钮。更新的主题将立即应用。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/dark-mode.png" alt="深色模式视图" width="700">

## 后续步骤

- 转到[构建数据可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)以了解更多关于 Dashboards 数据可视化的信息。
- 转到[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/quickstart-dashboards/)以了解更多关于创建仪表板的信息。
- 转到[分析数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)以了解更多关于使用 Dashboards 分析数据的信息。
- 转到[摄取 API]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/index/) 和[摄取管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/)以了解更多关于使用 OpenSearch 进行数据摄取的信息。
