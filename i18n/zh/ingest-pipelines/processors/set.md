---
layout: default
title: Set（设置）
parent: 摄取处理器
nav_order: 240
---

# Set 处理器

`set` 处理器用于添加或更新文档中的字段。它设置一个字段并将其关联到指定的值。如果字段已经存在，则其值会被提供的值替换，除非 `override` 参数设置为 `false`。当 `override` 为 `false` 且指定的字段存在且不为 `null` 时，字段的值保持不变。值为 `null` 的字段始终会被覆盖。

以下是 `set` 处理器的语法：

```json
{
  "description": "...",
  "processors": [
    {
      "set": {
        "field": "new_field",
        "value": "some_value"
      }
    }
  ]
}
```
{% include copy.html %}

## 参数

下表列出了 `set` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 要设置或更新的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`value` | 必需 | 分配给字段的值。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`override` | 可选 | 一个布尔标志，用于确定处理器是否应覆盖字段的现有值。默认为 `true`。
`ignore_empty_value` | 可选 | 一个布尔标志，用于确定处理器是否应忽略 `null` 值或空字符串。默认为 `false`。
`description`  | 可选  | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定在处理器执行期间失败时要运行的处理器列表。这些处理器按指定的顺序执行。
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `set-pipeline` 的管道，该管道使用 `set` 处理器向文档添加一个新字段 `new_field`，其值为 `some_value`：

```json
PUT _ingest/pipeline/set-pipeline
{
  "description": "Adds a new field 'new_field' with the value 'some_value'",
  "processors": [
    {
      "set": {
        "field": "new_field",
        "value": "some_value"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/set-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "existing_field": "value"
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "existing_field": "value",
          "new_field": "some_value"
        },
        "_ingest": {
          "timestamp": "2024-05-30T21:56:15.066180712Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
POST testindex1/_doc?pipeline=set-pipeline
{
  "existing_field": "value"
}
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中，并将 `new_field` 字段设置为 `some_value`，如以下响应所示：

```json
{
  "_index": "testindex1",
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

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含已摄取的文档，如步骤 2 中的响应所示进行转换。

## 从另一个字段复制值

要将值从一个字段复制到另一个字段，请使用模板片段在 `value` 中引用源字段。以下请求将 `customer.address.city` 字段的值复制到 `shipping.city` 字段：

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      {
        "set": {
          "field": "shipping.city",
          "value": "{% raw %}{{{customer.address.city}}}{% endraw %}"
        }
      }
    ]
  },
  "docs": [
    {
      "_source": {
        "customer": {
          "address": {
            "city": "Portland"
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应显示 `shipping.city` 字段包含复制的值：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "shipping": {
            "city": "Portland"
          },
          "customer": {
            "address": {
              "city": "Portland"
            }
          }
        },
        "_ingest": {
          "timestamp": "2026-10-14T19:44:03.269176256Z"
        }
      }
    }
  ]
}
```

模板片段始终生成字符串。例如，复制值为 `24.99` 的数值字段会生成字符串 `"24.99"`。要在保留类型的同时复制值，或复制整个对象，请使用 [`copy` 处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/copy/)。
