---
layout: default
title: 使用管道处理器的条件
parent: 条件执行
nav_order: 60
---

# 使用管道处理器的条件

摄取管道中的 `pipeline` 处理器允许根据文档内容有条件地执行不同的子管道。当不同类型的文档需要单独的处理逻辑时，这提供了强大的灵活性。您可以在 `pipeline` 处理器中使用 `if` 参数，根据字段值、数据类型或内容结构将文档引导到不同的管道。然后，每个管道可以独立应用自己的一组处理器。这种方法通过仅在相关的地方应用逻辑，使您的管道保持模块化和可维护性。

## 示例：按服务路由日志

以下示例演示如何根据文档中的 `service.name` 字段将日志路由到不同的子管道。

创建名为 `webapp_logs` 的第一个管道：

```json
PUT _ingest/pipeline/webapp_logs
{
  "processors": [
    { "set": { "field": "log_type", "value": "webapp" } }
  ]
}
```
{% include copy-curl.html %}

创建名为 `api_logs` 的第二个管道：

```json
PUT _ingest/pipeline/api_logs
{
  "processors": [
    { "set": { "field": "log_type", "value": "api" } }
  ]
}
```
{% include copy-curl.html %}

创建名为 `service_router` 的主路由管道，该管道根据 `service.name` 将文档路由到相应的管道：

```json
PUT _ingest/pipeline/service_router
{
  "processors": [
    {
      "pipeline": {
        "name": "webapp_logs",
        "if": "ctx.service?.name == 'webapp'"
      }
    },
    {
      "pipeline": {
        "name": "api_logs",
        "if": "ctx.service?.name == 'api'"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下请求模拟管道：

```json
POST _ingest/pipeline/service_router/_simulate
{
  "docs": [
    { "_source": { "service": { "name": "webapp" }, "message": "Homepage loaded" } },
    { "_source": { "service": { "name": "api" }, "message": "GET /v1/users" } },
    { "_source": { "service": { "name": "worker" }, "message": "Task started" } }
  ]
}
```
{% include copy-curl.html %}

响应确认第一个文档由 `webapp_logs` 管道处理，第二个文档由 `api_logs` 管道处理。第三个文档保持不变，因为它不匹配任何条件：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "log_type": "webapp",
          "message": "Homepage loaded",
          "service": {
            "name": "webapp"
          }
        },
        "_ingest": {
          "timestamp": "2025-04-24T10:54:12.555447087Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "log_type": "api",
          "message": "GET /v1/users",
          "service": {
            "name": "api"
          }
        },
        "_ingest": {
          "timestamp": "2025-04-24T10:54:12.55548442Z"
        }
      }
    },
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "message": "Task started",
          "service": {
            "name": "worker"
          }
        },
        "_ingest": {
          "timestamp": "2025-04-24T10:54:12.555490754Z"
        }
      }
    }
  ]
}
```

### 拒绝不匹配的文档

在前面的示例中，不匹配任何条件的文档在没有处理的情况下被索引。要拒绝这些文档，请添加一个 [`fail` 处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/fail/)，其条件在其他条件都不匹配时匹配：

```json
PUT _ingest/pipeline/service_router
{
  "processors": [
    {
      "pipeline": {
        "name": "webapp_logs",
        "if": "ctx.service?.name == 'webapp'"
      }
    },
    {
      "pipeline": {
        "name": "api_logs",
        "if": "ctx.service?.name == 'api'"
      }
    },
    {
      "fail": {
        "if": "!['webapp', 'api'].contains(ctx.service?.name)",
        "message": "The service.name field must be webapp or api. Received: {% raw %}{{service.name}}{% endraw %}"
      }
    }
  ]
}
```
{% include copy-curl.html %}

当您使用与前面示例相同的文档模拟管道时，前两个文档的处理方式如前所述。第三个文档失败，并显示消息 `The service.name field must be webapp or api. Received: worker`，OpenSearch 不会索引它。如果文档没有 `service.name` 字段，消息将以空值结尾。

### 将路由器应用于所有索引请求

要将索引到索引中的每个文档路由，而无需在每个请求中指定 `pipeline` 参数，请将路由管道设置为索引的默认管道。要将其应用于匹配模式的所有索引，请在[索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/)中设置 `index.default_pipeline`：

```json
PUT _index_template/service_logs
{
  "index_patterns": ["service-logs-*"],
  "template": {
    "settings": {
      "index.default_pipeline": "service_router"
    }
  }
}
```
{% include copy-curl.html %}

有关更多信息，请参阅[将管道应用于文档]({{site.url}}{{site.baseurl}}/ingest-pipelines/#applying-a-pipeline-to-documents)。

## 示例：类型特定处理

您还可以使用管道处理器应用类型特定的管道。以下管道在 `code` 字段是数字时将日志定向到 `numeric_handler`，在它是 `String` 类型时定向到 `string_handler`。

创建名为 `numeric_handler` 的第一个管道：

```json
PUT _ingest/pipeline/numeric_handler
{
  "processors": [
    { "set": { "field": "code_type", "value": "numeric" } }
  ]
}
```
{% include copy-curl.html %}

创建名为 `string_handler` 的第二个管道：

```json
PUT _ingest/pipeline/string_handler
{
  "processors": [
    { "set": { "field": "code_type", "value": "string" } }
  ]
}
```
{% include copy-curl.html %}

创建名为 `type_router` 的主路由管道，该管道根据 `code` 字段将文档路由到相应的管道：

```json
PUT _ingest/pipeline/type_router
{
  "processors": [
    {
      "pipeline": {
        "name": "numeric_handler",
        "if": "ctx.code instanceof Integer || ctx.code instanceof Long || ctx.code instanceof Double"
      }
    },
    {
      "pipeline": {
        "name": "string_handler",
        "if": "ctx.code instanceof String"
      }
    }
  ]
}
```
{% include copy-curl.html %}

使用以下请求模拟管道：

```json
POST _ingest/pipeline/type_router/_simulate
{
  "docs": [
    { "_source": { "code": 404 } },
    { "_source": { "code": "ERR_NOT_FOUND" } }
  ]
}
```
{% include copy-curl.html %}

返回的文档具有由各个子管道添加的新字段 `code_type`：

```json
{
  "docs": [
    {
      "doc": {
        "_source": {
          "code": 404,
          "code_type": "numeric"
        }
      }
    },
    {
      "doc": {
        "_source": {
          "code": "ERR_NOT_FOUND",
          "code_type": "string"
        }
      }
    }
  ]
}
```