---
layout: default
title: 从追踪派生指标
parent: 常见用例
nav_order: 20
---

# 从追踪派生指标

你可以使用 Data Prepper 从 OpenTelemetry 追踪派生指标。以下示例管道接收传入的追踪，并提取一个名为 `durationInNanos` 的指标，在 30 秒的滚动窗口上进行聚合。然后它从传入的追踪派生直方图。

管道包含以下管道：

- `entry-pipeline` – 从 OpenTelemetry collector 接收追踪数据并将其转发到 `trace_to_metrics_pipeline` 管道。

- `trace-to-metrics-pipeline` - 从 `entry-pipeline` 管道接收追踪数据，对其进行聚合，并根据 `serviceName` 字段的值从追踪派生 `durationInNanos` 的直方图。然后它将派生的指标发送到名为 `metrics_for_traces` 的 OpenSearch 索引。

```json
entry-pipeline:
  source:
    otel_trace_source:
      # 提供摄取的路径。${pipelineName} 将被替换为管道名称。
      # 在这种情况下，它将是"/entry-pipeline/v1/traces"。这将是 OpenTelemetry Exporter 配置中的端点 URI 路径。
      path: "/${pipelineName}/v1/traces"
  sink:
    - pipeline:
        name: "trace-to-metrics-pipeline"

trace-to-metrics-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - aggregate:
        # 选择所需的标识键
        identification_keys: ["serviceName"]
        action:
          histogram:
            # 为以下每个字段选择适当的值
            key: "durationInNanos"
            record_minmax: true
            units: "seconds"
            buckets: [0, 10000000, 50000000, 100000000]
        # 指定聚合期间
        group_duration: "30s"
  sink:
    - opensearch:
        ...
        index: "metrics_for_traces"
```
{% include copy-curl.html %}
