---
layout: default
title: 比较搜索结果
nav_order: 11
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
---

# 比较搜索结果

在 OpenSearch Dashboards 中比较搜索结果（也称为_成对实验_）允许您比较多个搜索配置的结果。使用此工具可帮助评估在将不同搜索配置应用于查询时结果如何变化。

例如，您可以查看应用以下查询更改之一时结果如何变化：

- 对字段使用不同的权重
- 不同的词干提取或词形还原策略
- Shingling

## 比较单个查询的搜索结果

用于比较单个查询搜索结果的 UI 允许您为单个查询定义两种不同的搜索配置，以便并排查看和比较结果。具体来说，您可以确定结果列表中包含多少共享和唯一文档以及它们的位置如何变化，如下图所示。

![比较搜索结果]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/comparing_search_results.png)

有关使用单个查询的搜索结果比较工具的更多信息，请参阅[比较单个查询]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/compare-search-results/)。

## 比较查询集的搜索结果

通常，查看两个配置的搜索结果更改是测试过程的第一步。然后，您可以在搜索相关性工作台中从一个查询扩展到多个查询。您可以将查询分组到查询集中，创建[搜索配置]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/)，并通过查看所有查询的聚合指标来大规模比较搜索结果，如下图所示。

![比较搜索结果]({{site.url}}{{site.baseurl}}/images/search-relevance-workbench/comparing-search-results-query-sets.png)

有关使用查询集的搜索结果比较工具的更多信息，请参阅[比较单个查询]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/compare-query-sets/)。
