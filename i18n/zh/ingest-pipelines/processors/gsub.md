---
layout: default
title: gsub 处理器
parent: 摄取处理器
nav_order: 125
---

<!-- vale off -->
# Gsub 处理器
<!-- vale on -->

`gsub` 处理器对传入文档中的字符串字段执行正则表达式搜索和替换操作。如果字段包含字符串数组,则该操作应用于数组中的所有元素。但是,如果字段包含非字符串值,处理器会抛出异常。`gsub` 处理器的使用场景包括从日志消息或用户生成的内容中删除敏感信息,规范化数据格式或约定(例如,转换日期格式、删除特殊字符),以及从字段值中提取或转换子字符串以进行进一步处理或分析。

以下是 `gsub` 处理器的语法:

```json
"gsub": {
  "field": "field_name",
  "pattern": "regex_pattern",
  "replacement": "replacement_string"
}
```
{% include copy.html %}

## 参数

下表列出了 `gsub` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 要应用替换的字段。
`pattern` | 必需 | 要替换的模式。
`replacement` | 必需 | 将替换匹配模式的字符串。
`target_field` | 可选 | 存储解析数据的字段名称。如果未指定 `target_field`,解析的数据将替换 `field` 字段中的原始数据。默认值为 `field`。
`description` | 可选 | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_missing` | 可选 | 指定处理器是否应忽略不包含指定字段或字段为 `null` 的文档。默认值为 `false`。
`ignore_failure` | 可选 | 指定处理器是否即使在遇到错误时也继续执行。如果设置为 `true`,则忽略失败。默认值为 `false`。
`on_failure` | 可选 | 如果处理器失败,要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `gsub_pipeline` 的管道,该管道使用 `gsub` 处理器将 `message` 字段中所有出现的 `error` 替换为 `warning`:

```json
PUT _ingest/pipeline/gsub_pipeline
{
  "description": "将 'message' 字段中的 'error' 替换为 'warning'",
  "processors": [
    {
      "gsub": {
        "field": "message",
        "pattern": "error",
        "replacement": "warning"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2(可选):测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道,请运行以下查询:

```json
POST _ingest/pipeline/gsub_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "This is an error message"
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下响应确认管道按预期工作:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "This is an warning message"
        },
        "_ingest": {
          "timestamp": "2024-05-22T19:47:00.645687211Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `logs` 的索引中:

```json
PUT logs/_doc/1?pipeline=gsub_pipeline
{
  "message": "This is an error message"
}
```
{% include copy-curl.html %}

以下响应显示请求已将文档索引到名为 `logs` 的索引中,并且 `gsub` 处理器已将 `message` 字段中所有出现的 `error` 替换为 `warning`:

```json
{
  "_index": "logs",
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

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET logs/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。
