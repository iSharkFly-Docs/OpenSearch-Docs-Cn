---
layout: default
title: 分析数据
nav_order: 20
has_children: true
redirect_from: 
  - /dashboards/discover/index-discover/
---

# 分析数据

要在 OpenSearch 中分析数据并可视化关键指标，你可以使用 OpenSearch Dashboards 中的 **Discover** 应用程序。以下图像显示了 **Discover** 中数据分析的示例。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/discover.png" alt="Discover 默认页面" width="700">

## 入门

在本教程中，你将学习如何使用 **Discover** 来：

- 添加数据。
- 解释和可视化数据。
- 分享数据发现。
- 设置警报。

在开始之前，请确保你：

- 安装 [OpenSearch Dashboards](https://opensearch.org/downloads.html)。
- 将示例数据添加到 OpenSearch 或导入你自己的数据。转到 [OpenSearch Dashboards 快速入门指南]({{site.url}}{{site.baseurl}}/dashboards/quickstart/)了解如何添加示例数据集。转到[管理索引]({{site.url}}{{site.baseurl}}/im-plugin/index/)了解如何导入你自己的数据。
- 对 [OpenSearch 文档和索引]({{site.url}}{{site.baseurl}}/im-plugin/index/)有基本的了解。
  
## 定义搜索

要定义搜索，请按照以下步骤操作：

1. 在 OpenSearch Dashboards 导航菜单上，选择 **Discover**。
2. 选择你要处理的数据。在本例中，从左上角的下拉菜单中选择 `opensearch_dashboards_sample_data_flights`。
3. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/calendar-oui.png" class="inline-icon" alt="日历图标"/>{:/} 图标以更改搜索的时间范围，然后选择 **刷新**。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/define-search.png" alt="Discover 界面显示最近 7 天航班示例数据的搜索" width="700">

## 分析文档表

在 OpenSearch 中，文档表存储非结构化数据。在文档表中，每行代表一个文档，每列包含文档属性。

要检查文档属性，请按照以下步骤操作：

1. 从数据表的左列，选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/inspect-icon.png" class="inline-icon" alt="检查图标"/>{:/} 图标以打开 **文档详情** 窗口。选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/minimize-icon.png" class="inline-icon" alt="最小化图标"/>{:/} 图标以关闭 **文档详情** 窗口。
2. 检查元数据。你可以在 **表格** 和 **JSON** 选项卡之间切换，以你喜欢的格式查看数据。
3. 选择 **查看周围文档** 以查看当前文档之前或之后的其他日志条目的数据，或选择 **查看单个文档** 以查看特定的日志条目。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/doc-details.png" alt="文档属性" width="700">

要在文档表中添加或删除字段，请按照以下步骤操作：

1. 查看 **可用字段** 下列出的数据字段，然后选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/plus-icon.png" class="inline-icon" alt="加号图标"/>{:/} 图标以将所需字段添加到文档表。该字段将自动添加到 **已选字段** 和文档表中。在此示例中，选择字段 `Carrier`、`AvgTicketPrice` 和 `Dest`。
2. 选择 **排序字段** > **选择要排序的字段**。将选定的字段拖放到所需的排序顺序中。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/add-data-fields.png" alt="添加和删除数据字段" width="700">

## 搜索数据

你可以使用搜索工具栏输入 [DQL]({{site.url}}{{site.baseurl}}/dashboards/discover/dql/) 或[查询字符串]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)查询。搜索工具栏最适合基本查询；要获得完整的查询和过滤功能，请在[开发工具控制台]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index-dev/)中使用[查询领域特定语言 (DSL)]({{site.url}}{{site.baseurl}}/query-dsl/index/)。

有关更多信息，请参阅 [Discover 和 Dashboard 搜索工具栏]({{site.url}}{{site.baseurl}}/dashboards/index/#discover-and-dashboard-search-bar)。

## 过滤数据

过滤器允许你通过指定某些条件来缩小查询结果的范围。你可以按字段、值或范围进行过滤。**添加过滤器** 弹出窗口会建议可用的字段和运算符。

要过滤数据，请按照以下步骤操作：

1. 在 DQL 搜索栏下，选择 **添加过滤器**。
2. 从 **字段**、**运算符** 和 **值** 下拉列表中选择所需的选项。例如，选择 `Cancelled`、`是` 和 `true`。
3. 选择 **保存**。
4. 要删除过滤器，请选择过滤器名称右侧的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="叉号图标"/>{:/} 图标。

结果视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/discover-filter.png" alt="可视化数据发现界面" width="700"/>

## 保存搜索

要保存搜索（包括查询文本、过滤器和当前数据视图），请按照以下步骤操作：

1. 在右上角工具栏上选择 **保存**。
2. 添加标题，然后选择 **保存**。
3. 在右上角工具栏上选择 **打开** 以访问已保存的搜索。

## 可视化数据发现

要可视化数据发现，请按照以下步骤操作：

1. 选择要可视化的字段右侧的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/inspect-icon.png" class="inline-icon" alt="检查图标"/>{:/} 图标。

   结果视图如下图所示。
   
   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/visualize-discover.png" alt="可视化数据发现界面" width="700"/>

2. 选择 **可视化** 按钮。当 **Visualize** 应用程序启动时，会出现一个可视化图表。

   结果视图如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/visualization-flight.png" alt="航班示例数据字段目的地的数据可视化" width="700"/>

## 设置警报

设置警报以在数据超过指定阈值时通知你。转到[警报仪表板和可视化]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/dashboards-alerting/)了解如何创建和管理警报。
