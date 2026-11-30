---
layout: default
title: 提示和最佳实践
nav_order: 45
parent: 合成数据生成
grand_parent: 附加功能
---

# 提示和最佳实践

以下提示可帮助您高效生成合成数据并在过程中监控性能。

### 可视化生成

生成的 URL 会打开一个 [Dask 仪表板](https://docs.dask.org/en/latest/dashboard.html),该仪表板可视化数据生成过程。您可以监控每个工作进程的 CPU 和内存使用情况,并查看生成工作流程的 CPU 火焰图。这有助于跟踪资源使用情况并优化性能,特别是在使用[自定义 Python 模块]({{site.url}}{{site.baseurl}}/benchmark/features/synthetic-data-generation/custom-logic-sdg/)时。

### 使用默认设置

我们建议从默认的合成数据生成设置开始。这些指南可帮助您选择适当的设置,以实现高效可靠的合成数据生成:

* 将工作进程数设置为**不超过负载生成主机上的 CPU 数量**。
* 使用**每块 10,000 个文档**的块大小。
* 根据需要调整 `max_file_size_gb` 设置,以控制写入每个生成文件的数据量。
