---
layout: default
title: 复杂条件
parent: 条件执行
nav_order: 50
---

# 复杂条件

在摄取管道中，处理器中的 `if` 参数可以使用 Painless 脚本评估复杂条件。这些条件有助于微调文档处理，允许高级逻辑，如类型检查、正则表达式和组合多个条件。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。

OpenSearch 会为通过处理器的每个文档评估条件，因此昂贵的条件会降低摄取速度。请尽可能保持条件简单。
{: .tip}

## 编写多语句条件

条件可以包含多个 Painless 语句，例如变量声明和循环，只要它返回布尔值即可。由于 JSON 字符串不能包含换行符，因此请将整个脚本写在一行上，并使用分号分隔语句。在 OpenSearch Dashboards Dev Tools 中，您可以改为将多行脚本括在三引号（`"""`）中。有关更多信息，请参阅[在查询中使用三引号]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/console/#using-triple-quotation-marks-in-queries)。

以下管道从其 `items` 数组中计算订单的总价值，并标记总价值超过 `1000` 的订单以供审核。没有 `items` 字段的订单不会被标记：

```json
PUT _ingest/pipeline/flag_large_orders
{
  "processors": [
    {
      "set": {
        "field": "review_required",
        "value": true,
        "if": "if (ctx.items == null) { return false; } double total = 0; for (def item : ctx.items) { total += item.price * item.quantity; } return total > 1000;"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/flag_large_orders/_simulate
{
  "docs": [
    {
      "_source": {
        "order_id": "A-2001",
        "items": [
          { "name": "Laptop stand", "price": 45.0, "quantity": 2 },
          { "name": "Monitor", "price": 329.0, "quantity": 1 }
        ]
      }
    },
    {
      "_source": {
        "order_id": "A-2002",
        "items": [
          { "name": "Monitor", "price": 329.0, "quantity": 4 }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

第一个订单总计 `419`，未被标记。第二个订单总计 `1316`，因此添加了 `review_required` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "order_id": "A-2001",
          "items": [
            { "name": "Laptop stand", "price": 45.0, "quantity": 2 },
            { "name": "Monitor", "price": 329.0, "quantity": 1 }
          ]
        },
        "_ingest": {
          "timestamp": "2026-10-14T20:23:18.723081887Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "review_required": true,
          "order_id": "A-2002",
          "items": [
            { "name": "Monitor", "price": 329.0, "quantity": 4 }
          ]
        },
        "_ingest": {
          "timestamp": "2026-10-14T20:23:18.723092429Z"
        }
      }
    }
  ]
}
```

## 多条件检查

您可以组合逻辑运算符，如 `&&`（与）、`||`（或）和 `!`（非）来构造更复杂的条件。以下管道将文档标记为 `spam` 并在它们包含高于 `1000` 的 `error_code` 时丢弃它们：

```json
PUT _ingest/pipeline/spammy_error_handler
{
  "processors": [
    {
      "set": {
        "field": "tags",
        "value": ["spam"],
        "if": "ctx.message != null && ctx.message.contains('OutOfMemoryError')"
      }
    },
    {
      "drop": {
        "if": "ctx.tags != null && ctx.tags.contains('spam') && ctx.error_code != null && ctx.error_code > 1000"
      }
    }
  ]
}
```
{% include copy-curl.html %}

您可以使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/spammy_error_handler/_simulate
{
  "docs": [
    { "_source": { "message": "OutOfMemoryError occurred", "error_code": 1200 } },
    { "_source": { "message": "OutOfMemoryError occurred", "error_code": 800 } },
    { "_source": { "message": "All good", "error_code": 200 } }
  ]
}
```
{% include copy-curl.html %}

第一个文档被丢弃，因为它包含 `OutOfMemoryError` 字符串和高于 `1000` 的 `error_code`：

```json
{
  "docs": [
    null,
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "error_code": 800,
          "message": "OutOfMemoryError occurred",
          "tags": [
            "spam"
          ]
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:20:10.704359884Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "error_code": 200,
          "message": "All good"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:20:10.704369801Z"
        }
      }
    }
  ]
}
```

## 类型安全评估

使用 `instanceof` 确保在执行操作之前使用正确的数据类型。以下管道配置为仅在 `message` 是 `String` 类型且长度超过 `10` 个字符时才添加设置为 `true` 的 `processed` 字段：

```json
PUT _ingest/pipeline/string_message_check
{
  "processors": [
    {
      "set": {
        "field": "processed",
        "value": true,
        "if": "ctx.message != null && ctx.message instanceof String && ctx.message.length() > 10"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/string_message_check/_simulate
{
  "docs": [
    { "_source": { "message": "short" } },
    { "_source": { "message": "This is a longer message" } },
    { "_source": { "message": 1234567890 } }
  ]
}
```
{% include copy-curl.html %}

只有第二个文档添加了新字段：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "short"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:28:14.040115261Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "processed": true,
          "message": "This is a longer message"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:28:14.040141469Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": 1234567890
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:28:14.040144844Z"
        }
      }
    }
  ]
}
```


## 使用正则表达式

Painless 脚本支持使用 `=~` 运算符评估正则表达式。有关更多示例和适用于正则表达式的限制，请参阅[正则表达式条件]({{site.url}}{{site.baseurl}}/ingest-pipelines/regex-conditionals/)。以下管道标记以 `192.168.` 开头的可疑 IP 模式：

```json
PUT _ingest/pipeline/flag_suspicious_ips
{
  "processors": [
    {
      "set": {
        "field": "alert",
        "value": "suspicious_ip",
        "if": "ctx.ip != null && ctx.ip =~ /^192\\.168\\.\\d+\\.\\d+$/"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/flag_suspicious_ips/_simulate
{
  "docs": [
    { "_source": { "ip": "192.168.0.1" } },
    { "_source": { "ip": "10.0.0.1" } }
  ]
}
```
{% include copy-curl.html %}

第一个文档添加了 `alert` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "alert": "suspicious_ip",
          "ip": "192.168.0.1"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:32:45.367916428Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "ip": "10.0.0.1"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:32:45.36793772Z"
        }
      }
    }
  ]
}
```

## 组合字段和空值检查

以下管道在 `level` 为 `critical` 且提供了 `timestamp` 时添加设置为 `high` 的 `priority` 字段。脚本还确保所有字段都存在并满足特定条件后再继续：

```json
PUT _ingest/pipeline/critical_log_handler
{
  "processors": [
    {
      "set": {
        "field": "priority",
        "value": "high",
        "if": "ctx.level != null && ctx.level == 'critical' && ctx.timestamp != null"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/critical_log_handler/_simulate
{
  "docs": [
    { "_source": { "level": "critical", "timestamp": "2025-04-01T00:00:00Z" } },
    { "_source": { "level": "info", "timestamp": "2025-04-01T00:00:00Z" } },
    { "_source": { "level": "critical" } }
  ]
}
```
{% include copy-curl.html %}

只有第一个文档添加了 `priority` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "priority": "high",
          "level": "critical",
          "timestamp": "2025-04-01T00:00:00Z"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:39:25.46840371Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "level": "info",
          "timestamp": "2025-04-01T00:00:00Z"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:39:25.46843021Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "level": "critical"
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:39:25.468434835Z"
        }
      }
    }
  ]
}
```

## 多条件处理

以下管道：

- 如果 `env` 字段尚不存在，则添加设置为 `production` 的 `env` 字段。
- 如果 `status` 字段中的值大于或等于 `500`，则添加设置为 `major` 的 `severity` 字段。
- 如果 `env` 字段设置为 `test` 且 `message` 字段包含 `debug`，则丢弃文档。

```json
PUT _ingest/pipeline/advanced_log_pipeline
{
  "processors": [
    {
      "set": {
        "field": "env",
        "value": "production",
        "if": "!ctx.containsKey('env')"
      }
    },
    {
      "set": {
        "field": "severity",
        "value": "major",
        "if": "ctx.status != null && ctx.status >= 500"
      }
    },
    {
      "drop": {
        "if": "ctx.env == 'test' && ctx.message != null && ctx.message.contains('debug')"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下 `_simulate` 请求测试管道：

```json
POST _ingest/pipeline/advanced_log_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "status": 503,
        "message": "Server unavailable"
      }
    },
    {
      "_source": {
        "env": "test",
        "message": "debug log output"
      }
    },
    {
      "_source": {
        "status": 200,
        "message": "OK"
      }
    }
  ]
}
```
{% include copy-curl.html %}

在响应中，请注意第一个文档添加了 `env: production` 和 `severity: major` 字段。第二个文档被丢弃。第三个文档添加了 `env: production` 字段：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "severity": "major",
          "message": "Server unavailable",
          "env": "production",
          "status": 503
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:51:46.795026554Z"
        }
      }
    },
    null,
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "OK",
          "env": "production",
          "status": 200
        },
        "_ingest": {
          "timestamp": "2025-04-23T10:51:46.795048304Z"
        }
      }
    }
  ]
}
```

## 空安全表示法

使用空安全导航表示法（`?.`）检查字段是否为 `null`。请注意，此表示法可以静默返回 `null`；因此，我们建议首先检查返回的值是否为 `null`，然后再使用诸如 `.contains` 或 `==` 之类的操作。

不安全的语法：

```
"if": "ctx.message?.contains('debug')"
```

如果文档中不存在 `message` 字段，此请求将返回带有消息 `Cannot invoke "Object.getClass()" because "value" is null` 的 `null_pointer_exception`。

安全的语法：

```
"if": "ctx.message != null && ctx.message.contains('debug')"
```

## 调试条件

要检查每个条件是如何评估的，请在 [模拟管道 API]({{site.url}}{{site.baseurl}}/ingest-pipelines/simulate-ingest/) 中将 `verbose` 参数设置为 `true`。对于每个处理器，响应都包含一个 `status` 字段。如果处理器的条件评估为 `false`，则 `status` 为 `skipped`，并且 `if` 对象显示条件及其结果。

以下请求模拟一个处理器，其条件对提供的文档评估为 `false`：

```json
POST _ingest/pipeline/_simulate?verbose=true
{
  "pipeline": {
    "processors": [
      {
        "set": {
          "field": "severity",
          "value": "major",
          "if": "ctx.status != null && ctx.status >= 500"
        }
      }
    ]
  },
  "docs": [
    { "_source": { "status": 200 } }
  ]
}
```
{% include copy-curl.html %}

响应显示 `set` 处理器被跳过，因为条件返回了 `false`：

```json
{
  "docs": [
    {
      "processor_results": [
        {
          "processor_type": "set",
          "status": "skipped",
          "if": {
            "condition": "ctx.status != null && ctx.status >= 500",
            "result": false
          }
        }
      ]
    }
  ]
}
```
