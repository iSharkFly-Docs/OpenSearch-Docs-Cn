---
layout: default
title: 统计
parent: 索引 API
nav_order: 72
---

# 索引统计
**1.0 版本引入**
{: .label .label-purple }

索引统计 API 提供索引统计信息。对于数据流，API 提供流的后备索引的统计信息。默认情况下，返回的统计信息是索引级别的。要接收分片级别的统计信息，请将 `level` 参数设置为 `shards`。

当分片移动到不同节点时，分片的分片级别统计信息会被清除。虽然分片不再是节点的一部分，但节点会保留分片贡献的任何节点级别统计信息。
{: .note}

## 路径和 HTTP 方法

```json
GET /_stats
GET /<index_ids>/_stats
GET /<index_ids>/_stats/<metric>
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<index_ids>` | 字符串 | 用于过滤结果的索引、数据流或索引别名的逗号分隔列表。支持通配符表达式。默认为 `_all`（`*`）。
`<metric>` | 字符串 | 将包含在响应中的指标组的逗号分隔列表。有关有效值，请参阅[指标](#指标)。默认为所有指标。 |

### 指标

下表列出了所有可用的指标组。

指标 | 描述
:--- |:----
`_all` | 返回所有统计信息。
`completion` | 完成建议器统计信息。
`docs` | 返回文档数和尚未合并的已删除文档数。索引刷新操作可能影响此统计信息。
`fielddata` | 字段数据统计信息。
`flush` | 刷新统计信息。
`get` | 获取统计信息，包括缺失统计信息。
`indexing` | 索引统计信息。
`merge` | 合并统计信息。
`query_cache` | 查询缓存统计信息。
`refresh` | 刷新统计信息。
`request_cache` | 分片请求缓存统计信息。
`search` | 搜索统计信息，包括建议操作统计信息。搜索操作可以与一个或多个组关联。你可以通过提供 `groups` 参数来包含自定义组的统计信息，该参数接受组名的逗号分隔列表。要返回所有组的统计信息，请使用 `_all`。
`segments` | 关于所有打开段的内存使用统计信息。如果 `include_segment_file_sizes` 参数为 `true`，此指标包括每个 Lucene 索引文件的聚合磁盘使用情况。
`store` | 索引的字节大小。
`translog` | 事务日志统计信息。
`warmer` | 预热器统计信息。

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`expand_wildcards` | 字符串 | 指定通配符表达式可以扩展到的索引类型。支持逗号分隔的值。有效值为：<br> - `all`：扩展到所有打开和关闭的索引，包括隐藏索引。<br> - `open`：扩展到打开的索引。<br> - `closed`：扩展到关闭的索引。<br> - `hidden`：扩展时包含隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> 默认为 `open`。
`fields` | 字符串 | 指定要包含在统计信息中的字段的逗号分隔列表或通配符表达式。如果未提供 `completion_fields` 或 `fielddata_fields`，则指定默认字段列表。
`completion_fields` | 字符串 | 指定要包含在字段级别 `completion` 统计信息中的字段的逗号分隔列表或通配符表达式。
`fielddata_fields` | 字符串 | 指定要包含在字段级别 `fielddata` 统计信息中的字段的逗号分隔列表或通配符表达式。
`forbid_closed_indices` | 布尔值 | 指定不收集关闭索引的统计信息。默认为 `true`。
`groups` | 字符串 | 要包含在 `search` 统计信息中的搜索组的逗号分隔列表。
`level` | 字符串 | 指定用于聚合统计信息的级别。有效值为：<br> - `cluster`：集群级别统计信息。<br> - `indices`：索引级别统计信息。<br> - `shards`：分片级别统计信息。<br> 默认为 `indices`。
`include_segment_file_sizes` | 布尔值 | 指定是否报告每个 Lucene 索引文件的聚合磁盘使用情况。仅适用于 `segments` 统计信息。默认为 `false`。
`include_unloaded_segments` | 布尔值 | 指定是否包含未加载到内存中的段的信息。默认为 `false`。

#### 示例请求：单个索引

```json
GET /testindex/_stats
```
{% include copy-curl.html %}

#### 示例请求：逗号分隔的索引列表

```json
GET /testindex1,testindex2/_stats
```
{% include copy-curl.html %}

#### 示例请求：通配符表达式

```json
GET /testindex*/_stats
```
{% include copy-curl.html %}

#### 示例请求：特定统计信息

```json
GET /testindex/_stats/refresh,flush
```
{% include copy-curl.html %}

#### 示例请求：扩展通配符

```json
GET /testindex*/_stats?expand_wildcards=open,hidden
```
{% include copy-curl.html %}

#### 示例请求：分片级别统计信息

```json
GET /testindex/_stats?level=shards
```
{% include copy-curl.html %}

#### 示例响应

默认情况下，返回的统计信息在 `primaries` 和 `total` 聚合中进行聚合。`primaries` 聚合包含主分片的统计信息。`total` 聚合包含主分片和副本分片的统计信息。以下是索引统计 API 响应示例：

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_all": {
    "primaries": {
      "docs": {
        "count": 4,
        "deleted": 0
      },
      "store": {
        "size_in_bytes": 15531,
        "reserved_in_bytes": 0
      },
      "indexing": {
        "index_total": 4,
        "index_time_in_millis": 10,
        "index_current": 0,
        "index_failed": 0,
        "delete_total": 0,
        "delete_time_in_millis": 0,
        "delete_current": 0,
        "noop_update_total": 0,
        "is_throttled": false,
        "throttle_time_in_millis": 0
      },
      "get": {
        "total": 0,
        "time_in_millis": 0,
        "exists_total": 0,
        "exists_time_in_millis": 0,
        "missing_total": 0,
        "missing_time_in_millis": 0,
        "current": 0
      },
      "search": {
        "open_contexts": 0,
        "query_total": 12,
        "query_time_in_millis": 11,
        "query_current": 0,
        "fetch_total": 12,
        "fetch_time_in_millis": 5,
        "fetch_current": 0,
        "scroll_total": 0,
        "scroll_time_in_millis": 0,
        "scroll_current": 0,
        "point_in_time_total": 0,
        "point_in_time_time_in_millis": 0,
        "point_in_time_current": 0,
        "suggest_total": 0,
        "suggest_time_in_millis": 0,
        "suggest_current": 0
      },
      "merges": {
        "current": 0,
        "current_docs": 0,
        "current_size_in_bytes": 0,
        "total": 0,
        "total_time_in_millis": 0,
        "total_docs": 0,
        "total_size_in_bytes": 0,
        "total_stopped_time_in_millis": 0,
        "total_throttled_time_in_millis": 0,
        "total_auto_throttle_in_bytes": 20971520
      },
      "refresh": {
        "total": 8,
        "total_time_in_millis": 58,
        "external_total": 7,
        "external_total_time_in_millis": 60,
        "listeners": 0
      },
      "flush": {
        "total": 1,
        "periodic": 1,
        "total_time_in_millis": 21
      },
      "warmer": {
        "current": 0,
        "total": 6,
        "total_time_in_millis": 0
      },
      "query_cache": {
        "memory_size_in_bytes": 0,
        "total_count": 0,
        "hit_count": 0,
        "miss_count": 0,
        "cache_size": 0,
        "cache_count": 0,
        "evictions": 0
      },
      "fielddata": {
        "memory_size_in_bytes": 0,
        "evictions": 0
      },
      "completion": {
        "size_in_bytes": 0
      },
      "segments": {
        "count": 4,
        "memory_in_bytes": 0
      },
      "translog": {
        "operations": 0,
        "size_in_bytes": 55,
        "uncommitted_operations": 0,
        "uncommitted_size_in_bytes": 55,
        "earliest_last_modified_age": 142622215
      },
      "request_cache": {
        "memory_size_in_bytes": 0,
        "evictions": 0,
        "hit_count": 0,
        "miss_count": 0
      },
      "recovery": {
        "current_as_source": 0,
        "current_as_target": 0,
        "throttle_time_in_millis": 0
      }
    },
    "total": {
      "docs": {
        "count": 4,
        "deleted": 0
      },
      "store": {
        "size_in_bytes": 15531,
        "reserved_in_bytes": 0
      }
    }
  }
}
```
</details>

## 响应字段

有关响应字段的信息，请参阅[节点统计 API 响应字段]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/#indices)。
