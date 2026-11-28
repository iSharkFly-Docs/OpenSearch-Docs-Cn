---
layout: default
title: OpenSearch Benchmark
nav_order: 1
has_children: false
nav_exclude: true
has_toc: false
permalink: /benchmark/
redirect_from:
  - /benchmark/index/
---

# OpenSearch Benchmark

OpenSearch Benchmark 是由 [OpenSearch 项目](https://github.com/opensearch-project)提供的宏基准测试工具。你可以使用 OpenSearch Benchmark 从 OpenSearch 集群收集性能指标，用于多种目的，包括：

- 跟踪 OpenSearch 集群的整体性能。
- 为决定何时将集群升级到新版本提供参考。
- 确定工作流程的更改（例如修改映射或查询）可能如何影响你的集群。

OpenSearch Benchmark 可以直接安装在运行 Linux 或 macOS 的兼容主机上。你也可以在任何兼容主机上的 Docker 容器中运行 OpenSearch Benchmark。有关更多信息，请参阅[安装 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/installing-benchmark/)。

下图展示了 OpenSearch Benchmark 在本地主机上运行时的工作方式：

![Benchmark 工作流程]({{site.url}}{{site.baseurl}}/images/benchmark/OSB-workflow.png)。

OpenSearch Benchmark 文档分为五个部分：

- [快速入门]({{site.url}}{{site.baseurl}}/benchmark/quickstart/)：了解如何快速运行和安装 OpenSearch Benchmark。
- [用户指南]({{site.url}}{{site.baseurl}}/benchmark/user-guide/index/)：深入了解 OpenSearch Benchmark 如何帮助你跟踪集群的性能。
- [教程]({{site.url}}{{site.baseurl}}/benchmark/tutorials/index/)：使用分步指南了解更高级的基准测试配置和功能。
- [命令]({{site.url}}{{site.baseurl}}/benchmark/commands/index/)：OpenSearch 支持的命令和命令选项的详细参考。
- [工作负载]({{site.url}}{{site.baseurl}}/benchmark/workloads/index/)：默认和自定义工作负载可用选项的详细参考。
