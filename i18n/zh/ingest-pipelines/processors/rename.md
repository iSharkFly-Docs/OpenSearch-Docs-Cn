---
layout: default
title: Rename 处理器
parent: 摄取处理器
nav_order: 227
redirect_from:
   - /api-reference/ingest-apis/processors/rename/
---

# Rename 处理器

`rename` 处理器用于重命名现有字段,也可用于将字段从一个对象移动到另一个对象或移动到根级别。

## 语法

以下是 `rename` 处理器的语法: 

```json
{
    "rename": {
        "field": "field_name",
        "target_field" : "target_field_name"
    }
}
```
{% include copy.html %}

## 参数

下表列出了 `rename` 处理器的必需和可选参数。

参数  | 必需/可选  | 描述  |
---|---|---|
`field`  | 必需  | 要重命名的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。 |
`target_field`  | 必需  | 字段的新名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。 |
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定 `field` 的文档。如果设置为 `true`,则如果 `field` 不存在,处理器不会修改文档。如果设置为 `false`,则如果 `field` 不存在,处理器会失败。默认值为 `false`。 |
`override_target`  | 可选  | 确定当 `target_field` 在文档中存在时会发生什么。如果设置为 `true`,处理器会用新值覆盖现有的 `target_field` 值。如果设置为 `false` 且 `target_field` 存在,处理器会失败。默认值为 `false`。 |
`description`  | 可选  | 处理器的简要描述。  |
`if` | 可选 | 运行处理器的条件。 |
`ignore_failure` | 可选 | 指定处理器是否即使在遇到错误时也继续执行。如果设置为 `true`,则忽略失败。默认值为 `false`。 |
`on_failure` | 可选 | 如果处理器失败,要运行的处理器列表。 |
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `rename_field` 的管道,该管道将对象中的字段移动到根级别: 

```json
PUT /_ingest/pipeline/rename_field
{
  "description": "将字段移动到根级别的管道。",
  "processors": [
    {
      "rename": {
        "field": "message.content",
        "target_field": "content"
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
POST _ingest/pipeline/rename_field/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source":{
         "message": {
           "type": "nginx",
           "content": "192.168.1.10 - - [03/Nov/2023:15:20:45 +0000] \"POST /login HTTP/1.1\" 200 3456"
         }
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
          "message": {
            "type": "nginx"
          },
          "content": "192.168.1.10 - - [03/Nov/2023:15:20:45 +0000] \"POST /login HTTP/1.1\" 200 3456"
        },
        "_ingest": {
          "timestamp": "2024-04-15T07:54:16.010447Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
PUT testindex1/_doc/1?pipeline=rename_field
{
  "message": {
    "type": "nginx",
    "content": "192.168.1.10 - - [03/Nov/2023:15:20:45 +0000] \"POST /login HTTP/1.1\" 200 3456"
  }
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
