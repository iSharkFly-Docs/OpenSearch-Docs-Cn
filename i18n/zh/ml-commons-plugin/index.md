---
layout: default
title: 机器学习
nav_order: 1
has_children: false
has_toc: false
nav_exclude: true
permalink: /ml-commons-plugin/
redirect_from: 
  - /ml-commons-plugin/index/
---

# 机器学习

[ML Commons 插件](https://github.com/opensearch-project/ml-commons/)在 OpenSearch 中提供机器学习（ML）功能。

## 集成机器学习模型

对于基于机器学习模型的搜索，您可以使用 OpenSearch 提供的预训练模型，将自己的模型上传到 OpenSearch 集群，或者连接到托管在外部平台上的基础模型。在 OpenSearch 2.9 及更高版本中，您可以在单个集群中同时集成本地模型和外部模型。

更多信息，请参阅[集成机器学习模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/)。

## 在 OpenSearch Dashboards 中管理机器学习模型

机器学习集群的管理员可以使用 OpenSearch Dashboards 来查看和管理集群内运行的机器学习模型的状态。更多信息，请参阅[在 OpenSearch Dashboards 中管理机器学习模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/ml-dashboard/)。

## 算法支持

ML Commons 支持各种算法来帮助训练机器学习模型，以及进行预测或在没有模型的情况下测试数据驱动的预测。更多信息，请参阅[支持的算法]({{site.url}}{{site.baseurl}}/ml-commons-plugin/algorithms/)。

## ML Commons API

ML Commons 提供了自己的一套 REST API。更多信息，请参阅 [ML Commons API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/index/)。
