---
layout: default
title: 工作负载类型
nav_order: 20
has_children: true
has_toc: false
---

# 工作负载类型

[`opensearch-benchmark-workloads`](https://github.com/opensearch-project/opensearch-benchmark-workloads) 存储库包含可以针对您的集群运行的预打包工作负载。本页介绍每个工作负载的数据、集群要求和查询类型。要确定哪个适合您的集群,请参阅[选择工作负载]({{site.url}}{{site.baseurl}}/benchmark/choosing-a-workload/)。

## 通用搜索用例:`nyc_taxis`

对于为通用搜索用例构建的基准测试集群,请从 [nyc_taxis](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/nyc_taxis) 工作负载开始。它包含以下内容:

- **数据类型**:2015 年纽约市黄色出租车的乘车数据。
- **集群要求**:适用于中小型集群。

此工作负载测试以下查询和搜索功能:

- 范围查询
- 对各种字段的术语查询
- 地理距离查询
- 聚合

## 向量数据:`vectorsearch`

[`vectorsearch`](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/vectorsearch) 工作负载旨在对向量搜索功能(包括性能和准确性)进行基准测试。它包含以下内容:

- **数据类型**:高维向量数据,通常表示文本或图像的嵌入。
- **集群要求**:需要启用了[向量搜索功能]({{site.url}}{{site.baseurl}}/vector-search/)的集群。

此工作负载测试以下查询和搜索功能:

- k-NN 向量搜索
- 结合向量相似性和元数据过滤的混合搜索
- 高维向量数据的索引性能

有关支持的参数、测试程序和示例结果,请参阅[向量搜索工作负载]({{site.url}}{{site.baseurl}}/benchmark/workloads/vectorsearch/)。

## 综合搜索解决方案:`big5`

[big5](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/big5) 工作负载是一个综合基准测试套件,用于测试搜索引擎性能的各个方面,包括跨多个用例的整体搜索引擎性能。它包含以下内容:

- **数据类型**:混合不同数据类型,包括文本、数字和结构化数据。
- **集群要求**:适用于中型到大型集群,因为它旨在对各种组件进行压力测试。

此工作负载测试以下查询和搜索功能:

- 全文搜索性能
- 聚合性能
- 复杂的布尔查询
- 排序和分页
- 各种数据类型的索引性能

## Percolator 查询:`percolator`

[percolator](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/percolator) 工作负载旨在测试 `percolator` 查询类型的性能。它包含以下内容:

- **数据类型**:一组存储的查询和要与这些查询匹配的文档。
- **集群要求**:适用于大量使用 [percolator]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/percolator/) 功能的集群。

此工作负载测试以下查询和搜索功能:

- 存储查询的索引性能
- percolator 查询的匹配性能
- 随着存储查询数量增加的可扩展性

## 日志数据:`http_logs`

对于使用日志数据进行索引和搜索的基准测试集群,请使用 [http_logs](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/http_logs) 工作负载。它包含以下内容:

- **数据类型**:来自 1998 年世界杯网站的 HTTP 访问日志。
- **集群要求**:适用于针对时间序列数据和日志分析优化的集群。

此工作负载测试以下查询和搜索功能:

- 时间范围查询
- 对 `status-code` 或 `user-agent` 等字段的术语查询
- 请求计数和平均响应大小等指标的聚合
- 对 `ip-address` 等字段的基数聚合。

## 后续步骤

- 要将这些工作负载与集群的用例进行比较,请参阅[选择工作负载]({{site.url}}{{site.baseurl}}/benchmark/choosing-a-workload/)。
- 要为没有预打包工作负载匹配的数据构建工作负载,请参阅[创建自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)。
