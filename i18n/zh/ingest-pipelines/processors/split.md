---
layout: default
title: Split（拆分）
parent: 摄取处理器
nav_order: 255
---

# Split 摄取处理器

`split` 处理器用于根据指定的分隔符将字符串字段拆分为子字符串数组。

以下是 `split` 处理器的语法：

```json
{
  "split": {
    "field": "field_to_split",
    "separator": "<delimiter>",
    "target_field": "split_field"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `split` 处理器的必需和可选参数。

参数  | 必需/可选  | 描述 
:--- | :--- | :--- 
`field` | 必需 | 包含要拆分的字符串的字段。
`separator` | 必需 | 用于拆分字符串的分隔符的正则表达式。要在正则表达式中具有特殊含义的字符上拆分，例如 `.` 或 `+`，请对其进行转义，例如 `\\.`。
`preserve_trailing` | 可选 | 如果设置为 `true`，则在结果数组中保留空的尾随字段（例如 `''`）。如果设置为 `false`，则从结果数组中删除空的尾随字段。默认为 `false`。
`target_field` | 可选 | 存储子字符串数组的字段。如果未指定，则就地更新字段。
`ignore_missing` | 可选	| 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则处理器忽略字段中的缺失值并保持 `target_field` 不变。默认为 `false`。
`description` | 可选 | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器即使遇到错误也继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 如果处理器失败则运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `split_pipeline` 的管道，该管道使用 `split` 处理器在逗号字符上拆分 `log_message` 字段，并将结果数组存储在 `log_parts` 字段中：

```json
PUT _ingest/pipeline/split_pipeline
{
  "description": "Split log messages by comma",
  "processors": [
    {
      "split": {
        "field": "log_message",
        "separator": ",",
        "target_field": "log_parts"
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
POST _ingest/pipeline/split_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "log_message": "error,warning,info"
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
          "log_message": "error,warning,info",
          "log_parts": [
            "error",
            "warning",
            "info"
          ]
        },
        "_ingest": {
          "timestamp": "2024-04-26T22:29:23.207849376Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=split_pipeline
{
  "log_message": "error,warning,info"
}
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中，在逗号分隔符上拆分 `log_message` 字段，并在索引之前将结果存储在 `log_parts` 字段中，如以下响应所示：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 70,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 72,
  "_primary_term": 47
}
```

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含已摄取的文档，如步骤 2 中的响应所示进行转换。

## 保留空的尾随字段

默认情况下，`split` 处理器会从结果数组中删除空的尾随元素。以下请求使用和不使用 `preserve_trailing` 拆分相同的值：

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      {
        "split": {
          "field": "colors",
          "separator": ","
        }
      },
      {
        "split": {
          "field": "colors_preserved",
          "separator": ",",
          "preserve_trailing": true
        }
      }
    ]
  },
  "docs": [
    {
      "_source": {
        "colors": "red,green,,",
        "colors_preserved": "red,green,,"
      }
    }
  ]
}
```
{% include copy-curl.html %}

在响应中，`colors` 数组仅包含两个非空元素，而 `colors_preserved` 数组还包含两个空的尾随元素：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "colors": ["red", "green"],
          "colors_preserved": ["red", "green", "", ""]
        },
        "_ingest": {
          "timestamp": "2026-10-14T19:44:03.298240422Z"
        }
      }
    }
  ]
}
```
