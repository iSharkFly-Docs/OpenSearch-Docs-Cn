---
layout: default
title: 流式批量操作
parent: 文档 API
nav_order: 25
redirect_from:
 - /opensearch/rest-api/document-apis/bulk/streaming/
---

# 流式批量操作 API
**2.17.0 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/OpenSearch/issues/9065)。
{: .warning}

流式批量操作允许您通过流式传输请求并以流式响应获取结果的方式来添加、更新或删除多个文档。与传统的[批量操作 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 相比，流式摄取消除了估算批次大小的需要（批次大小受任何给定时间集群运行状态的影响），并自然地在多个客户端和集群之间应用背压。流式传输通过 HTTP/2 或 HTTP/1.1（使用分块传输编码）工作，具体取决于客户端和集群的能力。

默认的 HTTP 传输方法不支持流式传输。您必须安装 [`transport-reactor-netty4`]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/network-settings/#selecting-the-transport) HTTP 传输插件并将其用作默认的 HTTP 传输层。`transport-reactor-netty4` 插件和流式批量操作 API 都是实验性的。
{: .note}

## 端点

```json
POST _bulk/stream
POST {index}/_bulk/stream
```

如果您在路径中指定索引，则无需在[请求正文块]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/#request-body)中包含它。

OpenSearch 也接受对 `_bulk/stream` 路径的 PUT 请求，但我们强烈建议使用 POST。PUT 的公认用法——在给定路径上添加或替换单个资源——对于流式批量请求没有意义。
{: .note }


## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 说明
:--- | :--- | :---
`pipeline` | String | 用于预处理文档的管道 ID。
`refresh` | Enum | 执行索引操作后是否刷新受影响的分片。默认值为 `false`。`true` 会导致更改立即显示在搜索结果中，但会降低集群性能。`wait_for` 等待刷新。请求返回时间较长，但集群性能不会降低。
`require_alias` | Boolean | 设置为 `true` 以要求所有操作以索引别名而不是索引为目标。默认值为 `false`。
`routing` | String | 对于未指定自己路由的操作的默认路由值。
`timeout` | Time | 等待请求返回的时间。默认值为 `1m`。
`wait_for_active_shards` | String | 指定在 OpenSearch 处理批量请求之前必须可用的活动分片数。默认值为 `1`（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果您指定值为 3，则索引必须在 2 个额外节点上分布有 2 个副本才能使请求成功。
`batch_interval` | Time | 指定批量操作在发送到数据节点之前应累积到批次中的时间。必须大于 0。如果未指定，则不按时间批处理操作。
`batch_size` | Integer | 指定在发送到数据节点之前应累积到批次中的批量操作数。必须大于 0。默认值为 `1`。
{% comment %}_source | List | asdf
`_source_excludes` | List | asdf
`_source_includes` | List | asdf{% endcomment %}

## 请求正文字段

流式批量操作 API 请求正文与[批量操作 API 请求正文]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/#request-body)完全兼容，其中每个批量操作（create/index/update/delete）作为单独的块发送。

## 示例请求

```json
curl -X POST "http://localhost:9200/_bulk/stream" -H "Transfer-Encoding: chunked" -H "Content-Type: application/json" -d'
{ "delete": { "_index": "movies", "_id": "tt2229499" } }
{ "index": { "_index": "movies", "_id": "tt1979320" } }
{ "title": "Rush", "year": 2013 }
{ "create": { "_index": "movies", "_id": "tt1392214" } }
{ "title": "Prisoners", "year": 2013 }
{ "update": { "_index": "movies", "_id": "tt0816711" } }
{ "doc" : { "title": "World War Z" } }
'
```
{% include copy.html %}

## 示例响应

根据批处理设置，每个流式响应块可能报告一个或多个（批量）批量操作的结果。OpenSearch 为其接收的每个 HTTP 块返回结果，因此响应块的数量也取决于客户端如何拆分请求流。

以下响应假设 ID 为 `tt1392214` 的文档已存在于 `movies` 索引中，因此 `create` 操作导致版本冲突。ID 为 `tt2229499` 和 `tt0816711` 的文档不存在，因此 `delete` 操作返回 `not_found`，`update` 操作失败。对于没有批处理（默认）的前述请求，流式响应可能如下所示：

```json
{"took": 4, "errors": false, "items": [ { "delete": { "_index": "movies", "_id": "tt2229499", "_version": 1, "result": "not_found", "_shards": { "total": 2, "successful": 1, "failed": 0 }, "_seq_no": 1, "_primary_term": 1, "status": 404 } } ] }
{"took": 11, "errors": false, "items": [ { "index": { "_index": "movies", "_id": "tt1979320", "_version": 1, "result": "created", "_shards": { "total": 2, "successful": 1, "failed": 0 }, "_seq_no": 2, "_primary_term": 1, "status": 201 } } ] }
{"took": 2, "errors": true, "items": [ { "create": { "_index": "movies", "_id": "tt1392214", "status": 409, "error": { "type": "version_conflict_engine_exception", "reason": "[tt1392214]: version conflict, document already exists (current version [1])", "index": "movies", "shard": "0", "index_uuid": "yhizhusbSWmP0G7OJnmcLg" } } } ] }
{"took": 4, "errors": true, "items": [ { "update": { "_index": "movies", "_id": "tt0816711", "status": 404, "error": { "type": "document_missing_exception", "reason": "[tt0816711]: document missing", "index": "movies", "shard": "0", "index_uuid": "yhizhusbSWmP0G7OJnmcLg" } } } ] }
```
