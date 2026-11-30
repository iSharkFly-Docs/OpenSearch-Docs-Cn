---
layout: default
title: 索引块和分配
parent: 索引 API
nav_order: 70
has_children: true
has_toc: false
---

# 索引块和分配

索引块和分配 API 提供对索引访问限制和分片分配策略的控制。这些 API 帮助您管理集群资源并控制索引如何分布在集群节点上。

## 可用 API

OpenSearch 支持以下索引块和分配 API。

| API | 描述 |
|-----|-------------|
| [块]({{site.url}}{{site.baseurl}}/api-reference/index-apis/blocks/) | 添加或移除限制索引操作的索引块。 |
| [分片分配]({{site.url}}{{site.baseurl}}/api-reference/index-apis/shard-allocation/) | 控制索引的分片分配和路由。 |
