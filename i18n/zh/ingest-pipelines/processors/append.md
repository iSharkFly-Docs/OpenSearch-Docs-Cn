---
layout: default
title: Append
parent: 摄取处理器
nav_order: 10
redirect_from:
   - /api-reference/ingest-apis/processors/append/
---
 
# Append 处理器

`append` 处理器用于向字段添加值：
- 如果字段是数组，`append` 处理器将指定的值追加到该数组。
- 如果字段是标量字段，`append` 处理器将其转换为数组并将指定的值追加到该数组。
- 如果字段不存在，`append` 处理器将创建一个包含指定值的数组。

### 语法

以下是 `append` 处理器的语法：

```json
{
  "append": {
    "field": "your_target_field",
    "value": ["your_appended_value"]
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `append` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 包含要追加数据的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`value`  | 必需  | 要追加的值。可以是静态值或从现有字段派生的动态值。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `user-behavior` 的管道，其中包含一个 append 处理器。它将每个新摄取到 OpenSearch 的文档的 `page_view` 追加到名为 `event_types` 的数组字段中：

```json
PUT _ingest/pipeline/user-behavior
{
  "description": "追加事件类型的管道",
  "processors": [
    {
      "append": {
        "field": "event_types",
        "value": ["page_view"]
      }
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 2（可选）：测试管道**

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/user-behavior/_simulate
{
  "docs":[
    {
      "_source":{
      }
    }
  ]
}
```
{% include copy-curl.html %}

**响应**

以下响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "event_types": [
            "page_view"
          ]
        },
        "_ingest": {
          "timestamp": "2023-08-28T16:55:10.621805166Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=user-behavior
{
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

由于文档不包含 `event_types` 字段，因此会创建一个数组字段，并将事件追加到该数组中：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 2,
  "_seq_no": 1,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "event_types": [
      "page_view"
    ]
  }
}
```
