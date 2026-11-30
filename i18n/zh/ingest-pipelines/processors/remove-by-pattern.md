---
layout: default
title: Remove by pattern 处理器
parent: 摄取处理器
nav_order: 225
redirect_from:
   - /ingest-pipelines/processors/remove_by_pattern/
---

# Remove by pattern 处理器

`remove_by_pattern` 处理器使用指定的通配符模式从文档中删除根级别字段。 

## 语法

以下是 `remove_by_pattern` 处理器的语法: 

```json
{
    "remove_by_pattern": {
        "field_pattern": "field_name_prefix*"
    }
}
```
{% include copy.html %}

## 参数

下表列出了 `remove_by_pattern` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
|---|---|---|
`field_pattern`  | 可选  | 删除匹配指定模式的字段。如果所有元数据字段(如 `_index`、`_version`、`_version_type` 和 `_id`)匹配模式,则忽略它们。此选项仅支持文档中的根级别字段。 |
`exclude_field_pattern`  | 可选  | 删除不匹配指定模式的字段。如果所有元数据字段(如 `_index`、`_version`、`_version_type` 和 `_id`)不匹配模式,则忽略它们。此选项仅支持文档中的根级别字段。`field_pattern` 和 `exclude_field_pattern` 选项是互斥的。 |
`description`  | 可选  | 处理器的简要描述。  |
`if` | 可选 | 运行处理器的条件。 |
`ignore_failure` | 可选 | 指定处理器是否即使在遇到错误时也继续执行。如果设置为 `true`,则忽略失败。默认值为 `false`。 |
`on_failure` | 可选 | 如果处理器失败,要运行的处理器列表。 |
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `remove_fields_by_pattern` 的管道,该管道删除匹配模式 `foo*` 的字段: 

```json
PUT /_ingest/pipeline/remove_fields_by_pattern
{
  "description": "按模式删除字段的管道。",
  "processors": [
    {
      "remove_by_pattern": {
        "field_pattern": "foo*"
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
POST _ingest/pipeline/remove_fields_by_pattern/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source":{
         "foo1": "foo1",
         "foo2": "foo2",
         "bar": "bar"
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "bar": "bar"
        },
        "_ingest": {
          "timestamp": "2023-08-24T18:02:13.218986756Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
PUT testindex1/_doc/1?pipeline=remove_fields_by_pattern
{
  "foo1": "foo1",
  "foo2": "foo2",
  "bar": "bar"
}
```
{% include copy-curl.html %}

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。
