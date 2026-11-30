---
layout: default
title: 选择工作负载
nav_order: 15
redirect_from:
  - /benchmark/user-guide/understanding-workloads/choosing-a-workload/
---

# 选择工作负载

[`opensearch-benchmark-workloads`](https://github.com/opensearch-project/opensearch-benchmark-workloads) 存储库包含可用于运行基准测试的工作负载列表。使用与集群用例类似的工作负载可以在评估集群性能时节省时间和精力。

例如，假设您是一家拼车公司的系统架构师。作为拼车公司，您根据行程时间、位置和每次拼车相关的其他数据收集和存储数据。您可以使用 [nyc_taxis](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/nyc_taxis) 工作负载来对集群进行基准测试，因为工作负载中的数据与您收集的数据类似，而不是构建自定义工作负载并使用自己的数据，这需要额外的时间、精力和成本。

## 选择工作负载的标准

在决定哪个工作负载最适合对集群进行基准测试时，请考虑以下标准：

- 集群的用例和集群的大小。小型集群通常包含 1--10 个节点，适用于开发环境。中型集群通常包含 11--50 个节点，用于更接近生产集群的测试环境。
- 集群使用的数据类型与工作负载中包含的文档的数据结构的比较。每个工作负载都包含一个示例文档，以便您可以比较数据类型，或者您可以在 `index.json` 文件中查看索引映射和数据类型。
- 集群内最常用的查询类型。`operations/default.json` 文件包含有关查询类型和工作负载操作的信息。有关常见操作的列表，请参阅[常见操作]({{site.url}}{{site.baseurl}}/benchmark/common-operations/)。

## 后续步骤

- 有关每个预打包工作负载的数据、集群要求和查询类型，请参阅[工作负载类型]({{site.url}}{{site.baseurl}}/benchmark/workload-types/)。
- 如果找不到适合您需求的官方工作负载，可以创建自定义工作负载。有关更多信息，请参阅[创建自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)。
