---
layout: default
title: 删除文档
parent: 文档 API
nav_order: 15
redirect_from: 
 - /opensearch/rest-api/document-apis/delete-document/
---

# 删除文档
**1.0 版本引入**
{: .label .label-purple }

如果你不再需要索引中的文档，可以使用删除文档 API 操作来删除它。

## 示例

```
DELETE /sample-index1/_doc/1
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
DELETE /<index>/_doc/<_id>
```

## URL 参数

参数 | 类型 | 描述 | 必需
:--- | :--- | :--- | :---
&lt;index&gt; | 字符串 | 要从中删除的索引。 | 是
&lt;_id&gt; | 字符串 | 要删除的文档的 ID。 | 是
if_seq_no | 整数 | 仅当文档的版本号与指定的数字匹配时才执行删除操作。 | 否
if_primary_term | 整数 | 仅当文档具有指定的主要词项时才执行删除操作。 | 否
refresh | 枚举 | 如果为 true，OpenSearch 刷新分片以使删除操作可用于搜索结果。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。 | 否
routing | 字符串 | 用于将操作路由到特定分片的值。 | 否
timeout | 时间 | 等待集群响应的时间。默认为 `1m`。 | 否
version | 整数 | 要删除的文档的版本，必须与文档的最后更新版本匹配。 | 否
version_type | 枚举 | 检索特定类型的文档。可用选项为 `external`（如果指定的版本号大于文档的当前版本，则检索文档）和 `external_gte`（如果指定的版本号大于或等于文档的当前版本，则检索文档）。例如，要删除文档的版本 3，请使用 `/_doc/1?version=3&version_type=external`。 | 否
wait_for_active_shards | 字符串 | 在 OpenSearch 处理删除请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使操作成功。 | 否


## 响应
```json
{
  "_index": "sample-index1",
  "_id": "1",
  "_version": 2,
  "result": "deleted",
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "_seq_no": 1,
  "_primary_term": 15
}
```

## 响应正文字段

字段 | 描述
:--- | :---
_index | 索引的名称。
_id | 文档的 ID。
_version | 文档的版本。
_result | 删除操作的结果。
_shards | 有关集群分片的详细信息。
total | 分片总数。
successful | OpenSearch 成功从中删除文档的分片数。
failed | OpenSearch 未能从中删除文档的分片数。
_seq_no | 文档索引时分配的序列号。
_primary_term | 文档索引时分配的主要词项。
