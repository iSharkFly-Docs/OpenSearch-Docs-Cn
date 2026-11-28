---
layout: default
title: 批量
parent: 文档 API
nav_order: 20
redirect_from:
 - /opensearch/rest-api/document-apis/bulk/
---

# 批量
**1.0 版本引入**
{: .label .label-purple }

批量操作允许你在单个请求中添加、更新或删除多个文档。与单独的 OpenSearch 索引请求相比，批量操作具有显著的性能优势。只要可行，我们建议将索引操作批量处理为批量请求。


从 OpenSearch 2.9 开始，使用批量操作索引文档时，文档 `_id` 的大小必须为 512 字节或更少。
{: .note}

## 示例

```json
POST _bulk
{ "delete": { "_index": "movies", "_id": "tt2229499" } }
{ "index": { "_index": "movies", "_id": "tt1979320" } }
{ "title": "Rush", "year": 2013 }
{ "create": { "_index": "movies", "_id": "tt1392214" } }
{ "title": "Prisoners", "year": 2013 }
{ "update": { "_index": "movies", "_id": "tt0816711" } }
{ "doc" : { "title": "World War Z" } }

```
{% include copy-curl.html %}


## 路径和 HTTP 方法

```
POST _bulk
POST <index>/_bulk
```

在路径中指定索引意味着你不需要在[请求正文]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/#request-body)中包含它。

OpenSearch 也接受对 `_bulk` 路径的 PUT 请求，但我们强烈建议使用 POST。PUT 的公认用法——在给定路径上添加或替换单个资源——对批量请求没有意义。
{: .note }


## URL 参数

所有批量 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
pipeline | 字符串 | 用于预处理文档的管道 ID。
refresh | 枚举 | 是否在执行索引操作后刷新受影响的分片。默认为 `false`。`true` 使更改立即显示在搜索结果中，但会损害集群性能。`wait_for` 等待刷新。请求返回时间更长，但集群性能不会受到影响。
require_alias | 布尔值 | 设置为 `true` 以要求所有操作以索引别名而不是索引为目标。默认为 `false`。
routing | 字符串 | 将请求路由到指定的分片。
timeout | 时间 | 等待请求返回的时间。默认为 `1m`。
type | 字符串 | （已弃用）未指定类型的文档的默认文档类型。默认为 `_doc`。我们强烈建议忽略此参数并对所有索引使用 `_doc` 类型。
wait_for_active_shards | 字符串 | 指定在 OpenSearch 处理批量请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使请求成功。


## 请求正文

批量请求正文遵循以下模式：

```
操作和元数据\n
可选文档\n
操作和元数据\n
可选文档\n

```

可选的 JSON 文档不需要压缩——空格没问题——但它确实需要在单行上。OpenSearch 使用换行符解析批量请求，并要求请求正文以换行符结尾。

所有操作都支持相同的元数据：`_index`、`_id` 和 `_require_alias`。如果你不提供 ID，OpenSearch 会自动生成一个，这可能会使以后更新文档变得困难。

- 创建

  如果文档不存在则创建文档，否则返回错误。下一行必须包含 JSON 文档：

  ```json
  { "create": { "_index": "movies", "_id": "tt1392214" } }
  { "title": "Prisoners", "year": 2013 }
  ```

- 删除

  此操作在文档存在时删除文档。如果文档不存在，OpenSearch 不会返回错误，而是在 `result` 下返回 `not_found`。删除操作不需要下一行的文档：

  ```json
  { "delete": { "_index": "movies", "_id": "tt2229499" } }
  ```

- 索引

  索引操作在文档不存在时创建文档，如果文档已存在则替换文档。下一行必须包含 JSON 文档：

  ```json
  { "index": { "_index": "movies", "_id": "tt1979320" } }
  { "title": "Rush", "year": 2013}
  ```

- 更新

  默认情况下，此操作更新现有文档，如果文档不存在则返回错误。下一行必须包含完整或部分 JSON 文档，具体取决于你要更新文档的多少内容：

  ```json
  { "update": { "_index": "movies", "_id": "tt0816711" } }
  { "doc" : { "title": "World War Z" } }
  ```

  要更新插入文档，请将 `doc_as_upsert` 指定为 `true`。如果文档存在，则更新它；如果不存在，则使用 `doc` 字段中指定的参数索引新文档：

  - 更新插入
  ```json
  { "update": { "_index": "movies", "_id": "tt0816711" } }
  { "doc" : { "title": "World War Z" }, "doc_as_upsert": true }
  ```

  你可以为更复杂的文档更新指定脚本：

  - 脚本
  ```json
  { "update": { "_index": "movies", "_id": "tt0816711" } }
  { "script" : { "source": "ctx._source.title = \"World War Z\"" } }
  ```

## 响应

在响应中，特别注意顶级 `errors` 布尔值。如果为 true，你可以遍历各个操作以获取更详细的信息。

```json
{
  "took": 11,
  "errors": true,
  "items": [
    {
      "index": {
        "_index": "movies",
        "_id": "tt1979320",
        "_version": 1,
        "result": "created",
        "_shards": {
          "total": 2,
          "successful": 1,
          "failed": 0
        },
        "_seq_no": 1,
        "_primary_term": 1,
        "status": 201
      }
    }
  ]
}
```
