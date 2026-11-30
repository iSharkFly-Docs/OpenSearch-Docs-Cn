---
layout: default
title: 索引请求缓存
parent: 缓存
grand_parent: 改进搜索性能
nav_order: 5
---

# 索引请求缓存

OpenSearch 索引请求缓存是一种专门的缓存机制，旨在通过在分片级别存储频繁执行的搜索查询结果来提高搜索性能。这减少了集群负载并改善了重复搜索的响应时间。此缓存默认启用，对于某些查询频繁执行的读取密集型工作负载特别有用。

缓存会在配置的刷新间隔自动失效。失效包括文档更新（包括文档删除）和索引设置的更改。这确保永远不会从缓存返回过时的结果。当缓存大小超过其配置限制时，最近最少使用的条目会被驱逐以为新条目腾出空间。

某些查询不符合请求缓存的条件。这些包括分析查询、滚动查询以及具有非确定性特征的搜索请求（例如使用 `Math.random()` 的请求或 DFS 查询）或相对时间（例如 `now` 或 `new Date()`）。默认情况下，只有 `size=0` 的请求才可缓存。在 OpenSearch 2.19 及更高版本中，可以使用 `indices.requests.cache.maximum_cacheable_size` 更改此行为。
{: .note}

## 配置请求缓存

您可以通过在 `opensearch.yml` 配置文件中设置参数或使用 REST API 来配置索引请求缓存。有关更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

### 设置

下表列出了索引请求缓存设置。有关动态设置的更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

设置 | 数据类型  | 默认值 | 级别 | 静态/动态 | 描述
:--- |:-----------|:--------| :--- | :--- | :---
`indices.cache.cleanup_interval` | 时间单位  | `1m`（1 分钟）  | 集群 | 静态 | 安排一个定期后台任务，以指定的间隔从缓存中清理过期条目。
`indices.requests.cache.size` | 百分比 | `1%`      | 集群 | 静态 | 缓存大小占堆大小的百分比（例如，要使用堆的 1%，请指定 `1%`）。
`index.requests.cache.enable` | 布尔值    | `true`    | 索引 | 动态 | 启用或禁用请求缓存。
`indices.requests.cache.maximum_cacheable_size` | 整数    | `0`    | 集群 | 动态 | 设置要添加到请求缓存的查询的最大 `size`。

### 示例

要禁用索引的请求缓存，请发送以下请求：

```json
PUT /my_index/_settings
{
  "index.requests.cache.enable": false
}
```
{% include copy-curl.html %}

## 缓存特定请求

除了为请求缓存提供索引级别或集群级别的设置外，您还可以通过将 `request_cache` 查询参数设置为 `true` 来选择性地缓存特定的搜索请求：

```json
GET /students/_search?request_cache=true
{
  "query": {
    "match": {
      "name": "doe john"
    }
  }
}
```
{% include copy-curl.html %}

## 将请求匹配到缓存结果

请求缓存为每个分片存储结果。为了找到缓存的结果，OpenSearch 比较解析后的搜索请求，因此仅在格式上有所不同的请求会共享缓存的结果。例如，仅在空格或 JSON 键顺序上有所不同的请求会返回相同的缓存结果。两个仅在是否指定默认 `size` 为 `10` 上有所不同的 `terms` 聚合也是如此。在内容上有所不同的请求（例如具有不同名称的聚合）会单独缓存。

## 监控请求缓存

监控缓存使用情况和性能对于维护高效的缓存策略至关重要。OpenSearch 提供了几个 API 来帮助监控缓存。

### 检索所有节点的缓存统计信息

[节点统计 API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/) 返回集群中所有节点的缓存统计信息：

```json
GET /_nodes/stats/indices/request_cache
```
{% include copy-curl.html %}

响应包含请求缓存统计信息：

```json
{
  "nodes": {
    "T7aqO6zaQX-lt8XBWBYLsA": {
      "indices": {
        "request_cache": {
          "memory_size_in_bytes": 10240,
          "evictions": 0,
          "hit_count": 50,
          "miss_count": 10
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

### 检索特定索引的缓存统计信息

[索引统计 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/stats/) 返回特定索引的缓存统计信息：

```json
GET /my_index/_stats/request_cache
```
{% include copy-curl.html %}

响应包含请求缓存统计信息：

```json
{
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  },
  "_all": {
    "primaries": {
      "request_cache": {
        "memory_size_in_bytes": 2048,
        "evictions": 1,
        "hit_count": 30,
        "miss_count": 5
      }
    },
    "total": {
      "request_cache": {
        "memory_size_in_bytes": 4096,
        "evictions": 2,
        "hit_count": 60,
        "miss_count": 10
      }
    }
  },
  "indices": {
    "my_index": {
      "primaries": {
        "request_cache": {
          "memory_size_in_bytes": 2048,
          "evictions": 1,
          "hit_count": 30,
          "miss_count": 5
        }
      },
      "total":{
        "request_cache": {
          "memory_size_in_bytes": 4096,
          "evictions": 2,
          "hit_count": 60,
          "miss_count": 10
        }
      }
    }
  }
}
```

## 最佳实践

使用索引请求缓存时，请考虑以下最佳实践：

- **适当的缓存大小**：根据查询模式配置缓存大小。较大的缓存可以存储更多结果，但可能会消耗大量资源。
- **查询优化**：确保频繁执行的查询经过优化，以便它们可以从缓存中受益。
- **监控**：定期监控缓存命中率和缓存未命中率，以了解缓存效率并进行必要的调整。
