---
layout: default
title: 多重获取文档
parent: 文档 API
nav_order: 30
redirect_from: 
 - /opensearch/rest-api/document-apis/multi-get/
---

# 多重获取文档
**1.0 版本引入**
{: .label .label-purple }

多重获取操作允许你在一个请求中运行多个 GET 操作，因此你可以获取所有符合条件的文档。

## 路径和 HTTP 方法

```
GET _mget
GET <index>/_mget
POST _mget
POST <index>/_mget
```

## URL 参数

所有多重获取 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :--- | :---
&lt;index&gt; | 字符串 | 要从中检索文档的索引名称。
preference | 字符串 | 指定 OpenSearch 应在哪些节点或分片上执行多重获取操作。默认为随机。
realtime | 布尔值 | 指定操作是否应实时运行。如果为 false，操作将等待索引刷新以分析源以检索数据，这使操作接近实时。默认为 `true`。
refresh | 布尔值 | 如果为 true，OpenSearch 刷新分片以使多重获取操作可用于搜索结果。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。
routing | 字符串 | 用于将多重获取操作路由到特定分片的值。
stored_fields | 布尔值 | 指定 OpenSearch 是否应从索引而不是文档的 `_source` 检索文档字段。默认为 `false`。
_source | 字符串 | 是否在查询响应中包含 `_source` 字段。默认为 `true`。
_source_excludes | 字符串 | 要在查询响应中排除的源字段的逗号分隔列表。
_source_includes | 字符串 | 要包含在查询响应中的源字段的逗号分隔列表。

## 请求正文

如果你没有在请求的 URL 中指定索引，你必须在请求正文中指定目标索引和相关的文档 ID。其他字段是可选的。

字段 | 类型 | 描述 | 必需
:--- | :--- | :--- | :---
docs | 数组 | 你要从中检索数据的文档。可以包含属性：`_id`、`_index`、`_routing`、`_source` 和 `_stored_fields`。如果你在 URL 中指定索引，你可以省略此字段并添加要检索的文档的 ID。 | 如果 URL 中未指定索引，则为是
_id | 字符串 | 文档的 ID。 | 如果在请求正文中指定了 `docs`，则为是
_index | 字符串 | 索引的名称。 | 如果 URL 中未指定索引，则为是
_routing | 字符串 | 具有文档的分片的值。 | 如果在索引文档时使用了路由值，则为是
_source | 对象 | 指定是否从索引返回 `_source` 字段（布尔值）、是否返回特定字段（数组）或是否包含或排除某些字段。 | 否
_source.includes | 数组 | 指定要在查询响应中包含哪些字段。例如，`"_source": { "include": ["Title"] }` 从索引检索 `Title`。 | 否
_source.excludes | 数组 | 指定要在查询响应中排除哪些字段。例如，`"_source": { "exclude": ["Director"] }` 从查询响应中排除 `Director`。 | 否
ids | 数组 | 要检索的文档的 ID。仅当在 URL 中指定索引时才允许。 | 否


#### 未在 URL 中指定索引的示例

```json
GET _mget
{
  "docs": [
  {
    "_index": "sample-index1",
    "_id": "1"
  },
  {
    "_index": "sample-index2",
    "_id": "1",
    "_source": {
      "include": ["Length"]
    }
  }
  ]
}
```
{% include copy-curl.html %}

#### 在 URL 中指定索引的示例

```json
GET sample-index1/_mget
{
  "docs": [
    {
      "_id": "1",
      "_source": false
    },
    {
      "_id": "2",
      "_source": [ "Director", "Title" ]
    }
  ]
}
```
{% include copy-curl.html %}

#### 示例响应
```json
{
  "docs": [
    {
      "_index": "sample-index1",
      "_id": "1",
      "_version": 4,
      "_seq_no": 5,
      "_primary_term": 19,
      "found": true,
      "_source": {
        "Title": "Batman Begins",
        "Director": "Christopher Nolan"
      }
    },
    {
      "_index": "sample-index2",
      "_id": "1",
      "_version": 1,
      "_seq_no": 6,
      "_primary_term": 19,
      "found": true,
      "_source": {
        "Title": "The Dark Knight",
        "Director": "Christopher Nolan"
      }
    }
  ]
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
