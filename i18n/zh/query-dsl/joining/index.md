---
layout: default
title: 连接查询
has_children: true
nav_order: 70
has_toc: false
redirect_from:
  - /query-dsl/joining/
---

# 连接查询

OpenSearch 是一个分布式系统，数据分布在多个节点上。因此，在 OpenSearch 中运行类似 SQL 的 JOIN 操作是资源密集型的。作为替代方案，OpenSearch 提供了以下查询，它们执行连接操作并针对跨多个节点的扩展进行了优化：

| 查询类型 | 描述 |
| :--- | :--- |
| [`nested`]({{site.url}}{{site.baseurl}}/query-dsl/joining/nested/) | 作为其他查询的包装器来搜索 [nested]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/nested/) 字段。嵌套字段对象被搜索时就像它们是作为单独的文档索引的一样。 |
| [`has_child`]({{site.url}}{{site.baseurl}}/query-dsl/joining/has-child/) | 搜索其子文档匹配查询的父文档。需要 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型。 |
| [`has_parent`]({{site.url}}{{site.baseurl}}/query-dsl/joining/has-parent/) | 搜索其父文档匹配查询的子文档。需要 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型。 |
| [`parent_id`]({{site.url}}{{site.baseurl}}/query-dsl/joining/parent-id/) | 搜索连接到特定父文档的子文档。需要 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型。 |

如果 [`search.allow_expensive_queries`]({{site.url}}{{site.baseurl}}/query-dsl/index/#expensive-queries) 设置为 `false`，则连接查询不会执行。
{: .important}
