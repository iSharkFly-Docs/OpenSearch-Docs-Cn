---
layout: default
title: 查询分析器
parent: 使用开发工具
grand_parent: 探索数据
nav_order: 30
---

# 查询分析器

使用开发工具中的**查询分析器**选项卡来测量搜索查询的每个组件运行需要多长时间。查询分析器使用 [Profile API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/profile/) 运行您的查询，并以可视化形式呈现结果，以便您可以识别消耗最多时间的查询和聚合。

当您打开查询分析器时，编辑器包含以下默认查询，其中包含 `profile` 参数，如下图所示。

![查询分析器默认查询]({{site.url}}{{site.baseurl}}/images/dev-tools/query-profiler-default.png)

当您选择**可视化分析**时，即使您的查询不包含 `profile` 参数，查询分析器也会收集分析数据。要在响应窗格中包含分析数据，请在查询中保留 `"profile": true`。
{: .note}

## 前提条件

此页面上的示例使用**示例电商订单**数据集。如果您使用 OpenSearch Dashboards 的本地安装并且尚未添加示例数据，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 分析查询

要分析查询，请执行以下步骤:

1. 导航到**开发工具**并在页面顶部选择**查询分析器**。
1. 用要分析的查询替换编辑器窗格中的默认查询。例如，输入以下查询，该查询搜索示例电商数据并计算平均订单总额和按客户性别的细分:

   ```json
   GET opensearch_dashboards_sample_data_ecommerce/_search
   {
     "profile": true,
     "query": {
       "bool": {
         "must": [
           { "match": { "category": "Clothing" } },
           { "match": { "manufacturer": "Elitelligence" } }
         ],
         "filter": [
           { "range": { "taxful_total_price": { "gte": 50 } } }
         ]
       }
     },
     "aggs": {
       "avg_price": {
         "avg": { "field": "taxful_total_price" }
       },
       "by_gender": {
         "terms": { "field": "customer_gender" }
       }
     }
   }
   ```
   {% include copy-curl.html %}

1. 选择播放图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dev-tools/play-icon.png" class="inline-icon" alt="播放图标"/>{:/}) 或按 `Ctrl/Cmd+Enter` 运行查询。OpenSearch 在右窗格中显示响应。
1. 选择**可视化分析**。

要恢复默认查询并清除结果，请选择播放图标旁边的重置图标。

## 查看分片时间

**分析结果**部分列出了处理查询的分片，以及每个分片的**搜索时间**和**聚合时间**，如下图所示。

![查询分析器分片结果]({{site.url}}{{site.baseurl}}/images/dev-tools/query-profiler-results.png)

条形颜色表示每个分片消耗的最大时间百分比:

- 绿色: 50% 或更少(低)
- 橙色: 51--80%(中)
- 红色: 超过 80%(高)

要更改这些百分比，请选择图例旁边的齿轮图标并更新**红色 (>80%)** 和**橙色 (>50%)** 阈值。要恢复默认值，请选择**重置为默认值**。

您还可以在此部分执行以下操作:

- 要查找特定分片，请在**搜索分片**字段中输入其名称。
- 要按聚合时间而不是搜索时间对列表进行排序，请选择**排序方式: 搜索时间**，然后选择**排序方式: 聚合时间**。
- 要更改显示的分片数量，请选择**每页行数**。

## 查看查询时间

选择一个分片以显示其查询细分。左窗格包含**搜索**选项卡和**聚合**选项卡，每个选项卡列出在该分片上运行的组件以及每个组件花费的时间。选择组件旁边的箭头以展开其子查询。

选择一个组件以显示其详细信息，如下图所示。

![查询分析器操作细分]({{site.url}}{{site.baseurl}}/images/dev-tools/query-profiler-breakdown.png)

详细信息窗格包含以下信息:

- 组件名称、它重写到的 Lucene 查询以及**总时间**。
- **查询层次结构**: 查询及其子查询的层次结构，以及每个查询占总时间的百分比。
- **操作细分**: 组件执行的低级 Lucene 操作，如 `Create Weight`、`Build Scorer` 和 `Next Doc`，包括每个操作的时间(以纳秒为单位)和运行次数。

要在操作细分的图表视图和表格视图之间切换，请选择**操作细分**标题右侧的**可视化细分**或**原始数据**图标。

## 导入和导出分析结果

要保存分析结果，请从顶部菜单中选择**导出 JSON**。查询分析器将结果下载为 `profile.json` 文件。

要加载查询或之前保存的分析，请从顶部菜单中选择**导入**，在**导入到**中选择以下选项之一，选择文件，然后选择**导入**:

- **搜索查询**: 将搜索查询加载到编辑器窗格中。
- **分析 JSON**: 加载分析结果并显示可视化，而不运行查询。

## 更新查询分析器设置

要更新您的首选项，请从顶部菜单中选择**设置**。您可以配置以下设置:

- **字体大小**: 设置编辑器字体大小。
- **自动换行**: 换行超出编辑器宽度的行。

要查看查询分析器的帮助，请从顶部菜单中选择**帮助**。

## 后续步骤

- 有关查询分析器使用的 API 的信息，请参阅 [Profile API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/profile/)。
- 有关编写查询的信息，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。
