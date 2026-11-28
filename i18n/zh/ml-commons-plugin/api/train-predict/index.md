---
layout: default
title: 训练和预测 API
parent: ML Commons API
has_children: true
has_toc: false
nav_order: 30
---

# 训练和预测 API

ML Commons API 允许您同步和异步训练机器学习（ML）算法，使用训练好的模型进行预测，以及使用相同的数据集进行训练和预测。

要通过 API 训练任务，需要三个输入：

- 算法名称：必须是 [FunctionName](https://github.com/opensearch-project/ml-commons/blob/1.3/common/src/main/java/org/opensearch/ml/common/parameter/FunctionName.java) 之一。这决定了 ML 引擎运行哪种算法。要添加新函数，请参阅[如何添加新函数](https://github.com/opensearch-project/ml-commons/blob/main/docs/how-to-add-new-function.md)。
- 模型超参数：调整这些参数以提高模型准确性。
- 输入数据：训练 ML 模型或将 ML 模型应用于预测的数据。您可以通过两种方式输入数据：对索引进行查询或使用数据框。

ML Commons 支持以下训练和预测 API：

- [训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)
- [预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)
- [训练和预测]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train-and-predict/)
