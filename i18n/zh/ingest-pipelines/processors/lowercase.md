---
layout: default
title: Lowercase
parent: 摄取处理器
nav_order: 210
redirect_from:
   - /api-reference/ingest-apis/processors/lowercase/
---

# Lowercase 处理器

`lowercase` 处理器将特定字段中的所有文本转换为小写字母。

## 语法

以下是 `lowercase` 处理器的语法：

```json
{
  "lowercase": {
    "field": "field_name"
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `lowercase` 处理器的必需和可选参数。

| 参数  | 必需  | 描述  |
|---|---|---|
`field`  | 必需  | 包含要转换数据的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则当字段不存在或为 `null` 时，处理器不会修改文档。默认为 `false`。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。
`target_field`  | 可选  | 存储解析数据的字段名称。默认为 `field`。默认情况下，`field` 会就地更新。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `lowercase-title` 的管道，它使用 `lowercase` 处理器将文档的 `title` 字段转换为小写：

```json
PUT _ingest/pipeline/lowercase-title
{
  "description" : "将 title 字段转换为小写的管道",
  "processors" : [
    {
      "lowercase" : {
        "field" : "title"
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
POST _ingest/pipeline/lowercase-title/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "title": "WAR AND PEACE"
      }
    }
  ]
}
```
{% include copy-curl.html %}

**响应**

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "title": "war and peace"
        },
        "_ingest": {
          "timestamp": "2023-08-22T17:39:39.872671834Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=lowercase-title
{
  "title": "WAR AND PEACE"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
