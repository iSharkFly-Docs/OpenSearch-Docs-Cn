---
layout: default
title: 索引文档
parent: 文档 API
nav_order: 1
redirect_from: 
 - /opensearch/rest-api/document-apis/index-document/
---

# 索引文档
**1.0 版本引入**
{: .label .label-purple}

在搜索数据之前，你必须先添加文档。此操作将单个文档添加到索引中。

## 示例

```json
PUT sample-index/_doc/1
{
  "Description": "To be or not to be, that is the question."
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
PUT <index>/_doc/<_id>
POST <index>/_doc

PUT <index>/_create/<_id>
POST <index>/_create/<_id>
```

## URL 参数

在请求中，你必须指定要添加文档的索引。如果索引尚不存在，OpenSearch 会自动创建索引并添加你的文档。所有其他 URL 参数都是可选的。

参数 | 类型 | 描述 | 必需
:--- | :--- | :--- | :---
&lt;index&gt; | 字符串 | 索引的名称。 | 是
&lt;_id&gt; | 字符串 | 附加到文档的唯一标识符。要自动生成 ID，请在请求中使用 `POST <target>/doc` 而不是 PUT。 | 否
if_seq_no | 整数 | 仅当文档具有指定的序列号时才执行索引操作。 | 否
if_primary_term | 整数 | 仅当文档具有指定的主要词项时才执行索引操作。 | 否
op_type | 枚举 | 指定要对文档完成的操作类型。有效值为 `create`（仅在文档不存在时索引文档）和 `index`。如果请求中包含文档 ID，则默认值为 `index`。否则，默认值为 `create`。 | 否
pipeline | 字符串 | 将索引操作路由到某个管道。 | 否
routing | 字符串 | 用于将索引操作分配到特定分片的值。 | 否
refresh | 枚举 | 如果为 true，OpenSearch 刷新分片以使操作对搜索可见。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 false。 | 否
timeout | 时间 | 等待集群响应的时间。默认为 `1m`。 | 否
version | 整数 | 文档的版本号。 | 否
version_type | 枚举 | 为文档分配特定类型。有效选项为 `external`（如果指定的版本号大于文档的当前版本，则检索文档）和 `external_gte`（如果指定的版本号大于或等于文档的当前版本，则检索文档）。例如，要索引文档的版本 3，请使用 `/_doc/1?version=3&version_type=external`。 | 否
wait_for_active_shards | 字符串 | 在 OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使操作成功。 | 否
require_alias | 布尔值 | 指定目标索引是否必须是索引别名。默认为 false。 | 否

## 请求正文

你的请求正文必须包含要索引的信息。

```json
{
  "Description": "This is just a sample document"
}
```

## 响应
```json
{
  "_index": "sample-index",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

## 响应正文字段

字段 | 描述
:--- | :---
_index | 索引的名称。
_id | 文档的 ID。
_version | 文档的版本。
result | 索引操作的结果。
_shards | 有关集群分片的详细信息。
total | 分片总数。
successful | OpenSearch 成功将文档添加到的分片数。
failed | OpenSearch 未能将文档添加到的分片数。
_seq_no | 文档索引时分配的序列号。
_primary_term | 文档索引时分配的主要词项。
