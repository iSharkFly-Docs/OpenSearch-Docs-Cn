---
layout: default
title: 根因分析
nav_order: 50
parent: 性能分析器
has_children: true
redirect_from:
  - /monitoring-plugins/pa/rca/index/
---

# 根因分析

OpenSearch 性能分析器插件（PA）捕获 OpenSearch 和 JVM 活动，以及它们的低级资源使用情况（例如磁盘、网络、CPU 和内存）。基于此检测，性能分析器计算并公开诊断指标，以便管理员可以测量和了解其 OpenSearch 集群中的瓶颈。

根因分析框架（RCA）使用来自 PA 的信息，向管理员通知其集群可能遇到的性能和可用性问题的根本原因。

概括地说，该框架帮助你访问运行性能分析器的 OpenSearch 节点的数据流。你可以编写 Java 代码片段来选择你关心的流，并根据某些阈值评估流的 PA 指标。当 RCA 运行时，你可以使用 REST API 访问每个分析的状态。

要了解更多关于根因分析的信息，请参阅 [GitHub 上的仓库](https://github.com/opensearch-project/performance-analyzer-rca)。
