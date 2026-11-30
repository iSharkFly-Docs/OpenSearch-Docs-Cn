---
layout: default
title: Fail
parent: 摄取处理器
nav_order: 100
---

# Fail 处理器

`fail` 处理器会引发异常，该异常会停止管道并使索引请求失败。`fail` 处理器的主要用例是在满足某些条件时使索引操作失败，并向客户端返回自定义消息。

以下是 `fail` 处理器的语法：

```json
"fail": { 
  "if": "ctx.foo == 'bar'", 
  "message": "Custom error message" 
  }
```
{% include copy.html %}

## 参数

下表列出了 `fail` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`message` | 必需 | 要包含在失败响应中的自定义错误消息。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)，例如 `Order {% raw %}{{order_id}}{% endraw %} is missing a price`。
`description`  | 可选  | 处理器的简要描述。  |  
`if` | 可选 | 运行处理器的条件。 |  
`ignore_failure` | 可选 | 指定处理器即使遇到错误也继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。 |  
`on_failure` | 可选 | 如果处理器失败，要运行的处理器列表。 |  
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |  

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `fail-log-pipeline` 的管道，该管道使用 `fail` 处理器有意使日志事件的管道执行失败：

```json
PUT _ingest/pipeline/fail-log-pipeline  
{  
  "description": "A pipeline to test the fail processor for log events",  
  "processors": [  
    {  
      "fail": {  
        "if": "ctx.user_info.contains('password') || ctx.user_info.contains('credit card')",  
        "message": "Document containing personally identifiable information (PII) cannot be indexed!"  
      }  
    }  
  ]  
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议您在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/fail-log-pipeline/_simulate  
{  
  "docs": [  
    {  
      "_source": {  
        "user_info": "Sensitive information including credit card"  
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
      "error": {
        "root_cause": [
          {
            "type": "fail_processor_exception",
            "reason": "Document containing personally identifiable information (PII) cannot be indexed!"
          }
        ],
        "type": "fail_processor_exception",
        "reason": "Document containing personally identifiable information (PII) cannot be indexed!"
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=fail-log-pipeline  
{  
  "user_info": "Sensitive information including credit card"  
} 
```
{% include copy-curl.html %}

由于 `user_info` 中存在字符串 `credit card`，该请求无法将日志事件索引到索引 `testindex1` 中。以下响应包括失败处理器中指定的自定义错误消息：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "fail_processor_exception",
        "reason": "Document containing personally identifiable information (PII) cannot be indexed!"
      }
    ],
    "type": "fail_processor_exception",
    "reason": "Document containing personally identifiable information (PII) cannot be indexed!"
  },
  "status": 500
}
```

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

由于管道失败，文档未被索引，因此响应包含 `"found": false`：

```json
{  
  "_index": "testindex1",  
  "_id": "1",  
  "found": false  
}  
```
