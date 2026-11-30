---
layout: default
title: 在管道中访问数据
nav_order: 20
---

# 在管道中访问数据

管道处理器对文档的 `_source` 字段和元数据字段都具有读写访问权限。如何引用字段取决于在哪里引用它：

- 在处理器参数（如 `field` 和 `target_field`）中，使用字段名称。
- 在 [`script` 处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/script/) 和 `if` 条件中，使用 `ctx` 对象，它代表正在处理的文档，例如 `ctx.user`。

## 访问文档字段

在处理器参数中，通过字段名称引用顶级字段。使用点表示法引用嵌套字段。

### 示例：访问顶级字段

给定以下示例文档：

```json
{
  "user": "alice"
}
```

您可以按以下方式访问 `user`：

```json
"field": "user"
```

在脚本或条件中，使用 `ctx.user`。

### 示例：访问嵌套字段

给定以下示例文档：

```json
{
  "user": {
    "name": "alice"
  }
}
```

您可以按以下方式访问 `user.name`：

```json
"field": "user.name"
```

在脚本或条件中，使用 `ctx.user.name`。如果 `user` 对象可能缺失，请使用空安全运算符：`ctx.user?.name`。

## 访问源中的字段

要访问文档 `_source` 中的字段，请通过字段名称引用该字段：

```json
{
  "set": {
    "field": "environment",
    "value": "production"
  }
}
```

或者，您可以明确使用 `_source`：

```json
{
  "set": {
    "field": "_source.environment",
    "value": "production"
  }
}
```

## 访问元数据字段

文档的 `_source` 不能包含名称与元数据字段匹配的字段，因此您可以像源字段一样按名称引用元数据字段。处理器可以读写以下元数据字段：

- `_index`
- `_id`
- `_routing`
- `_version`
- `_version_type`
- `_if_seq_no`
- `_if_primary_term`

### 示例：动态设置 `_routing`

```json
{
  "set": {
    "field": "_routing",
    "value": "{% raw %}{{region}}{% endraw %}"
  }
}
```


## 访问摄取元数据字段

`_ingest.timestamp` 字段表示摄取节点接收文档的时间。要持久化此时间戳，请使用 `set` 处理器：

```json
{
  "set": {
    "field": "received_at",
    "value": "{% raw %}{{_ingest.timestamp}}{% endraw %}"
  }
}
```

摄取元数据仅在管道处理文档时存在。OpenSearch 不会索引 `_ingest` 字段，因此要保留值，需要将其复制到文档字段中，如上例所示。

文档的 `_source` 可以包含名为 `_ingest` 的字段。要访问此字段，请使用 `_source._ingest` 前缀。如果没有前缀，`_ingest` 将引用摄取元数据。以下处理器将 `_ingest` 源字段的值复制到 `ingest_source` 字段：

```json
{
  "set": {
    "field": "ingest_source",
    "value": "{% raw %}{{_source._ingest}}{% endraw %}"
  }
}
```

## 在 Mustache 模板中使用字段值

使用 Mustache 模板将字段值插入到处理器设置中。只有某些处理器参数支持模板；每个处理器的参数表都会说明支持哪些参数。有关更多信息，请参阅 [模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。模板通过字段名称引用字段，不使用 `ctx`。

双花括号（{% raw %}`{{` 和 `}}`{% endraw %}）通过在特殊字符（如引号和反斜杠）前添加反斜杠来转义值中的特殊字符。三花括号（{% raw %}`{{{` 和 `}}}`{% endraw %}）插入值时不进行转义。例如，如果 `title` 字段包含 `say "hi"`，那么 {% raw %}`{{title}}`{% endraw %} 会产生 `say \"hi\"`，而 {% raw %}`{{{title}}}`{% endraw %} 会产生 `say "hi"`。

### 示例：组合源字段

以下处理器配置将 `app` 和 `env` 字段组合，用下划线 (_) 分隔，并将结果存储在 `log_label` 字段中：

```json
{
  "set": {
    "field": "log_label",
    "value": "{% raw %}{{{app}}}_{{{env}}}{% endraw %}"
  }
}
```

### 示例：使用 `set` 处理器生成动态问候语

如果文档的 `user` 字段设置为 `alice`，请使用以下语法生成结果 `"greeting": "Hello, alice!"`：

```json
{
  "set": {
    "field": "greeting",
    "value": "Hello, {% raw %}{{{user}}}{% endraw %}!"
  }
}
```

## 动态字段名称

您可以使用字段的值作为新字段的名称：

```json
{
  "set": {
    "field": "{% raw %}{{service}}{% endraw %}",
    "value": "{% raw %}{{code}}{% endraw %}"
  }
}
```

## 示例：基于状态路由到动态索引

以下处理器配置通过将 `-events` 附加到 `status` 字段的值来动态设置目标索引：

```json
{
  "set": {
    "field": "_index",
    "value": "{% raw %}{{status}}{% endraw %}-events"
  }
}
```

## 在 `script` 处理器中使用 `ctx`

使用 `script` 处理器进行高级转换。

### 示例：仅在另一个字段缺失时添加字段

以下处理器仅在文档中缺少 `error_message` 字段时，才添加值为 "none" 的 `error_message` 字段：

```json
{
  "script": {
    "lang": "painless",
    "source": "if (ctx.error_message == null) { ctx.error_message = 'none'; }"
  }
}
```

### 示例：将值从一个字段复制到另一个字段

以下处理器将 `timestamp` 字段的值复制到名为 `event_time` 的新字段中：

```json
{
  "script": {
    "lang": "painless",
    "source": "ctx.event_time = ctx.timestamp;"
  }
}
```

## 完整管道示例

以下示例定义了一个完整的摄取管道，该管道使用 `user.first` 和 `department` 字段设置标语，从 `date` 字段中提取 `year`，并在 `received_at` 字段中记录文档的摄取时间戳：

```json
PUT _ingest/pipeline/example-pipeline
{
  "description": "Sets a tagline, extracts the year, and records the ingest time",
  "processors": [
    {
      "set": {
        "field": "tagline",
        "value": "{% raw %}{{{user.first}}} from {{{department}}}{% endraw %}"
      }
    },
    {
      "script": {
        "lang": "painless",
        "source": "ctx.year = ctx.date.substring(0, 4);"
      }
    },
    {
      "set": {
        "field": "received_at",
        "value": "{% raw %}{{_ingest.timestamp}}{% endraw %}"
      }
    }
  ]
}
```

要测试管道，请使用以下请求：

```json
POST _ingest/pipeline/example-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "user": {
          "first": "Liam"
        },
        "department": "Engineering",
        "date": "2024-12-03T14:05:00Z"
      }
    }
  ]
}
```

响应显示处理后的丰富文档，包括新添加的 `tagline`、提取的 `year` 以及摄取管道生成的 `received_at` 时间戳：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "user": {
            "first": "Liam"
          },
          "department": "Engineering",
          "date": "2024-12-03T14:05:00Z",
          "tagline": "Liam from Engineering",
          "year": "2024",
          "received_at": "2025-04-14T18:40:00.000Z"
        },
        "_ingest": {
          "timestamp": "2025-04-14T18:40:00.000Z"
        }
      }
    }
  ]
}
```
