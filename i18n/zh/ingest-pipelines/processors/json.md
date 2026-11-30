---
layout: default
title: JSON 处理器
parent: 摄取处理器
nav_order: 170
---

# JSON 处理器

`json` 处理器将 JSON 格式的字符串解析为结构化数据,这对于各种数据处理和增强任务很有用。处理器解析所有 JSON 数据类型:对象、数组、字符串、数字、布尔值和 `null`。例如,字符串 `"[1,2,3]"` 被解析为数组,字符串 `"42"` 被解析为数字。

以下是 `json` 处理器的语法:

```json
{
  "json": {
    "field": "<field_name>",
    "target_field": "<target_field_name>",
    "add_to_root": <boolean>
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `json` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 包含要反序列化的 JSON 格式字符串的字段名称。
`target_field` | 可选 | 存储反序列化 JSON 数据的字段名称。如果未提供,数据将存储在 `field` 字段中。如果 `target_field` 存在,其现有值将被新的 JSON 数据覆盖。
`add_to_root` | 可选 | 一个布尔标志,用于确定反序列化的 JSON 数据应添加到文档的根 (`true`) 还是存储在 target_field (`false`) 中。如果 `add_to_root` 为 `true`,则 `target_field` 无效。解析的字段会覆盖具有相同名称的根字段。如果 `add_to_root` 为 `true` 且解析的值不是 JSON 对象,则处理器失败。默认值为 `false`。 
`description` | 可选 | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure`| 可选 | 指定如果处理器在执行期间失败要运行的处理器列表。这些处理器按指定的顺序执行。 
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `my-json-pipeline` 的管道,该管道使用 `json` 处理器处理 JSON 数据并使用附加信息丰富文档: 

```json
PUT _ingest/pipeline/my-json-pipeline
{
  "description": "使用 JsonProcessor 的示例管道",
  "processors": [
    {
      "json": {
        "field": "raw_data",
        "target_field": "parsed_data",
        "on_failure": [
          {
            "set": {
              "field": "error_message",
              "value": "Failed to parse JSON data"
            }
          },
          {
            "fail": {
              "message": "Failed to process JSON data"
            }
          }
        ]
      }
    },
    {
      "set": {
        "field": "processed_timestamp",
        "value": "{% raw %}{{_ingest.timestamp}}{% endraw %}"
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
POST _ingest/pipeline/my-json-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "raw_data": "{\"name\":\"John\",\"age\":30,\"city\":\"New York\"}"
      }
    },
    {
      "_source": {
        "raw_data": "{\"name\":\"Jane\",\"age\":25,\"city\":\"Los Angeles\"}"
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
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "processed_timestamp": "2024-05-30T15:24:48.064472090Z",
          "raw_data": "{\"name\":\"John\",\"age\":30,\"city\":\"New York\"}",
          "parsed_data": {
            "name": "John",
            "city": "New York",
            "age": 30
          }
        },
        "_ingest": {
          "timestamp": "2024-05-30T15:24:48.06447209Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "processed_timestamp": "2024-05-30T15:24:48.064543006Z",
          "raw_data": "{\"name\":\"Jane\",\"age\":25,\"city\":\"Los Angeles\"}",
          "parsed_data": {
            "name": "Jane",
            "city": "Los Angeles",
            "age": 25
          }
        },
        "_ingest": {
          "timestamp": "2024-05-30T15:24:48.064543006Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `my-index` 的索引中:

```json
PUT my-index/_doc/1?pipeline=my-json-pipeline
{
  "raw_data": "{\"name\":\"John\",\"age\":30,\"city\":\"New York\"}"
}
```
{% include copy-curl.html %}

响应确认已成功索引包含来自 `raw_data` 字段的 JSON 数据的文档:

```json
{
  "_index": "my-index",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 3,
  "_primary_term": 2
}
```

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET my-index/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。
