---
layout: default
title: PPL 监控器
nav_order: 22
parent: 监控器
grand_parent: 告警
has_children: false
---

# PPL 监控器

PPL 告警监控器使用[管道处理语言（PPL）]({{site.url}}{{site.baseurl}}/sql-and-ppl/ppl/index/)查询来监控您的数据。它们是使用 PPL 而不是查询 DSL 作为查询语言的[按查询监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/per-query-bucket-monitors/)。

## 设置

本页中的示例使用包含 Web 请求日志的 `application_logs` 索引。要跟随操作，请使用以下映射创建索引：

```json
PUT /application_logs
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "endpoint": { "type": "keyword" },
      "service": { "type": "keyword" },
      "level": { "type": "keyword" },
      "response_time": { "type": "integer" }
    }
  }
}
```
{% include copy-curl.html %}

索引示例文档：

```json
POST /application_logs/_bulk?refresh=true
{ "index": {} }
{ "@timestamp": "2026-01-15T10:00:00Z", "endpoint": "/api/orders", "service": "orders", "level": "ERROR", "response_time": 4200 }
{ "index": {} }
{ "@timestamp": "2026-01-15T10:01:00Z", "endpoint": "/api/orders", "service": "orders", "level": "ERROR", "response_time": 3600 }
{ "index": {} }
{ "@timestamp": "2026-01-15T10:02:00Z", "endpoint": "/api/checkout", "service": "checkout", "level": "ERROR", "response_time": 2500 }
```
{% include copy-curl.html %}

## 在 OpenSearch Dashboards 中创建 PPL 监控器

要创建 PPL 监控器，请按照以下步骤操作：

1. 选择 **Alerting** > **Monitors** > **Create monitor**。
2. 选择 **PPL monitor** 选项。
3. 输入监控器名称并配置计划（按时间间隔或自定义 cron 表达式）。有关 cron 表达式的更多信息，请参阅 [Cron 表达式]({{site.url}}{{site.baseurl}}/api-reference/cron-expressions/)。
4. 在 **Query** 部分，输入您的 PPL 查询，例如：

   ```sql
   source = application_logs | stats avg(response_time) as avg_response by endpoint
   ```
   {% include copy.html %}

5. 添加一个或多个触发器。有关配置触发器条件的更多信息，请参阅 [PPL 触发器](#ppl-triggers)。
6. 添加操作以指定触发器触发时的通知。有关更多信息，请参阅[操作]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/actions/)。
7. 选择 **Create**。

## PPL 触发器

PPL 监控器使用 `ppl_trigger` 对象，这与其他监控器类型使用的基于 Painless 脚本的触发器不同。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。每个 PPL 监控器最多支持 10 个触发器。

### 结果数触发器

结果数触发器根据阈值评估基础 PPL 查询返回的总行数。支持以下比较运算符。

运算符 | 描述
:--- | :---
`>` | 大于
`>=` | 大于或等于
`<` | 小于
`<=` | 小于或等于
`==` | 等于
`!=` | 不等于

例如，要在返回多于一个结果时触发告警，请使用以下触发器定义：

```json
{
  "ppl_trigger": {
    "name": "High result count",
    "severity": "1",
    "type": "number_of_results",
    "num_results_condition": ">",
    "num_results_value": 1,
    "actions": []
  }
}
```

### 自定义条件触发器

自定义条件触发器将 `where` 子句附加到基础 PPL 查询。如果修改后的查询返回任何结果，则触发器触发。这允许您根据计算字段或聚合定义细粒度条件。自定义条件在监控器创建期间被验证为 `where` 语句。

例如，考虑以下基础查询：

```sql
source = application_logs | stats max(response_time) as max_response by endpoint
```

要在任何端点的最大响应时间超过 3000 毫秒时触发告警，请使用以下触发器定义：

```json
{
  "ppl_trigger": {
    "name": "Slow endpoint detected",
    "severity": "2",
    "type": "custom",
    "custom_condition": "where max_response > 3000",
    "actions": []
  }
}
```

## 模板变量

PPL 监控器提供以下额外的模板变量，用于[操作]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/actions/)和通知消息。

变量 | 数据类型 | 描述
:--- | :--- | :---
`ctx.ppl_query_results` | Array | 映射列表，其中每个元素表示一个 PPL 查询结果行。每个映射中的键是查询架构中的字段名称。对于结果数触发器，数组包含基础查询结果。对于自定义条件触发器，它包含应用自定义条件的查询结果。

### Mustache 模板示例

以下示例迭代 PPL 查询结果并输出每行中的字段：

{% raw %}
```
PPL Query Results:
{{#ctx.ppl_query_results}}
  Endpoint: {{endpoint}}, Average Response Time: {{avg_response}}
{{/ctx.ppl_query_results}}
```
{% endraw %}

## 查询结果格式

PPL 查询结果包含 `schema` 和 `datarows` 字段。例如，查询 `source = application_logs | where level = 'ERROR' | stats count() as error_count by endpoint` 返回以下响应：

```json
{
  "schema": [
    {"name": "error_count", "type": "bigint"},
    {"name": "endpoint", "type": "string"}
  ],
  "datarows": [
    [1, "/api/checkout"],
    [2, "/api/orders"]
  ],
  "total": 2,
  "size": 2
}
```

这些结果会自动转换为映射列表，供模板使用，并在 `ctx.ppl_query_results` 中可用：

```json
[
  {"error_count": 1, "endpoint": "/api/checkout"},
  {"error_count": 2, "endpoint": "/api/orders"}
]
```

## 使用 API 创建 PPL 监控器

以下示例创建一个具有两种触发器类型的 PPL 监控器：

```json
POST _plugins/_alerting/monitors
{
  "name": "PPL Error Rate Monitor",
  "type": "monitor",
  "monitor_type": "ppl_monitor",
  "enabled": true,
  "schedule": {
    "period": {
      "unit": "MINUTES",
      "interval": 5
    }
  },
  "inputs": [
    {
      "ppl_input": {
        "query": "source = application_logs | where level = 'ERROR' | stats count() as error_count by service",
        "query_language": "ppl"
      }
    }
  ],
  "triggers": [
    {
      "ppl_trigger": {
        "name": "Too many errors",
        "severity": "1",
        "type": "number_of_results",
        "num_results_condition": ">",
        "num_results_value": 1,
        "actions": [
          {
            "name": "Notify ops channel",
            "destination_id": "your-destination-id",
            "message_template": {
              "source": {% raw %}"Monitor {{ctx.monitor.name}} detected {{ctx.ppl_query_results.size}} services with errors."{% endraw %}
            },
            "subject_template": {
              "source": "Alert: High Error Rate Detected"
            }
          }
        ]
      }
    },
    {
      "ppl_trigger": {
        "name": "Critical service errors",
        "severity": "1",
        "type": "custom",
        "custom_condition": "where error_count > 1",
        "actions": [
          {
            "name": "Page oncall",
            "destination_id": "your-destination-id",
            "message_template": {
              "source": {% raw %}"Critical error threshold exceeded:\n{{#ctx.ppl_query_results}}\n  Service: {{service}}, Errors: {{error_count}}\n{{/ctx.ppl_query_results}}"{% endraw %}
            },
            "subject_template": {
              "source": "CRITICAL: Service Error Threshold Exceeded"
            }
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应确认监控器已创建并返回其 `_id`。监控器按其配置的计划运行，每次运行都会根据最新的查询结果评估触发器。当触发器的条件满足时，它会触发并运行其操作。

## 测试 PPL 监控器

要立即运行监控器而不是等待其下一次计划运行，请使用监控器 ID 使用 Execute API。添加 `?dryrun=true` 以评估触发器而不创建告警或运行操作：

```json
POST _plugins/_alerting/monitors/<monitor_id>/_execute?dryrun=true
```
{% include copy-curl.html %}

响应报告查询结果，并针对每个触发器报告它是否触发。`triggered` 字段指示每个触发器的条件是否满足。对于自定义条件触发器，`ppl_query_results` 包含匹配条件的行：

```json
{
  "monitor_name": "PPL Error Rate Monitor",
  "period_start": 1787067810953,
  "period_end": 1787068110953,
  "error": null,
  "input_results": {
    "results": [],
    "ppl_query_results": [
      { "error_count": 1, "service": "checkout" },
      { "error_count": 2, "service": "orders" }
    ],
    "ppl_num_results": 2,
    "error": null
  },
  "trigger_results": {
    "too_many_errors": {
      "name": "Too many errors",
      "triggered": true,
      "action_results": {},
      "ppl_query_results": [],
      "error": null
    },
    "critical_service_errors": {
      "name": "Critical service errors",
      "triggered": true,
      "action_results": {},
      "ppl_query_results": [
        { "error_count": 2, "service": "orders" }
      ],
      "error": null
    }
  }
}
```

## 设置

OpenSearch 支持以下 PPL 监控器设置。所有设置都是动态的，因此您可以在不重启集群的情况下更改它们：

- `plugins.alerting.monitor.max_ppl_triggers`（动态，整数）：每个 PPL 监控器允许的最大触发器数量。这也是最高接受值，因此您只能降低它。默认值为 `10`。

- `plugins.alerting.ppl_query_max_execution_duration`（动态，时间单位）：在监控器执行期间 PPL 查询允许的最大执行时间。默认值为 `30s`。

- `plugins.alerting.ppl_monitor_max_query_length`（动态，长整型）：PPL 查询的最大字符数。默认值为 `2000`。

- `plugins.alerting.ppl_query_results_max_datarows`（动态，长整型）：执行 PPL 查询时检索的最大数据行数。默认值为 `10000`。

- `plugins.alerting.ppl_query_results_max_size`（动态，长整型）：存储在告警和通知中的查询结果的最大估计大小（以字节为单位）。如果结果超过此大小，告警将用一条消息替换它们，说明 PPL 查询结果太大。默认值为 `3000`。
