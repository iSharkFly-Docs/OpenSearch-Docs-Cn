---
layout: default
title: Grok
parent: 摄取处理器
grand_parent: 摄取管道
nav_order: 140
---

# Grok 处理器

`grok` 处理器用于使用模式匹配解析和结构化非结构化数据。你可以使用 `grok` 处理器从日志消息、Web 服务器访问日志、应用程序日志以及其他遵循一致格式的日志数据中提取字段。

## Grok 基础

`grok` 处理器使用一组预定义模式来匹配输入文本的部分。每个模式由名称和正则表达式组成。例如，模式 `%{IP:ip_address}` 匹配 IP 地址并将其分配给字段 `ip_address`。你可以组合多个模式来创建更复杂的表达式。例如，模式 `%{IP:client} %{WORD:method} %{URIPATHPARM:request} %{NUMBER:bytes %NUMBER:duration}` 匹配 Web 服务器访问日志中的一行，并提取客户端 IP 地址、HTTP 方法、请求 URI、发送的字节数和请求持续时间。

`grok` 处理器基于 [Oniguruma 正则表达式库](https://github.com/kkos/oniguruma/blob/master/doc/RE)构建，支持该库中的所有模式。你可以使用 [Grok Debugger](https://grokdebugger.com/) 工具来测试和调试你的 grok 表达式。

## 语法

以下是 `grok` 处理器的基本语法：

```json
{
  "grok": {
    "field": "your_message",
    "patterns": ["your_patterns"]
  }
}
```
{% include copy-curl.html %}

## 配置参数

要配置 `grok` 处理器，你有各种选项允许你定义模式、匹配特定键和控制处理器的行为。下表列出了 `grok` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 包含要解析文本的字段名称。
`patterns`  | 必需  | 用于匹配和提取命名捕获的 grok 表达式列表。返回列表中第一个匹配的表达式。
`pattern_definitions`  | 可选  | 用于为当前处理器定义自定义模式的模式名称和模式元组字典。如果模式匹配现有名称，它将覆盖预先存在的定义。
`trace_match` | 可选 | 当参数设置为 `true` 时，处理器向已处理的文档添加一个名为 `_grok_match_index` 的字段。此字段包含 `patterns` 数组中成功匹配文档的模式的索引。此信息对于调试和理解哪个模式应用于文档很有用。默认为 `false`。
`description` | 可选 | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`ignore_missing` | 可选 | 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则当字段不存在或为 `null` 时，处理器不会修改文档。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 创建管道

以下步骤指导你使用 `grok` 处理器创建[摄取管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/index/)。

**步骤 1：创建管道**

以下查询创建一个名为 `log_line` 的管道。它使用指定的模式从文档的 `message` 字段中提取字段。在本例中，它提取 `clientip`、`timestamp` 和 `response_status` 字段：

```json
PUT _ingest/pipeline/log_line
{
  "description": "从日志行提取字段",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": ["%{IPORHOST:clientip} %{HTTPDATE:timestamp} %{NUMBER:response_status:int}"]
      }
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 2（可选）：测试管道**

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/alert-icon.png" class="inline-icon" alt="alert icon"/>{:/} **注意**<br>建议在摄取文档之前测试管道。
{: .note}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/log_line/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "127.0.0.1 198.126.12 10/Oct/2000:13:55:36 -0700 200"
      }
    }
  ]
}
```
{% include copy-curl.html %}

**响应**

以下响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "127.0.0.1 198.126.12 10/Oct/2000:13:55:36 -0700 200",
          "response_status": 200,
          "clientip": "198.126.12",
          "timestamp": "10/Oct/2000:13:55:36 -0700"
        },
        "_ingest": {
          "timestamp": "2023-09-13T21:41:52.064540505Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=log_line
{
  "message": "127.0.0.1 198.126.12 10/Oct/2000:13:55:36 -0700 200"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

## 自定义模式

你可以使用默认模式，也可以使用 `patterns_definitions` 参数向管道添加自定义模式。自定义 grok 模式可以在管道中使用，以从与内置 grok 模式不匹配的日志消息中提取结构化数据。这对于解析来自自定义应用程序的日志消息或解析已以某种方式修改的日志消息很有用。自定义模式遵循简单的结构：每个模式都有一个唯一的名称和定义其匹配行为的相应正则表达式。

以下是如何在配置中包含自定义模式的示例。在此示例中，问题编号在 3 到 4 位数字之间，并解析到 `issue_number` 字段中，状态解析到 `status` 字段中：

```json
PUT _ingest/pipeline/log_line
{
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": ["The issue number %{NUMBER:issue_number} is %{STATUS:status}"],
        "pattern_definitions" : {
          "NUMBER" : "\\d{3,4}",
          "STATUS" : "open|closed"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 追踪匹配的模式

要追踪哪些模式匹配并填充了字段，可以使用 `trace_match` 参数。以下是如何在配置中包含此参数的示例：

```json
PUT _ingest/pipeline/log_line  
{  
  "description": "从日志行提取字段",  
  "processors": [  
    {  
      "grok": {  
        "field": "message",  
        "patterns": ["%{HTTPDATE:timestamp} %{IPORHOST:clientip}", "%{IPORHOST:clientip} %{HTTPDATE:timestamp} %{NUMBER:response_status:int}"],  
        "trace_match": true  
      }  
    }  
  ]  
}  
```
{% include copy-curl.html %}

当你模拟管道时，OpenSearch 返回包含 `grok_match_index` 的 `_ingest` 元数据，如以下输出所示：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "127.0.0.1 198.126.12 10/Oct/2000:13:55:36 -0700 200",
          "response_status": 200,
          "clientip": "198.126.12",
          "timestamp": "10/Oct/2000:13:55:36 -0700"
        },
        "_ingest": {
          "_grok_match_index": "1",
          "timestamp": "2023-11-02T18:48:40.455619084Z"
        }
      }
    }
  ]
}
```
