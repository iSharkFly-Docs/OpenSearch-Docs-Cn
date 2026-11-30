---
layout: default
title: Join 处理器
parent: 摄取处理器
nav_order: 160
---

# Join 处理器

`join` 处理器将数组的元素连接成单个字符串值,在每个元素之间使用指定的分隔符。如果提供的输入不是数组,它会抛出异常。

以下是 `join` 处理器的语法:

```json
{
  "join": {
    "field": "field_name",
    "separator": "separator_string"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `join` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 应用 join 操作符的字段名称。必须是数组。
`separator` | 必需 | 连接字段值时使用的字符串分隔符。如果未指定,则在不使用分隔符的情况下连接值。
`target_field` | 可选 | 分配清理后值的字段。如果未指定,则就地更新字段。
`description` | 可选 | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器的失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定处理处理器的失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`tag` | 可选 | 处理器的标识符。对于调试和指标很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `example-join-pipeline` 的管道,该管道使用 `join` 处理器连接 `uri` 字段的所有值,使用指定的分隔符 `/` 分隔它们: 

```json
PUT _ingest/pipeline/example-join-pipeline  
{  
  "description": "使用 join 处理器的示例管道",  
  "processors": [  
    {  
      "join": {  
        "field": "uri",  
        "separator": "/"  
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
POST _ingest/pipeline/example-join-pipeline/_simulate  
{  
  "docs": [  
    {  
      "_source": {  
        "uri": [  
          "app",  
          "home",  
          "overview"  
        ]  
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
          "uri": "app/home/overview"  
        },  
        "_ingest": {  
          "timestamp": "2024-05-24T02:16:01.00659117Z"  
        }  
      }  
    }  
  ]  
}  
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
POST testindex1/_doc/1?pipeline=example-join-pipeline  
{  
  "uri": [  
    "app",  
    "home",  
    "overview"  
  ]  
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
