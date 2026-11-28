---
layout: default
title: CSV
parent: 摄取处理器
nav_order: 40
redirect_from:
   - /api-reference/ingest-apis/processors/csv/
---

# CSV 处理器

`csv` 处理器用于解析 CSV 并将其存储为文档中的单独字段。处理器会忽略空字段。

## 语法

以下是 `csv` 处理器的语法：

```json
{
  "csv": {
    "field": "field_name",
    "target_fields": ["field1, field2, ..."]
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `csv` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 包含要转换数据的字段名称。支持模板片段。
`target_fields`  | 必需  | 存储解析数据的字段名称。
`description`  | 可选  | 处理器的简要描述。
`empty_value`  | 可选  | 表示不必需或不适用的可选参数。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`ignore_missing`  | 可选 | 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则当字段不存在或为 `null` 时，处理器不会修改文档。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`quote`  | 可选  | 用于引用 CSV 数据中字段的字符。默认为 `"`。
`separator`  | 可选  | 用于分隔 CSV 数据中字段的分隔符。默认为 `,`。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。
`trim`  | 可选  | 如果设置为 `true`，处理器将去除文本开头和结尾的空白。默认为 `false`。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `csv-processor` 的管道，它将 `resource_usage` 拆分为三个新字段，分别命名为 `cpu_usage`、`memory_usage` 和 `disk_usage`：

```json
PUT _ingest/pipeline/csv-processor
{
  "description": "将资源使用情况拆分为单独字段",
  "processors": [
    {
      "csv": {
        "field": "resource_usage",
        "target_fields": ["cpu_usage", "memory_usage", "disk_usage"],
        "separator": ","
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
POST _ingest/pipeline/csv-processor/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "resource_usage": "25,4096,10",
        "memory_usage": "4096",
        "disk_usage": "10",
        "cpu_usage": "25"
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
          "memory_usage": "4096",
          "disk_usage": "10",
          "resource_usage": "25,4096,10",
          "cpu_usage": "25"
        },
        "_ingest": {
          "timestamp": "2023-08-22T16:40:45.024796379Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=csv-processor
{
  "resource_usage": "25,4096,10"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
