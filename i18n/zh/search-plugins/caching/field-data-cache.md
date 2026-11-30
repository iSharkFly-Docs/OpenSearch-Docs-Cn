---
layout: default
title: 字段数据缓存
parent: 缓存
grand_parent: 改进搜索性能
nav_order: 20
---

# 字段数据缓存

字段数据缓存是一个节点级内存缓存，用于存储字段数据和全局序数。这些是支持对已分析文本字段进行聚合和排序的数据结构。由于它们的计算成本可能很高，因此在创建后会被缓存以备重用。

## 什么是字段数据

字段数据是一种数据结构，可以在文本字段上快速排序和聚合。文本字段存储在倒排索引中，该索引针对快速搜索特定术语进行了优化，而不是遍历单个文档。由于这对于聚合或排序是必需的，OpenSearch 必须将倒排索引处理成另一种针对单个文档访问优化的数据结构。

## 什么是全局序数

在对给定字段计算聚合时，每个 Lucene 段为每个唯一术语分配一个唯一的序数，从而支持诸如分桶聚合之类的操作。在跨整个集群计算聚合时，需要为每个全局唯一术语创建一个全局序数，并存储这些全局序数和段序数之间的映射。这使得能够组合来自每个段的聚合结果。然后将此映射存储在字段数据缓存中，以便在未来的聚合中重用。

如果字段具有映射参数 `"eager_global_ordinals": true`（默认为 `false`），则全局序数会在索引刷新时计算和存储，而不是在查询时延迟计算。

有关全局序数的更多信息，请参阅[即时全局序数]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/eager_global_ordinals/)。

## 最佳实践

默认情况下，文本字段上禁用字段数据，因为它可能会消耗大量堆内存。如果您想对文本字段进行排序或聚合，我们建议改为创建一个关键字子字段。关键字字段不进行分析，因此不会存储在倒排索引中，也不需要为聚合构建单独的数据结构。

如果您想直接在文本字段上启用排序或聚合，请在字段的映射中设置 `"fielddata": true`。

## 配置字段数据缓存

设置 | 数据类型  | 默认值 | 级别 | 静态/动态 | 描述
:--- |:-----------|:--------| :--- | :--- | :---
`indices.breaker.fielddata.limit` | 百分比  | `40%`  | 集群 | 动态 | 设置字段数据缓存大小限制，超过此限制后，需要在缓存中添加更多条目的传入请求将被断路器阻止。
`indices.fielddata.cache.size` | 字节大小或总堆大小的百分比 | `35%` | 集群 | 动态 | 设置最大字段数据缓存大小，超过此限制将发生驱逐。必须小于断路器限制。值为 -1 时，此限制不适用，只有断路器限制生效。

## 监控字段数据缓存

[节点统计 API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/) 返回集群中所有节点的缓存统计信息：

```json
GET /_nodes/stats/indices/fielddata
```
{% include copy-curl.html %}

响应包含缓存统计信息：

```json
{
  "nodes" : {
    "oeR83dkUSPmnQqzBEGc4fQ" : {
      "indices" : {
        "fielddata" : {
          "memory_size_in_bytes" : 0,
          "evictions" : 0,
          "item_count" : 0
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

您可以通过提供参数 `level=indices` 按索引聚合值。

您还可以使用 [Cat 字段数据 API]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-field-data/) 获取每个节点上每个字段的字段数据大小列表。
