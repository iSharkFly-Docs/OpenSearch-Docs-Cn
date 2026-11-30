---
layout: default
title: 索引数据
nav_order: 3
redirect_from:
  - /opensearch/index-data/
---

# 索引数据

OpenSearch 在您首次向尚不存在的名称添加文档时会自动创建索引，并且如果您不提供文档 ID，它会生成一个。以下请求创建 `movies` 索引并向其中索引一个文档：

```json
POST movies/_doc
{ "title": "Spirited Away" }
```
{% include copy-curl.html %}

当您希望稍后更新或检索文档时，请自己指定 ID。重复发送以下请求会在索引中留下一个文档并增加其 `_version` 字段，而重复前面的请求每次都会创建一个新文档：

```json
PUT movies/_doc/1
{ "title": "Spirited Away" }
```
{% include copy-curl.html %}

文档 ID 必须为 512 字节或更小。

## 索引多个文档

要在一个请求中索引多个文档，请使用[批量 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/)。每个操作由元数据行和文档本身描述，每一行必须以换行符（`\n`）结尾，包括最后一行：

```json
POST _bulk
{ "index": { "_index": "movies", "_id": "2" } }
{ "title": "My Neighbor Totoro" }
{ "index": { "_index": "movies", "_id": "3" } }
{ "title": "Princess Mononoke" }
```
{% include copy-curl.html %}

对于大量文档，批量请求比单个请求提供更好的吞吐量。如果批量请求中的一个操作失败，OpenSearch 会运行其余操作，并在响应的 `items` 数组中按您指定操作的顺序报告每个操作的结果。

## 相关文档

- [添加和管理您的数据]({{site.url}}{{site.baseurl}}/getting-started/manage-data/)：一个创建索引、向其添加文档并读取它们的教程。
- [摄取数据]({{site.url}}{{site.baseurl}}/getting-started/ingest-data/)：向 OpenSearch 发送数据的其他方式，例如 OpenSearch Ingestion 和基于拉取的摄取。
- [文档 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/index/)：检索、更新和删除文档。
