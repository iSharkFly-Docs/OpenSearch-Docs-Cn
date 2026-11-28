---
layout: default
title: Copy
parent: 摄取处理器
nav_order: 35
redirect_from:
   - /api-reference/ingest-apis/processors/copy/
---

# Copy 处理器

`copy` 处理器将现有字段中的整个对象复制到另一个字段。

## 语法

以下是 `copy` 处理器的语法：

```json
{
    "copy": {
      "source_field": "source_field", 
      "target_field": "target_field",
      "ignore_missing": true,
      "override_target": true,
      "remove_source": true
    }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `copy` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
|---|---|---|
`source_field`  | 必需  | 要复制的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`target_field`  | 必需  | 复制到的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定 `source_field` 的文档。如果设置为 `true`，则当 `source_field` 不存在或为 `null` 时，处理器不会修改文档。默认为 `false`。
`override_target`  | 可选  | 指定如果 `target_field` 在文档中已存在，处理器是否应覆盖它。如果设置为 `true`，处理器将覆盖 `target_field` 的值（如果它已存在）。默认为 `false`。
`remove_source`  | 可选  | 指定处理器是否应在复制后移除 `source_field`。如果设置为 `true`，处理器将从文档中移除 `source_field`。默认为 `false`。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `copy_object` 的管道，它将嵌套对象从一个字段复制到根级别：

```json
PUT /_ingest/pipeline/copy_object
{
  "description": "复制对象的管道。",
  "processors": [
    {
      "copy": {
        "source_field": "message.content", 
        "target_field":"content",
        "ignore_missing": true,
        "override_target": true,
        "remove_source": true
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
POST _ingest/pipeline/copy_object/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source":{
         "message": {
          "content": {
            "foo": "bar",
            "zoo": [1, 2, 3]
          }
         }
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
          "content": {
            "foo": "bar",
            "zoo": [1, 2, 3]
          }
        },
        "_ingest": {
          "timestamp": "2023-08-24T18:02:13.218986756Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=copy_object
{
  "content": {
    "foo": "bar",
    "zoo": [1, 2, 3]
  }
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
