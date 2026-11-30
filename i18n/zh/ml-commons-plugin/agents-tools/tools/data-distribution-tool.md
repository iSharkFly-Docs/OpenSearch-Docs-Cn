---
layout: default
title: 数据分布工具
has_children: false
has_toc: false
nav_order: 25
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 数据分布工具
**3.3.0 版本引入**
{: .label .label-purple }
<!-- vale on -->

`DataDistributionTool` 分析数据集中的数据分布模式，并比较不同时间段之间的分布。它支持单个数据集分析和比较分析，以识别字段值分布中的重大变化，帮助检测异常、趋势和数据质量问题。

该工具支持[查询领域特定语言（DSL）]({{site.url}}{{site.baseurl}}/query-dsl/)和[管道处理语言（PPL）]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/)查询，以灵活地检索和过滤数据。

## 分析模式

工具会根据提供的参数自动选择适当的分析模式：

- **比较分析**：当同时提供基线和选择时间范围时，工具会比较两个时期之间的字段分布，以识别重大变化和差异。
- **单个数据集分析**：当仅提供选择时间范围时，工具会分析数据集中的分布模式，以提供有关字段值频率和特征的见解。

## 步骤 1：注册将运行 DataDistributionTool 的流式代理

流式代理按顺序运行一系列工具，返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Data_Distribution_Tool",
  "type": "flow",
  "description": "this is a test agent for the DataDistributionTool",
  "tools": [
    {
      "type": "DataDistributionTool",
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

运行代理以执行比较分布分析或单个数据集分布分析。

### 比较分析

要在两个时间段之间执行比较分布分析，请提供基线和选择时间范围：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "logs-2025.01.15",
    "timeField": "@timestamp",
    "selectionTimeRangeStart": "2025-01-15 10:00:00",
    "selectionTimeRangeEnd": "2025-01-15 11:00:00",
    "baselineTimeRangeStart": "2025-01-15 08:00:00",
    "baselineTimeRangeEnd": "2025-01-15 09:00:00",
    "size": 1000,
    "queryType": "dsl",
    "filter": ["{\"term\": {\"status\": \"error\"}}", "{\"range\": {\"response_time\": {\"gte\": 100}}}"]
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回按字段比较，显示时间段之间的分布变化：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"comparisonAnalysis\":[{\"field\":\"response_time\",\"divergence\":0.6666666666666667,\"topChanges\":[{\"value\":\"120\",\"selectionPercentage\":0.33,\"baselinePercentage\":1.0},{\"value\":\"200\",\"selectionPercentage\":0.67,\"baselinePercentage\":0.0}]},{\"field\":\"host\",\"divergence\":0.33333333333333337,\"topChanges\":[{\"value\":\"web-1\",\"selectionPercentage\":0.67,\"baselinePercentage\":1.0},{\"value\":\"web-2\",\"selectionPercentage\":0.33,\"baselinePercentage\":0.0}]}]}"
        }
      ]
    }
  ]
}
```

### 单个数据集分析

要执行单个数据集分布分析，只需提供选择时间范围：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "application_logs",
    "timeField": "@timestamp",
    "selectionTimeRangeStart": "2025-01-15 10:00:00",
    "selectionTimeRangeEnd": "2025-01-15 11:00:00",
    "size": 1000,
    "queryType": "dsl"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回分析数据集的分布模式：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "{\"singleAnalysis\":[{\"field\":\"status\",\"divergence\":0.7,\"topChanges\":[{\"value\":\"success\",\"selectionPercentage\":0.7,\"baselinePercentage\":null},{\"value\":\"error\",\"selectionPercentage\":0.3,\"baselinePercentage\":null}]},{\"field\":\"host\",\"divergence\":0.6,\"topChanges\":[{\"value\":\"web-1\",\"selectionPercentage\":0.6,\"baselinePercentage\":null},{\"value\":\"web-2\",\"selectionPercentage\":0.4,\"baselinePercentage\":null}]}]}"
        }
      ]
    }
  ]
}
```

## 使用 PPL 查询

使用 PPL 进行数据检索来运行代理：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "logs-2025.01.15",
    "timeField": "@timestamp",
    "selectionTimeRangeStart": "2025-01-15 10:00:00",
    "selectionTimeRangeEnd": "2025-01-15 11:00:00",
    "size": 1000,
    "queryType": "ppl",
    "ppl": "source=logs-2025.01.15 | where status='error'"
  }
}
```
{% include copy-curl.html %}

## 使用自定义 DSL 查询

使用完整的自定义 DSL 查询运行代理：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "index": "logs-2025.01.15",
    "timeField": "@timestamp",
    "selectionTimeRangeStart": "2025-01-15 10:00:00",
    "selectionTimeRangeEnd": "2025-01-15 11:00:00",
    "size": 1000,
    "queryType": "dsl",
    "dsl": "{\"bool\": {\"must\": [{\"term\": {\"status\": \"error\"}}], \"filter\": [{\"range\": {\"response_time\": {\"gte\": 100}}}]}}"
  }
}
```
{% include copy-curl.html %}

## 执行参数

下表列出了运行代理时可用的工具参数。

| 参数 | 类型 | 必需/可选 | 描述 |
|:----------|:-----|:------------------|:------------|
| `index` | 字符串 | 必需 | 包含要分析的数据的 OpenSearch 索引名称。 |
| `timeField` | 字符串 | 可选 | 用于基于时间过滤的日期/时间字段。默认为 `@timestamp`。 |
| `selectionTimeRangeStart` | 字符串 | 必需 | 分析时段的开始时间，使用 UTC 日期字符串格式（例如，`2025-01-15 10:00:00`）。 |
| `selectionTimeRangeEnd` | 字符串 | 必需 | 分析时段的结束时间，使用 UTC 日期字符串格式（例如，`2025-01-15 11:00:00`）。 |
| `baselineTimeRangeStart` | 字符串 | 可选 | 基线比较时段的开始时间，使用 UTC 日期字符串格式（例如，`2025-01-15 10:00:00`）。比较分析模式必需。 |
| `baselineTimeRangeEnd` | 字符串 | 可选 | 基线比较时段的结束时间，使用 UTC 日期字符串格式（例如，`2025-01-15 11:00:00`）。比较分析模式必需。 |
| `size` | 整数 | 可选 | 要分析的最大文档数。默认为 `1000`。最大为 `10000`。 |
| `queryType` | 字符串 | 可选 | 查询类型。有效值为 `ppl` 和 `dsl`。默认为 `dsl`。 |
| `filter` | 数组 | 可选 | 用于过滤的附加 DSL 查询条件，指定为 JSON 字符串（例如，`["{\"term\": {\"status\": \"error\"}}", "{\"range\": {\"level\": {\"gte\": 3}}}"]`）。 |
| `dsl` | 字符串 | 可选 | 完整的原始 DSL 查询，作为 JSON 字符串。如果提供，则优先于 `filter` 参数。 |
| `ppl` | 字符串 | 可选 | 不包含时间信息的完整 PPL 语句。当 `queryType` 为 `ppl` 时使用。 |

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。

## 限制

数据分布工具有以下限制：

- **最大文档量**：工具每次执行的默认限制为 1,000 个文档，最大可配置限制为 10,000 个文档（`MAX_SIZE_LIMIT = 10000`）。
- **字段基数限制**：高基数字段会被自动过滤以确保有意义的分析结果：
  - ID 字段：最多 30 个唯一值。
  - 数据字段：最多 10 个唯一值（或数据集大小 ÷ 2，以较大者为准）。
- **结果限制**：
  - 比较分析：返回前 10 个字段差异。
  - 单个数据集分析：返回前 30 个字段分布。
  - 每个字段的主要变化：限制为 10 项。
