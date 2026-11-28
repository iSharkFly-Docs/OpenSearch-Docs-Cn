---
layout: default
title: 更新文档
parent: 文档 API
nav_order: 10
redirect_from: 
 - /opensearch/rest-api/document-apis/update-document/
---

# 更新文档
**1.0 版本引入**
{: .label .label-purple }

如果你需要更新索引中文档的字段，可以使用更新文档 API 操作。你可以通过指定要在索引中的新数据或在请求正文中包含脚本来完成此操作，OpenSearch 运行该脚本来更新文档。默认情况下，更新操作仅更新索引中存在的文档。如果文档不存在，API 返回错误。要_更新插入_文档（更新存在的文档或索引新文档），请使用 [upsert](#upsert) 操作。

## 示例

```json
POST /sample-index1/_update/1
{
  "doc": {
    "first_name" : "Bruce",
    "last_name" : "Wayne"
  }
}
```
{% include copy-curl.html %}

## 脚本示例

```json
POST /test-index1/_update/1
{
  "script" : {
    "source": "ctx._source.secret_identity = \"Batman\""
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /<index>/_update/<_id>
```

## URL 参数

参数 | 类型 | 描述 | 必需
:--- | :--- | :--- | :---
&lt;index&gt; | 字符串 | 索引的名称。 | 是
&lt;_id&gt; | 字符串 | 要更新的文档的 ID。 | 是
if_seq_no | 整数 | 仅当文档具有指定的序列号时才执行更新操作。 | 否
if_primary_term | 整数 | 如果文档具有指定的主要词项，则执行更新操作。 | 否
lang | 字符串 | 脚本的语言。默认为 `painless`。 | 否
require_alias | 布尔值 | 指定目标是否必须是索引别名。默认为 false。 | 否
refresh | 枚举 | 如果为 true，OpenSearch 刷新分片以使操作对搜索可见。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。 | 否
retry_on_conflict | 整数 | 如果存在文档冲突，OpenSearch 应重试操作的次数。默认为 0。 | 否
routing | 字符串 | 将更新操作路由到特定分片的值。 | 否
_source | 布尔值或列表 | 是否在响应正文中包含 `_source` 字段。默认为 `false`。此参数还支持逗号分隔的源字段列表，用于在查询响应中包含多个源字段。 | 否
_source_excludes | 列表 | 要在查询响应中排除的源字段的逗号分隔列表。 | 否
_source_includes | 列表 | 要包含在查询响应中的源字段的逗号分隔列表。 | 否
timeout | 时间 | 等待集群响应的时间。 | 否
wait_for_active_shards | 字符串 | 在 OpenSearch 处理更新请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使操作成功。 | 否

## 请求正文

你的请求正文必须包含要更新文档的信息。如果你只想替换文档中的某些字段，你的请求正文必须包含一个 `doc` 对象，其中包含要更新的字段：

```json
{
  "doc": {
    "first_name": "Thomas",
    "last_name": "Wayne"
    }
}
```

你还可以使用脚本告诉 OpenSearch 如何更新你的文档：

```json
{
  "script" : {
    "source": "ctx._source.oldValue += params.newValue",
    "lang": "painless",
    "params" : {
      "newValue" : 10
    }
  }
}
```

## 更新插入

更新插入是一种根据对象中的信息有条件地更新现有文档或插入新文档的操作。

在以下示例中，如果文档已存在，`upsert` 操作会更新 `first_name` 和 `last_name` 字段。如果文档不存在，则使用 `upsert` 对象中的内容索引新文档。

```json
POST /sample-index1/_update/1
{
  "doc": {
    "first_name": "Martha",
    "last_name": "Rivera"
  },
  "upsert": {
    "last_name": "Oliveira",
    "age": "31"
  }
}
```

## 响应
```json
{
  "_index": "sample-index1",
  "_id": "1",
  "_version": 3,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "_seq_no": 4,
  "_primary_term": 17
}
```

## 响应正文字段

字段 | 描述
:--- | :---
_index | 索引的名称。
_id | 文档的 ID。
_version | 文档的版本。
result | 更新操作的结果。
_shards | 有关集群分片的详细信息。
total | 分片总数。
successful | OpenSearch 成功更新文档的分片数。
failed | OpenSearch 未能更新文档的分片数。
_seq_no | 文档索引时分配的序列号。
_primary_term | 文档索引时分配的主要词项。
