---
layout: default
title: 监控你的集群
nav_order: 1
has_children: false
has_toc: false
nav_exclude: true
permalink: /monitoring-your-cluster/
redirect_from: 
  - /monitoring-your-cluster/index/
---

# 监控你的集群

OpenSearch 提供了多种方式来监控集群健康状况和性能，以及自动化常见任务：

- OpenSearch [日志]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/logs/)包含用于监控集群操作和故障排除的有价值信息。

- [性能分析器]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/pa/index/)是一个代理和 REST API，允许你查询集群的众多性能指标，包括这些指标的聚合。

- OpenSearch [作业调度器]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/job-scheduler/index/)插件提供了一个框架，你可以用它来构建常见集群管理任务的调度。
- OpenSearch [指标框架]({{site.url}}{{site.baseurl}}/monitoring-your-cluster/metrics/)插件提供了一个框架，你可以用它将遥测指标导出到你选择的存储中。
