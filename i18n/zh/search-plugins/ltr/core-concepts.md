---
layout: default
title: ML 排序核心概念
nav_order: 10
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# ML 排序核心概念

本指南面向有兴趣将机器学习（ML）排序功能添加到其 OpenSearch 系统的 OpenSearch 开发人员和数据科学家。

## 什么是 LTR

学习排序（LTR）将 ML 应用于搜索相关性排序。这与其他经典 ML 问题不同，例如以下问题：

- **回归：**目标是预测一个变量，例如股票价格，作为已知信息（例如员工数量或收入）的函数。输出是一个直接预测。
- **分类：**目标是将实体分类为预定义的类别，例如盈利或不盈利。输出是一个类别。

LTR 的目标不是做出直接预测，而是学习一个函数（`f`），该函数可以按照最符合您对给定查询的相关性感知的顺序对文档进行排序。输出 `f` 不代表字面值，而是对文档相对有用性的预测。

有关 LTR 的全面信息，请参阅[搜索与其他机器学习问题有何不同？](http://opensourceconnections.com/blog/2017/08/03/search-as-machine-learning-prob/)和[什么是学习排序？](http://opensourceconnections.com/blog/2017/02/24/what-is-learning-to-rank/)。

## 使用判断列表定义理想排序

判断列表，也称为黄金集，提供了一种为关键字搜索对单个搜索结果进行评分的方法。这些列表根据您的期望表达搜索结果的理想排序。

例如，使用 [GitHub 上的演示](http://github.com/opensearch-project/opensearch-learning-to-rank-base/tree/main/demo/)，在搜索 `Rambo` 时，判断列表可能如下所示：

```
grade,keywords,movie
4,Rambo,First Blood     # 完全相关
4,Rambo,Rambo
3,Rambo,Rambo III       # 相当相关
3,Rambo,Rambo First Blood Part II
2,Rambo,Rocky           # 切线相关
2,Rambo,Cobra
0,Rambo,Bambi           # 完全不相关...
0,Rambo,First Daughter
```

此判断列表建立了查询 `Rambo` 的搜索结果的理想排序。然后可以使用诸如[归一化折损累积增益（NDCG）](https://en.wikipedia.org/wiki/Discounted_cumulative_gain)和[期望倒数排名（ERR）](https://dl.acm.org/doi/abs/10.1145/1645953.1646033)等指标来评估实际搜索结果与此理想排序的匹配程度。

排序函数 `f` 旨在生成与判断列表密切对齐的结果，在各种训练查询中最大化质量指标。这确保了最有用的搜索结果。

## 将特征理解为相关性的构建块

排序函数 `f` 使用输入变量来得出预测输出。例如，在股票价格预测中，输入变量可能包括公司特定数据，例如员工数量和收入。同样，在搜索相关性中，预测模型必须利用表征文档、查询及其关联的特征，例如查询关键字在字段中的[词频-逆文档频率（TF-IDF）](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)分数。

同样，在搜索电影的上下文中，排序函数必须使用相关特征来确定最相关的结果。这些特征可能包括：

- 搜索关键字是否以及在何种程度上与标题字段匹配，例如 `titleScore`。
- 搜索关键字是否以及在何种程度上与描述字段匹配，例如 `descScore`。
- 电影的受欢迎程度，例如 `popularity`。
- 电影的评分，例如 `rating`。
- 搜索期间使用的关键字数量，例如 `numKeywords`。

排序函数将变为 `f(titleScore, descScore, popularity, rating, numKeywords)`。目标是以最大化搜索结果有用的可能性的方式使用特征。

例如，在 `Rambo` 用例中，直觉上 `titleScore` 会很重要。然而，对于排名第一的电影 _First Blood_，关键字 `Rambo` 可能只在描述中提到。在这种情况下，`descScore` 将变得相关。此外，`popularity` 和 `rating` 特征可以帮助区分续集和原作。如果现有特征不适用于此目的，则可以引入新特征 `isSequel`。然后可以使用这个新特征来做出更好的排序决策。

选择和实验特征是 LTR 的基础。使用无法帮助预测目标变量模式的特征可能导致不令人满意的搜索体验，遵循适用于任何 ML 问题的"垃圾进，垃圾出"原则。

## 通过记录特征完成训练集

当您有一组定义的特征时，下一步是用每个特征的值注释判断列表。这些值在训练过程开始时使用。例如，考虑以下判断列表：

```
grade,keywords,movie
4,Rambo,First Blood
4,Rambo,Rambo
3,Rambo,Rambo III
...
```

要完成训练集，请添加以下特征：

```
grade,keywords,movie,titleScore,descScore,popularity,...
4,Rambo,First Blood,0.0,21.5,100,...
4,Rambo,Rambo,42.5,21.5,95,...
3,Rambo,Rambo III,53.1,40.1,50,...
```

`titleScore` 表示文档标题字段中 `Rambo` 关键字的相关性分数，依此类推。

许多 LTR 模型熟悉支持向量机排序（SVMRank）引入的文件格式，这是一种早期的 LTR 方法。在这种格式中，查询被赋予 ID，实际文档标识符可以从训练过程中删除。特征从 `1` 开始用序数标记。对于前面的示例，文件格式将是：

```
4   qid:1   1:0.0   2:21.5  3:100,...
4   qid:1   1:42.5  2:21.5  3:95,...
3   qid:1   1:53.1  2:40.1  3:50,...
...
```

在实际系统中，您可能会记录这些值，然后稍后使用它们来注释判断列表。在其他情况下，判断列表可能来自用户分析，因此在与搜索应用程序交互时记录特征值。有关更多信息，请参阅[记录特征]({{site.url}}{{site.baseurl}}/search-plugins/ltr/logging-features/)。

## 训练排序函数

以下是训练排序函数的关键考虑因素：

- **排序模型：**有几种模型可用于训练，每种模型都有优缺点：

  - **基于树的模型**（例如，LambdaMART、MART、随机森林）
    - 通常最准确。
    - 大而复杂，使它们训练成本高昂。
    - [RankLib](https://sourceforge.net/p/lemur/wiki/RankLib/) 和 [XGBoost](https://github.com/dmlc/xgboost) 等工具专注于基于树的模型。
    
  - **基于 SVM 的模型（SVMRank）**
    - 不太准确，但训练成本较低。
    - 有关更多信息，请参阅[用于排序的支持向量机](https://www.cs.cornell.edu/people/tj/svm_light/svm_rank.html)。
    
  - **线性模型**
    - 对判断列表执行基本线性回归。
    - 在示例之外往往不有用。
    - 有关更多信息，请参阅[学习排序 101 — 线性模型](http://opensourceconnections.com/blog/2017/04/01/learning-to-rank-linear-models/)。

- **模型选择：**模型的选择不仅取决于性能，还取决于您对不同方法的经验水平和熟悉程度。

## 测试：模型是否良好

在测试排序模型的质量时，请考虑以下几点：

- **判断列表限制：**判断列表不能包含模型在现实世界中可能遇到的每个可能的查询。重要的是对各种查询测试模型，以评估其超越训练数据的泛化能力。
- **过拟合：**对训练数据过拟合的模型在新的、未见过的数据上表现不佳。为了避免这种情况，请考虑执行以下操作：
  - 将一些判断列表保留为_测试集_，不在训练过程中使用。
  - 评估模型在测试集上的性能，这反映了它在不熟悉的场景中的表现。
  - 监控_测试 NDCG_ 指标，该指标在训练模型时应保持较高。
- **时间泛化：**即使在部署模型之后，您也应该继续使用更新的判断列表测试模型的性能，以确保它不会过度拟合季节性或时间性情况。

## 现实世界的考虑

以下是使用学习排序插件的实际考虑：

- **准确的判断列表：**如何创建反映用户对搜索质量感知的判断列表？
- **衡量搜索质量：**应使用哪些指标来确定搜索结果对用户是否有用？
- **数据收集基础设施：**需要什么样的基础设施来收集和记录用户行为和特征数据？
- **模型重新训练：**如何知道模型何时需要重新训练？
- **A/B 测试：**如何将新模型与当前搜索解决方案进行比较？将使用哪些关键绩效指标（KPI）来确定搜索系统的成功？

请参阅[插件如何适应？]({{site.url}}{{site.baseurl}}/search-plugins/ltr/fits-in/)以了解更多关于学习排序插件的功能如何适应完整 LTR 系统的信息。
