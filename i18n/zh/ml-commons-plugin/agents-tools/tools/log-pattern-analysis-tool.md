---
layout: default
title: 日志模式分析工具
has_children: false
has_toc: false
nav_order: 38
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 日志模式分析工具
**3.3.0 版本引入**
{: .label .label-purple }
<!-- vale on -->

`LogPatternAnalysisTool` 通过在基线和选择时间范围之间进行比较分析来检测异常的日志模式和序列，从而执行高级日志分析。它支持以下分析模式：

- 日志序列分析（带跟踪关联）
- 日志模式差异分析
- 用于错误检测的日志洞察分析

该工具使用机器学习聚类算法和统计方法来识别在选择时段与基线时段相比出现频率明显更高的异常模式，帮助检测系统问题和性能异常。

## 分析模式

工具会根据提供的参数自动选择适当的分析模式：

- **日志序列分析**：当同时提供跟踪字段和基线时间范围时，工具会分析跟踪关联的日志序列，以识别异常的执行路径。
- **日志模式差异分析**：当提供基线时间范围但没有跟踪字段时，工具会比较基线和选择时段之间的日志模式，以检测异常模式。
- **日志洞察分析**：当仅提供选择时间范围时，工具会基于错误关键字执行模式分析，以识别关键问题。

## 步骤 1：注册将运行 LogPatternAnalysisTool 的流式代理

流式代理按顺序运行一系列工具，返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Log_Pattern_Analysis_Tool",
  "type": "flow",
  "description": "this is a test agent for the LogPatternAnalysisTool",
  "tools": [
    {
      "type": "LogPatternAnalysisTool",
      "parameters": {}
    }
  ]
}
```
{% include copy-curl.html %}

注册工具不需要任何参数。工具在执行时使用动态参数验证。

OpenSearch 返回一个代理 ID：

```json
{
  "agent_id": "OQutgJYBAc35E4_KvI1q"
}
```

## 步骤 2：运行代理

运行代理以执行各种类型的分析。

这些示例使用固定的时间范围。要在您自己的数据上运行示例，请将 `index` 设置为您的日志索引，并将时间范围参数设置为该索引中时间戳范围内的时间。要查找最早和最新的时间戳，请在时间字段上运行 `min` 和 `max` 聚合：

```json
GET /opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "earliest": { "min": { "field": "@timestamp" } },
    "latest": { "max": { "field": "@timestamp" } }
  }
}
```
{% include copy-curl.html %}

`value_as_string` 字段包含最早和最新的时间戳：

```json
{
  ...
  "aggregations": {
    "earliest": {
      "value": 1.791074342912E12,
      "value_as_string": "2026-10-04T00:39:02.912Z"
    },
    "latest": {
      "value": 1.796334326749E12,
      "value_as_string": "2026-12-03T21:45:26.749Z"
    }
  }
}
```

以 `yyyy-MM-dd HH:mm:ss` 格式提供时间范围参数，例如 `2026-10-04 00:00:00`。

### 日志序列分析

要执行基于跟踪的序列分析，请提供 `traceFieldName`、`baseTimeRangeStart` 和 `baseTimeRangeEnd`：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "ss4o_logs-otel-2025.06.24",
    "timeField": "@timestamp",
    "logFieldName": "body",
    "traceFieldName": "traceId",
    "baseTimeRangeStart": "2025-06-24 07:33:05",
    "baseTimeRangeEnd": "2025-06-24 07:51:27",
    "selectionTimeRangeStart": "2025-06-24 07:50:26",
    "selectionTimeRangeEnd": "2025-06-24 07:55:56"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回与基线模式显著不同的异常跟踪序列：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"EXCEPTIONAL\": {\"trace456\": \"User login -> Database timeout -> Error handling -> Retry -> Response sent\"}, \"BASE\": {\"trace123\": \"User login -> Database query -> Response sent\"}}"
        }
      ]
    }
  ]
}
```

### 日志模式差异分析

以下示例使用 OpenSearch Dashboards 示例 Web 日志。要添加示例 Web 日志，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。当您添加示例数据时，OpenSearch Dashboards 会相对于您添加数据的日期移动其时间戳，因此您的副本不包含本示例中使用的 2018 年日期。将 `2018-07-22` 替换为前面聚合返回的最早时间戳的日期。

要执行模式比较分析，请提供 `baseTimeRangeStart` 和 `baseTimeRangeEnd`：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "opensearch_dashboards_sample_data_logs",
    "timeField": "@timestamp",
    "logFieldName": "message",
    "baseTimeRangeStart": "2018-07-22 00:00:00",
    "baseTimeRangeEnd": "2018-07-22 12:00:00",
    "selectionTimeRangeStart": "2018-07-22 12:00:00",
    "selectionTimeRangeEnd": "2018-07-22 23:59:59"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回时间段之间频率发生重大变化的模式。`base` 和 `selection` 字段包含在基线和选择时间范围内匹配模式的日志比例，`lift` 是较大比例与较小比例的比率。工具返回 `lift` 大于 3 的模式以及仅出现在选择时间范围内的模式。仅出现在选择时间范围内的模式的 `base` 为 `0.0`，`lift` 为 `null`，如以下响应所示：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"patternMapDifference\":[{\"pattern\":\"<*IP*> - - [<*DATETIME*>] \\\"GET <*> HTTP/<*>\\\" <*> 0 \\\"-\\\" \\\"Mozilla/<*> (<*>; Linux <*>_<*>; rv:<*>) Gecko/<*> Firefox/<*>\\\"\",\"base\":0.0,\"selection\":0.4224137931034483,\"lift\":null},{\"pattern\":\"<*IP*> - - [<*DATETIME*>] \\\"GET <*> HTTP/<*>\\\" 200 <*> \\\"-\\\" \\\"Mozilla/<*> (compatible; MSIE 6<*>; Windows NT 5<*>; <*>; .NET CLR 1<*>)\\\"\",\"base\":0.0,\"selection\":0.27586206896551724,\"lift\":null}]}"
        }
      ]
    }
  ]
}
```

### 日志洞察分析

要执行错误模式检测，只需提供选择时间范围：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "application_logs",
    "timeField": "@timestamp",
    "logFieldName": "message",
    "selectionTimeRangeStart": "2025-01-15 10:00:00",
    "selectionTimeRangeEnd": "2025-01-15 11:00:00"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回带有示例日志的错误模式：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"logInsights\":[{\"pattern\":\"<*DATETIME*> ERROR User <*> authentication failed\",\"count\":23.0,\"sampleLogs\":[\"2025-01-15 10:30:15 ERROR User user123 authentication failed\",\"2025-01-15 10:32:08 ERROR User admin456 authentication failed\",\"2025-01-15 10:35:42 ERROR User user789 authentication failed\"]}]}"
        }
      ]
    }
  ]
}
```

## 执行参数

下表列出了运行代理时可用的工具参数。

| 参数 | 类型 | 必需/可选 | 描述 |
|:----------|:-----|:------------------|:------------|
| `index` | 字符串 | 必需 | 包含日志数据的 OpenSearch 索引名称（例如，`ss4o_logs-otel-2025.06.24`）。 |
| `timeField` | 字符串 | 可选 | 索引映射中用于基于时间过滤的日期/时间字段。默认为 `@timestamp`。 |
| `logFieldName` | 字符串 | 可选 | 包含要分析的原始日志消息的字段（例如，`body`、`message` 或 `log`）。默认为 `message`。 |
| `traceFieldName` | 字符串 | 可选 | 包含跟踪 ID 或关联 ID 的字段，用于启用序列分析（例如，`traceId` 或 `correlationId`）。日志序列分析模式必需。 |
| `baseTimeRangeStart` | 字符串 | 可选 | 基线比较时段的开始时间，使用 UTC 日期字符串格式（例如，`2025-06-24 07:33:05`）。序列和模式差异分析模式必需。 |
| `baseTimeRangeEnd` | 字符串 | 可选 | 基线比较时段的结束时间，使用 UTC 日期字符串格式（例如，`2025-06-24 07:51:27`）。序列和模式差异分析模式必需。 |
| `selectionTimeRangeStart` | 字符串 | 必需 | 分析目标时段的开始时间，使用 UTC 日期字符串格式（例如，`2025-06-24 07:50:26`）。 |
| `selectionTimeRangeEnd` | 字符串 | 必需 | 分析目标时段的结束时间，使用 UTC 日期字符串格式（例如，`2025-06-24 07:55:56`）。 |
| `filter` | 字符串 | 可选 | 在分析之前过滤日志的 PPL 布尔表达式（例如，`severity='ERROR'`）。工具将其应用为附加的 `where` 子句。在日志序列分析模式中不应用，该模式需要跟踪中的所有日志。 |

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。

## 限制

日志模式分析工具有以下限制：

- **日志量**：工具通过 PPL 查询处理日志，每个查询的最大限制为 10,000 个文档。为获得最佳性能，请将分析限制在特定的时间范围内。
- **结果限制**：
  - 模式差异分析：返回最多 10 个具有最高 `lift` 的模式和最多 10 个仅出现在选择时间范围内的模式。
  - 日志洞察分析：返回前 5 个错误模式，每个最多 5 个示例日志。
