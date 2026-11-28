---
layout: default
title: Drop
parent: 摄取处理器
nav_order: 70
---

# Drop 处理器

`drop` 处理器用于丢弃文档而不索引它们。这对于根据某些条件阻止文档被索引很有用。例如，你可以使用 `drop` 处理器来阻止缺少重要字段或包含敏感信息的文档被索引。

`drop` 处理器在丢弃文档时不会引发任何错误，这使其对于防止索引问题而不会用错误消息堵塞 OpenSearch 日志很有用。

## 语法示例

以下是 `drop` 处理器的语法：

```json
{
  "drop": {
    "if": "ctx.foo == 'bar'"
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `drop` 处理器的必需和可选参数。

参数 | 必需 | 描述
|-----------|-----------|-----------|
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 如果设置为 `true`，则忽略失败。默认为 `false`。有关更多信息，请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。有关更多信息，请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `drop-pii` 的管道，它使用 `drop` 处理器来阻止包含个人身份信息（PII）的文档被索引：

```json
PUT /_ingest/pipeline/drop-pii
{
  "description": "阻止 PII 被索引的管道",
  "processors": [
    {
      "drop": {
        "if" : "ctx.user_info.contains('password') || ctx.user_info.contains('credit card')"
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
POST _ingest/pipeline/drop-pii/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user_info": "包含信用卡的敏感信息"
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 响应

以下示例响应确认管道按预期工作（文档已被丢弃）：

```json
{
  "docs": [
    null
  ]
}
```
{% include copy-curl.html %}

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=drop-pii
{
  "user_info": "包含信用卡的敏感信息"
}
```
{% include copy-curl.html %}

以下响应确认 ID 为 `1` 的文档未被索引：

{
  "_index": "testindex1",
  "_id": "1",
  "_version": -3,
  "result": "noop",
  "_shards": {
    "total": 0,
    "successful": 0,
    "failed": 0
  }
}
{% include copy-curl.html %}
