---
layout: default
title: 按查询删除
parent: 文档 API
nav_order: 40
redirect_from:
 - /opensearch/rest-api/document-apis/delete-by-query/
---

# 按查询删除
**1.0 版本引入**
{: .label .label-purple}

你可以在删除请求中包含查询，以便 OpenSearch 删除与该查询匹配的所有文档。

## 示例

```json
POST sample-index1/_delete_by_query
{
  "query": {
    "match": {
      "movie-length": "124"
    }
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST <index>/_delete_by_query
```

## URL 参数

所有 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :--- | :---
&lt;index&gt; | 字符串 | 要从中删除的数据流、索引或别名的名称或列表。支持通配符。如果留空，OpenSearch 搜索所有索引。
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 `true`。
analyzer | 字符串 | 在查询字符串中使用的分析器。
analyze_wildcard | 布尔值 | 指定是否分析通配符和前缀查询。默认为 false。
conflicts | 字符串 | 指示如果按查询删除操作遇到版本冲突，OpenSearch 应该怎么做。有效选项为 `abort` 和 `proceed`。默认为 `abort`。
default_operator | 字符串 | 指示字符串查询的默认运算符应为 AND 还是 OR。默认为 OR。
df | 字符串 | 如果查询字符串中未提供字段前缀，则使用的默认字段。
expand_wildcards | 字符串 | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。有效值为 `all`（匹配任何索引）、`open`（匹配打开的非隐藏索引）、`closed`（匹配关闭的非隐藏索引）、`hidden`（匹配隐藏索引）和 `none`（拒绝通配符表达式）。默认为 `open`。
from | 整数 | 从哪个起始索引开始搜索。默认为 0。
ignore_unavailable | 布尔值 | 指定是否在响应中包含缺失或关闭的索引。默认为 false。
lenient | 布尔值 | 指定如果查询有格式错误（例如，查询文本字段的整数），OpenSearch 是否应接受请求。默认为 false。
max_docs | 整数 | 按查询删除操作最多应处理多少文档。默认为所有文档。
preference | 字符串 | 指定 OpenSearch 应在哪个分片或节点上执行按查询删除操作。
q | 字符串 | Lucene 查询字符串的查询。
request_cache | 布尔值 | 指定 OpenSearch 是否应使用请求缓存。默认为索引设置中是否启用。
refresh | 布尔值 | 如果为 true，OpenSearch 刷新分片以使按查询删除操作可用于搜索结果。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。
requests_per_second | 整数 | 指定请求的每秒子请求节流。默认为 -1，表示无节流。
routing | 字符串 | 用于将操作路由到特定分片的值。
scroll | 时间 | 搜索上下文应保持打开的时间量。
scroll_size | 整数 | 操作滚动请求的大小。默认为 1000。
search_type | 字符串 | OpenSearch 在计算相关性分数时是否应使用全局词项和文档频率。有效选择为 `query_then_fetch` 和 `dfs_query_then_fetch`。`query_then_fetch` 使用分片的本地词项和文档频率对文档进行评分。它通常更快但不太准确。`dfs_query_then_fetch` 使用所有分片的全局词项和文档频率对文档进行评分。它通常更慢但更准确。默认为 `query_then_fetch`。
search_timeout | 时间 | OpenSearch 认为请求超时之前等待多长时间。默认为无超时。
slices | 字符串或整数 | 将操作切分成多少切片以加快处理速度。指定整数以设置将操作分成多少切片，或使用 `auto`，告诉 OpenSearch 应该决定分成多少切片。如果索引中有很多分片，请设置较低的数字以提高效率。默认为 1，表示任务不应分割。
sort | 字符串 | 逗号分隔的 &lt;field&gt; : &lt;direction&gt; 对列表，用于排序。
_source | 字符串 | 指定是否在响应中包含 `_source` 字段。
_source_excludes | 字符串 | 要从响应中排除的源字段的逗号分隔列表。
_source_includes | 字符串 | 要包含在响应中的源字段的逗号分隔列表。
stats | 字符串 | 与请求关联的值，用于额外日志记录。
terminate_after | 整数 | 终止请求之前 OpenSearch 应处理的最大文档数。
timeout | 时间 | 操作应等待活动分片响应多长时间。默认为 `1m`。
version | 布尔值 | 是否将文档版本作为匹配项包含。
wait_for_active_shards | 字符串 | OpenSearch 执行操作之前必须处于活动状态的分片数。有效值为 `all` 或任何不超过索引中分片总数的整数。默认为 1，即主分片。
wait_for_completion | 布尔值 | 将此参数设置为 false 表示 OpenSearch 不应等待完成并异步执行此请求。异步请求在后台运行，你可以使用[任务]({{site.url}}{{site.baseurl}}/api-reference/tasks) API 监控进度。


## 请求正文

要在索引中搜索特定文档，你必须在请求正文中包含一个 OpenSearch 用于匹配文档的[查询]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/index)。如果你不使用查询，OpenSearch 会将你的删除请求视为简单的[删除文档操作]({{site.url}}{{site.baseurl}}/api-reference/document-apis/delete-document)。

```json
{
  "query": {
    "match": {
      "movie-length": "124"
    }
  }
}
```

## 响应
```json
{
  "took": 143,
  "timed_out": false,
  "total": 1,
  "deleted": 1,
  "batches": 1,
  "version_conflicts": 0,
  "noops": 0,
  "retries": {
    "bulk": 0,
    "search": 0
  },
  "throttled_millis": 0,
  "requests_per_second": -1.0,
  "throttled_until_millis": 0,
  "failures": []
}
```

## 响应正文字段

字段 | 描述
:--- | :---
took | OpenSearch 完成操作所需的时间（以毫秒为单位）。
timed_out | 操作期间是否有任何删除请求超时。
total | 已处理的文档总数。
deleted | 已删除的文档总数。
batches | 请求处理的滚动响应数。
version_conflicts | 请求遇到的冲突数。
noops | OpenSearch 在操作期间忽略的删除请求数。此字段始终返回 0。
retries | 批量和搜索重试请求的数量。
throttled_millis | 请求期间的节流毫秒数。
requests_per_second | 操作期间每秒执行的请求数。
throttled_until_millis | OpenSearch 执行下一个节流请求之前的时间量。在按查询删除请求中始终等于 0。
failures | 请求期间发生的任何失败。
