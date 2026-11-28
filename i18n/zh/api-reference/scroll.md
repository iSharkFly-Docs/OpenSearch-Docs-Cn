---
layout: default
title: 滚动
nav_order: 71
redirect_from:
 - /opensearch/rest-api/scroll/
---

# 滚动
**1.0 版本引入**
{: .label .label-purple }

你可以使用 `scroll` 操作检索大量结果。例如，对于机器学习作业，你可以批量请求无限数量的结果。

要使用 `scroll` 操作，请在请求标头中添加带有搜索上下文的 `scroll` 参数，告诉 OpenSearch 你需要继续滚动多长时间。此搜索上下文需要足够长以处理单批结果。

因为搜索上下文会消耗大量内存，我们建议你不要将 `scroll` 操作用于频繁的用户查询。相反，使用 `sort` 参数和 `search_after` 参数来滚动用户查询的响应。
{: .note }

## 示例

要设置每批要返回的结果数，请使用 `size` 参数：

```json
GET shakespeare/_search?scroll=10m
{
  "size": 10000
}
```
{% include copy-curl.html %}

OpenSearch 缓存结果并返回一个滚动 ID 以批量访问它们：

```json
"_scroll_id" : "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
```

将此滚动 ID 传递给 `scroll` 操作以获取下一批结果：

```json
GET _search/scroll
{
  "scroll": "10m",
  "scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAUWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ=="
}
```
{% include copy-curl.html %}

使用此滚动 ID，只要搜索上下文仍然打开，你就可以以 10,000 为批次获取结果。通常，滚动 ID 在请求之间不会更改，但它*可以*更改，因此请确保始终使用最新的滚动 ID。如果你没有在设置的搜索上下文内发送下一个滚动请求，`scroll` 操作不会返回任何结果。

如果你期望有数十亿结果，请使用切片滚动。切片允许你为同一请求执行多个滚动操作，但是并行执行。
设置滚动的 ID 和最大切片数：

```json
GET shakespeare/_search?scroll=10m
{
  "slice": {
    "id": 0,
    "max": 10
  },
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

使用单个滚动 ID，你可以获取 10 个结果。
你最多可以有 10 个 ID。

完成滚动后关闭搜索上下文，因为 `scroll` 操作会继续消耗计算资源直到超时：

```json
DELETE _search/scroll/DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAAcWdmpUZDhnRFBUcWFtV21nMmFwUGJEQQ==
```
{% include copy-curl.html %}

要关闭所有打开的滚动上下文：

```json
DELETE _search/scroll/_all
```
{% include copy-curl.html %}

`scroll` 操作对应于特定的时间戳。它不会将该时间戳之后添加的文档视为潜在结果。


## 路径和 HTTP 方法

```
GET _search/scroll
POST _search/scroll
```
```
GET _search/scroll/<scroll-id>
POST _search/scroll/<scroll-id>
```

## URL 参数

所有滚动参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
scroll | 时间 | 指定搜索上下文维护的时间量。
scroll_id | 字符串 | 搜索的滚动 ID。
rest_total_hits_as_int | 布尔值 | `hits.total` 属性是作为整数（`true`）还是对象（`false`）返回。默认为 `false`。

## 响应

```json
{
  "succeeded": true,
  "num_freed": 1
}
```
