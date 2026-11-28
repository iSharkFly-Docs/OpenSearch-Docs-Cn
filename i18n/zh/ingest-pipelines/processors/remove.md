---
layout: default
title: Remove
parent: 摄取处理器
nav_order: 230
redirect_from:
   - /api-reference/ingest-apis/processors/remove/
---

# Remove 处理器

`remove` 处理器用于从文档中移除字段。

## 语法

以下是 `remove` 处理器的语法：

```json
{
    "remove": {
        "field": "field_name"
    }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `remove` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
|---|---|---|
`field`  | 可选  | 包含要移除数据的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。元数据字段 `_index`、`_version`、`_version_type` 和 `_id` 无法移除。如果指定了 `version`，则无法从摄取的文档中移除 `_id`。
`exclude_field`  | 可选  | 要保留的字段名称。除元数据字段外的所有其他字段都将被移除。`exclude_field` 和 `field` 选项是互斥的。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `remove_ip` 的管道，它从文档中移除 `ip_address` 字段：

```json
PUT /_ingest/pipeline/remove_ip
{
  "description": "排除 ip_address 字段的管道。",
  "processors": [
    {
      "remove": {
        "field": "ip_address"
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
POST _ingest/pipeline/remove_ip/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source":{
         "ip_address": "203.0.113.1",
         "name": "John Doe"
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
          "name": "John Doe"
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
PUT testindex1/_doc/1?pipeline=remove_ip
{
  "ip_address": "203.0.113.1",
  "name": "John Doe"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
