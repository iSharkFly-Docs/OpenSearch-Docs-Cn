---
layout: default
title: 探索搜索评估结果
nav_order: 65
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 探索搜索评估结果
**3.2 版本引入**
{: .label .label-purple }

除了使用 API 检索实验结果外，您还可以直观地探索结果。搜索相关性工作台附带仪表板，您可以安装这些仪表板来查看搜索评估和混合搜索优化实验结果。

## 安装仪表板

您可以通过以下方式之一安装仪表板：

* 在 **Actions** 列中，在实验概览中选择可视化图标。

* 选择实验概览右上角的 **Install Dashboards** 按钮。

![搜索相关性工作台的实验概览，包括仪表板安装选项]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/experiment_overview_dashboard_installation_options.png)

模态窗口提供为用户安装仪表板的选项。

![安装仪表板的模态窗口]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/install_dashboards_modal.png)

## 使用仪表板

安装仪表板后，在 **Actions** 列中，选择实验概览中的可视化图标。这将打开实验结果仪表板。显示的视图取决于您选择的实验类型：

* 搜索评估仪表板关注单个查询级别，并提供关于表现良好的查询和具有未开发相关性潜力的查询的洞察。

* 混合搜索仪表板概述了不同混合搜索参数配置的性能，并让您识别候选查询以进行进一步探索和实验。

### 搜索评估仪表板

搜索评估仪表板（如下图所示）聚合了所选实验中所有查询的性能指标。使用搜索评估仪表板获取整体实验性能的高级视图，并识别需要关注的查询。

![带可视化的搜索评估仪表板]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/search_evaluation_dashboard.png)

**Deep Dive Summary** 面板显示 NDCG、MAP、精确度和覆盖率的聚合指标（请参阅[评估搜索质量]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/)）。

**Deep Dive Query Scores** 面板显示按 NDCG 分数（从高到低）排名的单个查询性能。使用此面板识别表现最好和最差的查询。

**Deep Dive Score Densities** 面板显示指标值在查询集中的分布情况。使用此面板了解性能不佳是广泛存在还是集中在特定查询中。x 轴显示指标值，而 y 轴显示这些值出现的频率。

**Deep Dive Score Scatter Plot** 面板显示上述分布数据的交互式视图，每个查询显示为单独的点。使用此面板调查性能极端的特定查询。点在垂直方向上分散以防止重叠，同时保持与上述分布视图相同的 x 轴指标值。

### 混合搜索评估仪表板

使用混合搜索评估仪表板（如下图所示）比较实验变体并识别混合实验的最佳参数配置。

![带可视化的混合搜索优化评估仪表板]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/hybrid_search_optimizer_dashboard.png)

**Variant Performance Chart** 显示您的实验变体从最佳到最差的可视化排列（从左到右，按 NDCG 递减）。使用此图表快速识别表现最好的查询，并一目了然地查看不同参数组合的性能模式。

**Variant Performance** 面板以可排序的表格格式显示相同的变体数据，所有指标都可见。使用此面板比较变体之间的特定指标值，并通过按不同性能指标排序来自定义您的分析。要按列排序，请选择列标题。


### 自定义仪表板

仪表板作为保存的对象安装。安装后，您可以编辑仪表板或克隆并自定义它们以满足您的特定要求。

要了解如何自定义源文件，请参阅[更新默认仪表板](https://github.com/opensearch-project/dashboards-search-relevance/blob/main/DEVELOPER_GUIDE.md#updating-default-dashboards)。

### 重置仪表板

要重置仪表板，请选择实验概览右上角的 **Install Dashboards** 按钮。这将重新安装仪表板。
