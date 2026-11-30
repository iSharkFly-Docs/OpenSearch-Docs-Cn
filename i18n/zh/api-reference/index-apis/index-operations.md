---
layout: default
title: 索引操作
parent: 索引 API
nav_order: 30
has_children: true
has_toc: false
---

# 索引操作

索引操作 API 提供了用于维护和优化 OpenSearch 集群中索引的高级功能。这些操作帮助您管理索引性能、数据组织和集群效率。

## 可用 API

OpenSearch 支持以下索引操作 API。

| API | 描述 |
|-----|-------------|
| [清除索引缓存]({{site.url}}{{site.baseurl}}/api-reference/index-apis/clear-index-cache/) | 清除与一个或多个索引关联的缓存。 |
| [克隆索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/clone/) | 克隆现有索引。 |
| [刷新]({{site.url}}{{site.baseurl}}/api-reference/index-apis/flush/) | 刷新一个或多个索引。 |
| [强制合并]({{site.url}}{{site.baseurl}}/api-reference/index-apis/force-merge/) | 强制合并一个或多个索引。 |
| [索引恢复]({{site.url}}{{site.baseurl}}/api-reference/index-apis/recover/) | 返回关于正在进行和已完成的分片恢复的信息。 |
| [刷新]({{site.url}}{{site.baseurl}}/api-reference/index-apis/refresh/) | 刷新一个或多个索引。 |
| [滚动]({{site.url}}{{site.baseurl}}/api-reference/index-apis/rollover/) | 当满足特定条件时滚动索引。 |
| [缩放]({{site.url}}{{site.baseurl}}/api-reference/index-apis/scale/) | 缩放一个或多个索引的副本数量。 |
| [索引段]({{site.url}}{{site.baseurl}}/api-reference/index-apis/segment/) | 返回一个或多个索引的段信息。 |
| [索引分片存储]({{site.url}}{{site.baseurl}}/api-reference/index-apis/shard-stores/) | 返回关于分片副本及其存储位置的信息。 |
| [收缩索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/shrink-index/) | 收缩现有索引。 |
| [拆分]({{site.url}}{{site.baseurl}}/api-reference/index-apis/split/) | 拆分现有索引。 |
| [索引统计]({{site.url}}{{site.baseurl}}/api-reference/index-apis/stats/) | 返回一个或多个索引的统计信息。 |
