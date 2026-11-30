---
layout: default
title: Trim（修剪）
parent: 摄取处理器
nav_order: 300
---

# Trim 处理器

`trim` 处理器用于从指定字段中删除前导和尾随空白字符。值内的空白不会被删除。对于数组字段，处理器会修剪每个字符串元素。

以下是 `trim` 处理器的语法：

```json
{
  "trim": {
    "field": "field_to_trim",
    "target_field": "trimmed_field"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `trim` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 
:---|:---|:---
`field` | 必需 | 包含要修剪的文本的字段。
`target_field` | 可选 | 存储修剪后文本的字段。如果未指定，则就地更新字段。
`ignore_missing` | 可选 | 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则处理器忽略字段中的缺失值并保持 `target_field` 不变。默认为 `false`。
`description` | 可选 | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器即使遇到错误也继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 如果处理器失败则运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `trim_pipeline` 的管道，该管道使用 `trim` 处理器从 `raw_text` 字段中删除前导和尾随空白，并将修剪后的文本存储在 `trimmed_text` 字段中：

```json
PUT _ingest/pipeline/trim_pipeline
{
  "description": "Trim leading and trailing white space",
  "processors": [
    {
      "trim": {
        "field": "raw_text",
        "target_field": "trimmed_text"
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
POST _ingest/pipeline/trim_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "raw_text": "   Hello, world!   "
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
          "raw_text": "   Hello, world!   ",
          "trimmed_text": "Hello, world!"
        },
        "_ingest": {
          "timestamp": "2024-04-26T20:58:17.418006805Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=trim_pipeline
{
  "raw_text": "   Hello, world!   "
}
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中。`trim_pipeline` 修剪 `raw_text` 值并将结果存储在 `trimmed_text` 字段中，如以下响应所示：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 68,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 70,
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
