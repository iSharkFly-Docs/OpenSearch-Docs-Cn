---
layout: default
title: 获取文档
parent: 文档 API
nav_order: 5
redirect_from: 
 - /opensearch/rest-api/document-apis/get-documents/
---

# 获取文档
**1.0 版本引入**
{: .label .label-purple }

将 JSON 文档添加到索引后，你可以使用获取文档 API 操作来检索文档的信息和数据。

## 示例

```json
GET sample-index1/_doc/1
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET <index>/_doc/<_id>
HEAD <index>/_doc/<_id>
```
```
GET <index>/_source/<_id>
HEAD <index>/_source/<_id>
```

## URL 参数

所有获取文档 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
preference | 字符串 | 指定从哪个分片检索结果的首选项。可用选项为 `_local`，它告诉操作从本地分配的分片副本检索结果，以及分配给特定分片副本的自定义字符串值。默认情况下，OpenSearch 在随机分片上执行获取文档操作。
realtime | 布尔值 | 指定操作是否应实时运行。如果为 false，操作将等待索引刷新以分析源以检索数据，这使操作接近实时。默认为 true。
refresh | 布尔值 | 如果为 true，OpenSearch 刷新分片以使获取操作可用于搜索结果。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。
routing | 字符串 | 用于将操作路由到特定分片的值。
stored_fields | 布尔值 | 获取操作是否应检索存储在索引中的字段。默认为 false。
_source | 字符串 | 是否在响应正文中包含 `_source` 字段。默认为 true。
_source_excludes | 字符串 | 要在查询响应中排除的源字段的逗号分隔列表。
_source_includes | 字符串 | 要包含在查询响应中的源字段的逗号分隔列表。
version | 整数 | 要返回的文档版本，必须与文档的当前版本匹配。
version_type | 枚举 | 检索特定类型的文档。可用选项为 `external`（如果指定的版本号大于文档的当前版本，则检索文档）和 `external_gte`（如果指定的版本号大于或等于文档的当前版本，则检索文档）。例如，要检索文档的版本 3，请使用 `/_doc/1?version=3&version_type=external`。


## 响应
```json
{
  "_index": "sample-index1",
  "_id": "1",
  "_version": 1,
  "_seq_no": 0,
  "_primary_term": 9,
  "found": true,
  "_source": {
    "text": "This is just some sample text."
  }
}
```

## 响应正文字段

字段 | 描述
:--- | :---
_index | 索引的名称。
_id | 文档的 ID。
_version | 文档的版本号。每当文档更改时都会更新。
_seq_no | 文档索引时分配的序列号。
primary_term | 文档索引时分配的主要词项。
found | 文档是否存在。
_routing | 文档路由到的分片。如果文档未路由到特定分片，则省略此字段。
_source | 如果 `found` 为 true，则包含文档的数据。如果 URL 参数中 `_source` 设置为 false 或 `stored_fields` 设置为 true，则省略此字段。
_fields | 包含存储在索引中的文档数据。仅当 `stored_fields` 和 `found` 都为 true 时才返回。
