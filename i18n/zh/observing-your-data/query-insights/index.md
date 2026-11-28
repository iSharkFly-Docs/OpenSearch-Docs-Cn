---
layout: default
title: 查询洞察
nav_order: 40
has_children: true
has_toc: false
---

# 查询洞察

要监控和分析 OpenSearch 集群中的搜索查询信息，你可以获取查询洞察。查询洞察功能旨在以最小的性能影响提供对搜索查询执行的全面洞察，使你能够更好地理解搜索查询特征、模式以及查询执行阶段的系统行为。查询洞察有助于增强对查询性能问题的检测、诊断和预防，最终提高查询处理性能、用户体验和整体系统弹性。

查询洞察功能的典型用例包括：

- 识别特定时间范围内延迟最高的查询
- 调试慢速搜索查询和延迟峰值

查询洞察功能由 Query Insights 插件支持。从高层次来看，查询洞察功能包括以下组件：

* _收集器_：在搜索查询执行的各个阶段收集与性能相关的数据点。
* _处理器_：对收集器收集的数据执行轻量级聚合和处理。
* _导出器_：将数据导出到不同的接收器。


## 安装 Query Insights 插件

你需要安装 `query-insights` 插件才能启用查询洞察功能。要安装插件，请运行以下命令：

```bash
bin/opensearch-plugin install query-insights
```
有关安装插件的信息，请参阅[安装插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。

## 查询洞察设置

查询洞察功能支持以下设置：

- [Top N 查询]({{site.url}}{{site.baseurl}}/observing-your-data/query-insights/top-n-queries/)
