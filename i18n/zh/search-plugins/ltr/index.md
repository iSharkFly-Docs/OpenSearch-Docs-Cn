---
layout: default
title: 学习排序
parent: 优化搜索质量
nav_order: 40
has_children: true
has_toc: false
redirect_from:
  - /search-plugins/ltr/
---

<!-- vale off -->
# 学习排序
<!-- vale on -->

OpenSearch 的学习排序插件使您能够使用机器学习（ML）和行为数据来微调文档的相关性。它使用来自 [XGBoost](https://xgboost.ai/) 和 [RankLib](https://lemurproject.org/ranklib.php) 库的模型。这些模型对搜索结果进行重新评分，考虑查询相关特征，例如点击数据或字段匹配，这可以进一步提高相关性。

当在一般意义上使用该术语时，术语_学习排序_在整个 OpenSearch 文档中缩写为 LTR。有关插件开发人员文档，请参阅 [`opensearch-learning-to-rank-base`](https://github.com/opensearch-project/opensearch-learning-to-rank-base)。
{: .note} 

## 入门

以下资源可以帮助您入门：

- 如果您是 LTR 的新手，请从 [ML 排序核心概念]({{site.url}}{{site.baseurl}}/search-plugins/ltr/core-concepts/)文档开始。
- 有关快速介绍，请参阅 [hello-ltr](https://github.com/o19s/hello-ltr) 中的演示。
- 如果您熟悉 LTR，请从[插件范围]({{site.url}}{{site.baseurl}}/search-plugins/ltr/fits-in/)文档开始。

## 核心概念和设置

在实施 LTR 之前，请熟悉基础概念和架构：

- [ML 排序核心概念]({{site.url}}{{site.baseurl}}/search-plugins/ltr/core-concepts/)：了解学习排序背后的基本概念。
- [插件范围]({{site.url}}{{site.baseurl}}/search-plugins/ltr/fits-in/)：了解 LTR 如何与您的 OpenSearch 基础设施集成。

## 特征工程和模型开发

使用以下工作流创建和训练您的排序模型：

- [特征工程]({{site.url}}{{site.baseurl}}/search-plugins/ltr/feature-engineering/)：为您的排序模型设计有效的特征。
- [使用特征]({{site.url}}{{site.baseurl}}/search-plugins/ltr/working-with-features/)：创建和管理特征集。
- [记录特征分数]({{site.url}}{{site.baseurl}}/search-plugins/ltr/logging-features/)：收集用于模型训练的特征数据。
- [上传训练模型]({{site.url}}{{site.baseurl}}/search-plugins/ltr/training-models/)：构建和训练您的排序模型。

## 部署和高级主题

训练模型后，将它们部署到生产环境并探索高级功能：

- [使用 LTR 优化搜索]({{site.url}}{{site.baseurl}}/search-plugins/ltr/searching-with-your-model/)：在生产搜索中部署模型。
- [高级功能]({{site.url}}{{site.baseurl}}/search-plugins/ltr/advanced-functionality/)：探索高级 LTR 功能和技术。
- [常见问题]({{site.url}}{{site.baseurl}}/search-plugins/ltr/faq/)：常见问题和故障排除。
