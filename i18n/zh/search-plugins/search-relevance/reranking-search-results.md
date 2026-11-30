---
layout: default
title: 重排序搜索结果
parent: 优化搜索质量
has_children: true
nav_order: 50
---

# 重排序搜索结果
**2.12 版本引入**
{: .label .label-purple }

您可以使用 [`rerank` 处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/rerank-processor/)重排序搜索结果以提高搜索相关性。要实现重排序，您需要配置一个在搜索时运行的[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)。搜索管道拦截搜索结果并对其应用 `rerank` 处理器。`rerank` 处理器评估搜索结果并根据新分数对其进行排序。

您可以通过以下方式重排序结果：

- [使用交叉编码器模型]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-cross-encoder/)
- [按文档字段]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field/)
- [使用交叉编码器按字段]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field-cross-encoder/)
- [使用延迟交互模型按字段]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field-late-interaction/)

有关使用托管在 Amazon Bedrock、Amazon SageMaker 和 Cohere 上的模型重排序结果的教程，请参阅[重排序搜索结果教程]({{site.url}}{{site.baseurl}}/tutorials/reranking/)。

## 代理搜索中的重排序

如果您使用代理搜索，请参阅[重排序代理搜索结果]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/rerank-agentic-search-results/)以了解在代理搜索管道中重排序搜索结果的信息。

## 一起使用重排序和归一化处理器

当您将重排序处理器与[归一化处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/normalization-processor/)和混合查询一起使用时，重排序处理器会更改最终的文档分数。这是因为重排序处理器在搜索管道中的归一化处理器之后运行。
{: .note}

处理顺序如下：

- 归一化处理器：此处理器根据配置的归一化方法对文档分数进行归一化。有关更多信息，请参阅[归一化处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/normalization-processor/)。
- 重排序处理器：归一化后，重排序处理器进一步调整文档分数。此调整可能会显著影响搜索结果的最终排序。

此处理顺序具有以下含义：

- 分数修改：重排序处理器修改最初由归一化处理器调整的分数，可能导致与最初预期不同的排名结果。
- 混合查询：在混合查询的上下文中（其中组合了多种类型的查询和评分机制），此行为特别值得注意。来自初始查询的组合分数首先被归一化，然后被重排序，从而产生两阶段的分数修改。
