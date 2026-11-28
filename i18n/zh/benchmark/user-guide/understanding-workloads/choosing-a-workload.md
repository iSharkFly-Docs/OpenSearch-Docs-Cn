---
layout: default
title: 选择工作负载
nav_order: 20
grand_parent: 用户指南
parent: 理解工作负载
---

# 选择工作负载

[opensearch-benchmark-workloads](https://github.com/opensearch-project/opensearch-benchmark-workloads) 仓库包含一个工作负载列表，你可以使用它们来运行基准测试。使用与你的集群用例相似的工作负载可以在评估集群性能时节省你的时间和精力。

例如，假设你是一家网约车公司的系统架构师。作为一家网约车公司，你收集并存储基于行程时间、位置和每次行程相关的其他数据。与其构建自定义工作负载并使用你自己的数据（这需要额外的时间、精力和成本），你可以使用 [nyc_taxis](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/nyc_taxis) 工作负载对集群进行基准测试，因为工作负载中的数据与你收集的数据相似。

## 选择工作负载的标准

在决定哪个工作负载最适合对你的集群进行基准测试时，请考虑以下标准：

- 集群的用例。
- 你的集群使用的数据类型与工作负载中包含的文档数据结构的比较。每个工作负载都包含一个示例文档，以便你可以比较数据类型，或者你可以在 `index.json` 文件中查看索引映射和数据类型。
- 集群中最常用的查询类型。`operations/default.json` 文件包含有关查询类型和工作负载操作的信息。

## 通用搜索集群

对于为通用搜索用例构建的集群进行基准测试，请从 `[nyc_taxis]`(https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/nyc_taxis) 工作负载开始。此工作负载包含 2015 年纽约市黄色出租车行程的数据。

## 日志数据

对于为日志数据索引和搜索构建的集群进行基准测试，请使用 [`http_logs`](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/http_logs) 工作负载。此工作负载包含 1998 年世界杯的数据。
