---
layout: default
title: KV
parent: 摄取处理器
nav_order: 200
redirect_from:
   - /api-reference/ingest-apis/processors/lowercase/
---

# KV 处理器

`kv` 处理器自动提取 `key=value` 格式的特定事件字段或消息。这种结构化格式通过根据键和值进行分组来组织你的数据。它对于分析、可视化和使用数据很有帮助，例如用户行为分析、性能优化或安全调查。

## 示例

以下是 `kv` 处理器的语法：

```json
{
  "kv": {
    "field": "message",
    "field_split": " ",
    "value_split": " "
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `kv` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
`field`  | 必需  | 包含要解析数据的字段名称。
`field_split` | 必需 | 用于键值对分割的正则表达式模式。
`value_split` | 必需 | 用于在键值对中分割键和值的正则表达式模式，例如等号 `=` 或冒号 `:`。
`exclude_keys` | 可选 | 要从文档中排除的键。默认为 `null`。
`include_keys` | 可选 | 用于过滤和插入的键。默认为包含所有键。
`prefix` | 可选 | 要添加到提取键的前缀。默认为 `null`。
`strip_brackets` | 可选 | 如果设置为 `true`，则从提取的值中去除括号（`()`、`<>` 或 `[]`）和引号（`'` 或 `"`）。默认为 `false`。
`trim_key` | 可选 | 要从提取键中修剪的字符串。
`trim value` | 可选 | 要从提取值中修剪的字符串。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定字段的文档。默认为 `false`。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。
`target_field`  | 可选  | 插入提取键的字段名称。默认为 `null`。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `kv-pipeline` 的管道，它使用 `kv` 处理器提取文档的 `message` 字段：

```json
PUT _ingest/pipeline/kv-pipeline
{
  "description" : "提取用户配置文件数据的管道",
  "processors" : [
    {
      "kv" : {
        "field" : "message",
        "field_split": " ",
        "value_split": "="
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
POST _ingest/pipeline/kv-pipeline/_simulate

```json
{  
  "docs": [  
    {  
      "_index": "testindex1",  
      "_id": "1",  
      "_source":{  
         "message": "goodbye=everybody hello=world"  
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
          "hello": "world",  
          "message": "goodbye=everybody hello=world",  
          "goodbye": "everybody"  
        },  
        "_ingest": {  
          "timestamp": "2023-12-06T09:59:21.823292Z"  
        }  
      }  
    }  
  ]  
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=kv-pipeline

```json
{  
  "message": "goodbye=everybody hello=world"  
}  
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
