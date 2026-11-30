---
layout: default
title: URL decode（URL 解码）
parent: 摄取处理器
nav_order: 320
---

# URL decode 处理器

`urldecode` 处理器对于解码日志数据或其他文本字段中的 URL 编码字符串非常有用。这可以使数据更具可读性和更易于分析，特别是在处理包含特殊字符或空格的 URL 或查询参数时。对于数组字段，处理器会解码每个字符串元素。百分号编码的字符和加号都会被解码；例如，`wireless+mouse%21` 变成 `wireless mouse!`。

以下是 `urldecode` 处理器的语法：

```json
{
  "urldecode": {
    "field": "field_to_decode",
    "target_field": "decoded_field"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `urldecode` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field`  | 必需  | 包含要解码的 URL 编码字符串的字段。 |
`target_field`  | 可选  | 存储解码字符串的字段。如果未指定，则解码的字符串存储在与原始编码字符串相同的字段中。 |
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定 `field` 的文档。如果设置为 `true`，则处理器忽略 `field` 中的缺失值并保持 `target_field` 不变。默认为 `false`。 |
`description`  | 可选  | 处理器的简要描述。  |
`if` | 可选 | 运行处理器的条件。 |
`ignore_failure` | 可选 | 指定处理器即使遇到错误也继续运行。如果设置为 `true`，则忽略失败。默认为 `false`。 |
`on_failure` | 可选 | 如果处理器失败则运行的处理器列表。 |
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `urldecode_pipeline` 的管道，该管道使用 `urldecode` 处理器解码 `encoded_url` 字段中的 URL 编码字符串，并将解码的字符串存储在 `decoded_url` 字段中：

```json
PUT _ingest/pipeline/urldecode_pipeline
{
  "description": "Decode URL-encoded strings",
  "processors": [
    {
      "urldecode": {
        "field": "encoded_url",
        "target_field": "decoded_url"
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
POST _ingest/pipeline/urldecode_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "encoded_url": "https://example.com/search?q=hello%20world"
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
          "decoded_url": "https://example.com/search?q=hello world",
          "encoded_url": "https://example.com/search?q=hello%20world"
        },
        "_ingest": {
          "timestamp": "2024-04-25T23:16:44.886165001Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=urldecode_pipeline
{
  "encoded_url": "https://example.com/search?q=hello%20world"
}
```
{% include copy-curl.html %}

前面的请求将文档索引到 `testindex1` 索引中。`urldecode_pipeline` 解码 `encoded_url` 值并将结果存储在 `decoded_url` 字段中，如以下响应所示：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 67,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 68,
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
