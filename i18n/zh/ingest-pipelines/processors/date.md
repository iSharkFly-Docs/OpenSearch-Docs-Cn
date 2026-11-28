---
layout: default
title: Date
parent: 摄取处理器
nav_order: 50
redirect_from:
   - /api-reference/ingest-apis/processors/date/
---

# Date 处理器

`date` 处理器用于从文档字段中解析日期，并将解析后的数据添加到新字段中。默认情况下，解析后的数据存储在 `@timestamp` 字段中。

## 语法示例

以下是 `date` 处理器的语法：

```json
{
  "date": {
    "field": "date_field",
    "formats": ["yyyy-MM-dd'T'HH:mm:ss.SSSZZ"]
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `date` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 包含要转换数据的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`formats`  | 必需 | 预期日期格式的数组。可以是[日期格式]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/date/#formats)或以下格式之一：ISO8601、UNIX、UNIX_MS 或 TAI64N。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`locale`  | 可选  | 解析日期时使用的区域设置。默认为 `ENGLISH`。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`output_format` | 可选 | 用于目标字段的[日期格式]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/date/#formats)。默认为 `yyyy-MM-dd'T'HH:mm:ss.SSSZZ`。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。
`target_field`  | 可选  | 存储解析数据的字段名称。默认目标字段为 `@timestamp`。
`timezone`  | 可选  | 解析日期时使用的时区。默认为 `UTC`。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `date-output-format` 的管道，它使用 `date` 处理器将欧洲日期格式转换为美国日期格式，并添加具有所需 `output_format` 的新字段 `date_us`：

```json
PUT /_ingest/pipeline/date-output-format
{
  "description": "将欧洲日期格式转换为美国日期格式的管道",
  "processors": [
    {
      "date": {
        "field" : "date_european",
        "formats" : ["dd/MM/yyyy", "UNIX"],
        "target_field": "date_us",
        "output_format": "MM/dd/yyy",
        "timezone" : "UTC"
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
POST _ingest/pipeline/date-output-format/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "date_us": "06/30/2023",
        "date_european": "30/06/2023"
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
          "date_us": "06/30/2023",
          "date_european": "30/06/2023"
        },
        "_ingest": {
          "timestamp": "2023-08-22T17:08:46.275195504Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=date-output-format
{
  "date_european": "30/06/2023"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
