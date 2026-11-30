---
layout: default
title: 条件执行
has_children: true
nav_order: 40
---

# 条件执行

在摄取管道中，您可以使用可选的 `if` 参数控制处理器是否运行。这允许根据传入文档内容有条件地执行处理器。条件被编写为 Painless 脚本，并针对文档上下文（`ctx`）进行评估。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。

## 基本条件执行

每个处理器都可以包含一个 `if` 子句。如果条件评估为 `true`，则处理器运行；否则，它将被跳过。

在条件中，`ctx` 是只读的。条件可以读取文档字段，但不能添加、更改或删除它们。要有条件地修改文档，请将修改放在处理器中，并仅使用条件来决定处理器是否运行。

### 示例：丢弃调试级别的日志

以下管道丢弃 `log_level` 字段等于 `debug` 的任何文档：

```json
PUT _ingest/pipeline/drop_debug_logs
{
  "processors": [
    {
      "drop": {
        "if": "ctx.log_level == 'debug'"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 示例索引请求

```json
POST logs/_doc/1?pipeline=drop_debug_logs
{
  "message": "User logged in",
  "log_level": "debug"
}
```
{% include copy-curl.html %}

由于条件评估为 `true`，此文档被丢弃：

```json
{
  "_index": "logs",
  "_id": "1",
  "_version": -3,
  "result": "noop",
  "_shards": {
    "total": 0,
    "successful": 0,
    "failed": 0
  }
}
```

## 使用嵌套字段时的空安全字段检查

在使用嵌套字段时，重要的是避免空指针异常。在 Painless 脚本中使用空安全的 `?.` 运算符。

### 示例：基于嵌套字段丢弃文档

以下 drop 处理器仅在嵌套的 `app.env` 字段存在且等于 `debug` 时才执行：

```json
PUT _ingest/pipeline/drop_debug_env
{
  "processors": [
    {
      "drop": {
        "if": "ctx.app?.env == 'debug'"
      }
    }
  ]
}
```
{% include copy-curl.html %}

如果未配置空安全的 `?.` 运算符，索引任何不包含 `app` 对象的文档都会触发以下空指针异常：

```json
{
  "error": "IngestProcessorException[ScriptException[runtime error]; nested: NullPointerException[Cannot invoke \"Object.getClass()\" because \"callArgs[0]\" is null];]",
  "status": 400
}
```

## 处理扁平化字段

如果您的文档有扁平化字段，例如 `"app.env": "debug"`，请使用 [`dot_expander`]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/dot-expander/) 处理器将其转换为嵌套结构：

```json
PUT _ingest/pipeline/drop_debug_env
{
  "processors": [
    {
      "dot_expander": {
        "field": "app.env"
      }
    },
    {
      "drop": {
        "if": "ctx.app?.env == 'debug'"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 条件中的安全方法调用

`?.` 运算符在对象为 `null` 时返回 `null`，而 `==` 运算符处理 `null` 值，因此诸如 `ctx.app?.env == 'debug'` 之类的条件是空安全的。但是，对 `null` 值调用方法会导致空指针异常。例如，对于不包含 `app.env` 字段的文档，`ctx.app?.env.equalsIgnoreCase('debug')` 会失败，因为 `ctx.app?.env` 返回 `null`。

要使方法调用空安全，请对常量调用该方法（它永远不会为 `null`），并将字段作为参数传递：

```json
{
  "drop": {
    "if": "'debug'.equalsIgnoreCase(ctx.app?.env)"
  }
}
```

如果没有可以对常量调用的方法，请在调用方法之前显式检查 `null`：

```json
{
  "drop": {
    "if": "ctx.app?.env != null && ctx.app.env.contains('debug')"
  }
}
```

## 完整示例：多步条件管道

以下摄取管道使用三个处理器：

1. `set`：如果 `user` 字段中没有提供值，则将 `user` 字段设置为 `guest`。
2. `set`：如果提供了 `status_code` 且大于或等于 `400`，则将 `error` 字段设置为 `true`。
3. `drop`：如果 `app.env` 字段等于 `debug`，则丢弃整个文档。

```json
PUT _ingest/pipeline/logs_processing
{
  "processors": [
    {
      "set": {
        "field": "user",
        "value": "guest",
        "if": "ctx.user == null"
      }
    },
    {
      "set": {
        "field": "error",
        "value": true,
        "if": "ctx.status_code != null && ctx.status_code >= 400"
      }
    },
    {
      "drop": {
        "if": "ctx.app?.env == 'debug'"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 模拟管道

以下模拟请求将条件逻辑应用于三个文档：

```json
POST _ingest/pipeline/logs_processing/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "Successful login",
        "status_code": 200
      }
    },
    {
      "_source": {
        "message": "Database error",
        "status_code": 500,
        "user": "alice"
      }
    },
    {
      "_source": {
        "message": "Debug mode trace",
        "app": { "env": "debug" }
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应演示了处理器如何根据每个条件做出响应：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "status_code": 200,
          "message": "Successful login",
          "user": "guest"
        },
        "_ingest": {
          "timestamp": "2025-04-16T14:04:35.923159885Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "status_code": 500,
          "message": "Database error",
          "error": true,
          "user": "alice"
        },
        "_ingest": {
          "timestamp": "2025-04-16T14:04:35.923198551Z"
        }
      }
    },
    null
  ]
}
```

