---
layout: default
title: 滚动查询
parent: 搜索 API
nav_order: 30
redirect_from:
 - /opensearch/rest-api/scroll/
 - /api-reference/scroll/
---

# 滚动查询 API
**引入版本 1.0**
{: .label .label-purple }

您可以使用 `scroll` 操作检索大量结果。例如，对于机器学习作业，您可以批量请求无限数量的结果。

要使用 `scroll` 操作，请在请求头中添加 `scroll` 参数和搜索上下文，以告知 OpenSearch 您需要保持滚动多长时间。此搜索上下文需要足够长，以便处理单个批次的结果。

由于搜索上下文会消耗大量内存，我们建议您不要对频繁的用户查询使用 `scroll` 操作。相反，对用户查询使用 `sort` 参数配合 `search_after` 参数来滚动响应。
{: .note }

请注意以下性能考虑因素：

- 对于最高效的滚动，当您不需要相关性评分时，请按 `_doc` 排序。这会禁用评分，并按其自然索引顺序返回文档，这是遍历索引中所有文档的最快方式。
- 只有初始搜索响应包含聚合结果。后续滚动请求只返回下一批命中结果。
- 每个打开的滚动上下文会阻止关联分片上的段合并，并消耗文件句柄和堆内存。请在不再需要时立即关闭滚动上下文。
- 打开滚动上下文的最大数量由 `search.max_open_scroll_context` 集群设置控制，默认为 500。

<!-- spec_insert_start
api: scroll
component: endpoints
-->
## 端点
```json
GET  /_search/scroll
POST /_search/scroll
GET  /_search/scroll/{scroll_id}
POST /_search/scroll/{scroll_id}
```
<!-- spec_insert_end -->

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `scroll_id` | 字符串 | 搜索的滚动 ID。我们建议在请求体中指定滚动 ID，而不是作为路径参数，因为滚动 ID 可能非常长。|

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `scroll` | 字符串 | 延长搜索上下文的时间量。此值覆盖原始搜索请求的 `scroll` 参数中设置的持续时间。不能超过 `search.max_keep_alive` 集群设置。| 无 |
| `scroll_id` | 字符串 | 搜索的滚动 ID。我们建议在请求体中指定滚动 ID，而不是作为查询参数，因为滚动 ID 可能非常长。| 无 |
| `rest_total_hits_as_int` | 布尔值 | `hits.total` 属性是作为整数 (`true`) 还是对象 (`false`) 返回。| `false` |

## 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `scroll` | 字符串 | 为下一个滚动请求延长搜索上下文的时间量。如果同时指定了查询参数和请求体字段，则查询参数优先。|
| `scroll_id` | 字符串 | 必需。初始搜索请求或上一个滚动请求返回的滚动 ID。|

## 示例请求

以下示例演示了从启动滚动操作到检索所有结果的滚动工作流程。

### 步骤 1：启动滚动操作

要开始滚动，请发送一个包含 `scroll` 参数的初始搜索查询，该参数指定保持搜索上下文活动的时间（例如，`10m` 表示 10 分钟）。使用 `size` 参数设置每批返回的结果数量：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search?scroll=10m
body: |
{
  "size": 10000
}
-->
{% capture step1_rest %}
GET /shakespeare/_search?scroll=10m
{
  "size": 10000
}
{% endcapture %}

{% capture step1_python %}


response = client.search(
  index = "shakespeare",
  params = { "scroll": "10m" },
  body =   {
    "size": 10000
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

OpenSearch 缓存结果并返回一个滚动 ID 以批量访问它们：

```json
"_scroll_id" : "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
```

### 步骤 2：检索后续批次

将此滚动 ID 传递给 `scroll` 操作以获取下一批结果：

<!-- spec_insert_start
component: example_code
rest: GET /_search/scroll
body: |
{
  "scroll": "10m",
  "scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
}
-->
{% capture step1_rest %}
GET /_search/scroll
{
  "scroll": "10m",
  "scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
}
{% endcapture %}

{% capture step1_python %}


response = client.scroll(
  body =   {
    "scroll": "10m",
    "scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

使用此滚动 ID，只要搜索上下文仍处于打开状态，您就可以以 10,000 的批次获取结果。通常，滚动 ID 在请求之间不会改变，但它*可能*会改变，因此请确保始终使用最新的滚动 ID。如果您没有在设置的搜索上下文内发送下一个滚动请求，则 `scroll` 操作不会返回任何结果。

### 检测结果结束

当您滚动完所有结果后，最后一批包含一个空的 `hits` 数组：

```json
{
  "_scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ==",
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  }
}
```

当 `hits.hits` 是一个空数组时，表示您已检索到所有可用结果，应该停止滚动。请确保关闭滚动上下文以释放资源。

### 使用切片滚动

如果您预期有数十亿的结果，请使用切片滚动。切片允许您对同一请求执行多个滚动操作，但是并行执行。
设置滚动的 ID 和最大切片数：

<!-- spec_insert_start
component: example_code
rest: GET /shakespeare/_search?scroll=10m
body: |
{
  "slice": {
    "id": 0,
    "max": 10
  },
  "query": {
    "match_all": {}
  }
}
-->
{% capture step1_rest %}
GET /shakespeare/_search?scroll=10m
{
  "slice": {
    "id": 0,
    "max": 10
  },
  "query": {
    "match_all": {}
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search(
  index = "shakespeare",
  params = { "scroll": "10m" },
  body =   {
    "slice": {
      "id": 0,
      "max": 10
    },
    "query": {
      "match_all": {}
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

每个切片产生自己独立的滚动 ID。使用 `"max": 10`，您可以启动 10 个独立的滚动操作（ID 0 到 9），每个返回数据的不同子集。然后您独立地滚动每个切片，直到所有切片都耗尽。切片数量受 `index.max_slices_per_scroll` 设置限制，默认为 `1024`。

### 步骤 3：关闭滚动上下文

完成滚动后关闭搜索上下文，因为 `scroll` 操作会继续消耗计算资源直到超时：

<!-- spec_insert_start
component: example_code
rest: DELETE /_search/scroll/DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAcWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ==
-->
{% capture step1_rest %}
DELETE /_search/scroll/DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAcWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ==
{% endcapture %}

{% capture step1_python %}


response = client.clear_scroll(
  scroll_id = "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAcWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

要关闭所有打开的滚动上下文：

<!-- spec_insert_start
component: example_code
rest: DELETE /_search/scroll/_all
-->
{% capture step1_rest %}
DELETE /_search/scroll/_all
{% endcapture %}

{% capture step1_python %}


response = client.clear_scroll(
  scroll_id = "_all"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

滚动搜索的结果反映了初始搜索请求时索引的状态。在滚动启动后索引或修改的文档不会出现在滚动结果中，即使它们匹配查询。
{: .important}

## 示例响应

滚动操作返回与搜索 API 相同的响应结构，包括 `_scroll_id`、`hits`、`_shards` 和时间信息。

清除滚动操作返回以下响应：

```json
{
  "succeeded": true,
  "num_freed": 1
}
```

## 响应体字段

下表列出了滚动操作的响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_scroll_id` | 字符串 | 用于下一个滚动请求的滚动 ID。此值可能在请求之间改变，因此请始终使用最新返回的 ID。|
| `took` | 整数 | 请求完成所需的时间（以毫秒为单位）。|
| `timed_out` | 布尔值 | 请求在完成之前是否超时。|
| `_shards` | 对象 | 有关涉及的分片的信息，包括 `total`、`successful`、`skipped` 和 `failed` 计数。|
| `hits` | 对象 | 搜索结果，包括 `total` 命中计数和匹配文档数组。滚动完成时，`hits.hits` 是一个空数组。|

下表列出了清除滚动操作的响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `succeeded` | 布尔值 | 滚动上下文是否成功释放。|
| `num_freed` | 整数 | 释放的滚动上下文数量。|

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:data/read/scroll` 和 `indices:data/read/scroll/clear`。

## 相关文档

- [分页结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/)
- [时间点 API]({{site.url}}{{site.baseurl}}/search-plugins/point-in-time-api/)
