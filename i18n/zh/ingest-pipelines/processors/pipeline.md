---
layout: default
title: Pipeline 处理器
parent: 摄取处理器
nav_order: 220
---

# Pipeline 处理器

`pipeline` 处理器允许管道引用和包含另一个预定义的管道。当您有一组需要在多个管道之间共享的通用处理器时,这会很有用。您可以创建一个包含共享处理器的单独基础管道,而不是在每个管道中重新定义这些通用处理器,然后使用 pipeline 处理器从其他管道引用该基础管道。

以下是 `pipeline` 处理器的语法:

```json
{
  "pipeline": {
    "name": "general-pipeline"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `pipeline` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`name` | 必需	| 要执行的管道名称。支持[模板片段](#selecting-a-pipeline-dynamically)。
`description` | 可选 | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定处理处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`tag` | 可选 | 处理器的标识符。对于调试和指标很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `general-pipeline` 的管道,该管道将 `protocol` 字段转换为大写并删除 `name` 字段:

```json
PUT _ingest/pipeline/general-pipeline  
{  
  "description": "一个通用管道",  
  "processors": [  
    {  
      "uppercase": {  
        "field": "protocol"  
      }  
    },  
    {  
      "remove": {  
        "field": "name"  
      }  
    }  
  ]  
}
```
{% include copy-curl.html %}

以下查询创建名为 `outer-pipeline` 的管道,该管道使用 `pipeline` 处理器运行 `general-pipeline`:

```json
PUT _ingest/pipeline/outer-pipeline  
{  
  "description": "引用通用管道的外部管道",  
  "processors": [  
    {  
      "pipeline": {  
        "name": "general-pipeline"  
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
POST _ingest/pipeline/outer-pipeline/_simulate
{  
  "docs": [  
    {  
      "_source": {  
        "protocol": "https",  
        "name":"test"  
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
          "protocol": "HTTPS"  
        },  
        "_ingest": {  
          "timestamp": "2024-05-24T02:43:43.700735801Z"  
        }  
      }  
    }  
  ]  
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
POST testindex1/_doc/1?pipeline=outer-pipeline  
{  
  "protocol": "https",  
  "name": "test"  
}  
```
{% include copy-curl.html %}

请求将文档索引到 `testindex1` 索引中,并将 `protocol` 字段转换为大写并删除 `name` 字段,如以下响应所示:

```json
{  
  "_index": "testindex1",  
  "_id": "1",  
  "_version": 2,  
  "result": "created",  
  "_shards": {  
    "total": 2,  
    "successful": 2,  
    "failed": 0  
  },  
  "_seq_no": 1,  
  "_primary_term": 1  
}  
```

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。

## 动态选择管道

`name` 参数支持模板片段,因此您可以根据文档中的字段值选择要运行的管道。以下请求创建一个解析 NGINX 日志的管道:

```json
PUT _ingest/pipeline/logs-nginx
{
  "processors": [
    {
      "set": {
        "field": "parsed_by",
        "value": "{% raw %}{{_ingest.pipeline}}{% endraw %}"
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下请求创建一个管道,该管道运行名为 `logs-` 后跟文档的 `service` 字段值的管道:

```json
PUT _ingest/pipeline/logs-router
{
  "processors": [
    {
      "set": {
        "field": "routed_by",
        "value": "{% raw %}{{_ingest.pipeline}}{% endraw %}"
      }
    },
    {
      "pipeline": {
        "name": "logs-{% raw %}{{service}}{% endraw %}"
      }
    }
  ]
}
```
{% include copy-curl.html %}

索引一个 `service` 字段为 `nginx` 的文档:

```json
PUT logs/_doc/1?pipeline=logs-router
{
  "service": "nginx",
  "message": "GET /index.html 200"
}
```
{% include copy-curl.html %}

检索文档:

```json
GET logs/_doc/1
```
{% include copy-curl.html %}

响应显示 `logs-router` 管道运行了 `logs-nginx` 管道:

```json
{
  "_index": "logs",
  "_id": "1",
  "_version": 1,
  "_seq_no": 0,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "parsed_by": "logs-nginx",
    "service": "nginx",
    "message": "GET /index.html 200",
    "routed_by": "logs-router"
  }
}
```

如果解析的管道不存在,或者运行它会创建一个管道运行自身的循环,则 `pipeline` 处理器失败。

## 访问当前管道名称

`_ingest.pipeline` 摄取元数据字段包含当前正在运行的管道的 ID。在前面的示例中,`routed_by` 字段包含 `logs-router`,`parsed_by` 字段包含 `logs-nginx`,因为每个 `set` 处理器在不同的管道中运行。内部管道完成后,`_ingest.pipeline` 再次包含外部管道的 ID。
