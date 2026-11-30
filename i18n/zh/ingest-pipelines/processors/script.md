---
layout: default
title: Script 处理器
parent: 摄取处理器
nav_order: 230
---

# Script 摄取处理器

`script` 处理器执行内联和存储的脚本,这些脚本可以在摄取过程中修改或转换 OpenSearch 文档中的数据。处理器使用脚本缓存以提高性能,因为脚本可能会按文档重新编译。有关在 OpenSearch 中使用脚本的信息,请参阅[脚本 API]({{site.url}}{{site.baseurl}}/api-reference/script-apis/index/)。 

以下是 `script` 处理器的语法:

```json
{
  "script": {
    "source": "<script_source>",
    "lang": "<script_language>",
    "params": {
      "<param_name>": "<param_value>"
    }
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `script` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
|---|---|---|
`source`  | 可选  | 要执行的 Painless 脚本。有关更多信息,请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。必须指定 `id` 或 `source` 之一,但不能同时指定两者。如果指定了 `source`,则使用提供的源代码执行脚本。
`id` | 可选 | 先前使用[创建存储脚本 API]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/) 创建的存储脚本的 ID。必须指定 `id` 或 `source` 之一,但不能同时指定两者。如果指定了 `id`,则从具有指定 ID 的存储脚本中检索脚本源。 
`lang`  | 可选  | 脚本的编程语言。默认值为 `painless`。
`params` | 可选 |  可以传递给脚本的参数。
`description`  | 可选  | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定如果处理器在执行期间失败要运行的处理器列表。这些处理器按指定的顺序执行。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `my-script-pipeline` 的管道,该管道使用 `script` 处理器将 `message` 字段转换为大写: 

```json
PUT _ingest/pipeline/my-script-pipeline
{
  "description": "使用 ScriptProcessor 的示例管道",
  "processors": [
    {
      "script": {
        "source": "ctx.message = ctx.message.toUpperCase()",
        "lang": "painless",
        "description": "将 message 字段转换为大写"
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
POST _ingest/pipeline/my-script-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "hello, world!"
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
          "message": "HELLO, WORLD!"
        },
        "_ingest": {
          "timestamp": "2024-05-30T16:24:23.30265405Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
PUT testindex1/_doc/1?pipeline=my-script-pipeline
{
  "message": "hello, world!"
}
```
{% include copy-curl.html %}

响应确认文档已被索引到 `testindex1` 中,并且已索引所有 `message` 字段转换为大写的文档:

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 6,
  "_primary_term": 2
}
```

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。

## 使用参数和修改元数据

在脚本中,`ctx` 变量提供对文档字段和元数据字段(如 `_index`)的访问。在 `params` 中传递的参数在脚本中作为 `params.<name>` 可用。当值作为参数传递时,脚本源在值更改时保持不变,因此 OpenSearch 可以重用编译的脚本。有关更多信息,请参阅[如何使用脚本]({{site.url}}{{site.baseurl}}/scripting/using-scripts/)。

以下请求使用作为参数传递的折扣计算总价格,并更改文档的目标索引:

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      {
        "script": {
          "source": "ctx.total_price = ctx.unit_price * ctx.quantity * (1 - params.discount); ctx._index = params.target_index;",
          "params": {
            "discount": 0.1,
            "target_index": "orders-processed"
          }
        }
      }
    ]
  },
  "docs": [
    {
      "_index": "orders-raw",
      "_source": {
        "unit_price": 20.0,
        "quantity": 3
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应显示计算的 `total_price` 和更改的 `_index`:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "orders-processed",
        "_id": "_id",
        "_source": {
          "quantity": 3,
          "unit_price": 20.0,
          "total_price": 54.0
        },
        "_ingest": {
          "timestamp": "2026-10-14T20:10:38.9908023Z"
        }
      }
    }
  ]
}
```
