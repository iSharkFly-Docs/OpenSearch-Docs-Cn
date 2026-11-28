---
layout: default
title: 异常检测
parent: 常见用例
nav_order: 5
---

# 异常检测

你可以使用 Data Prepper 训练模型并在近实时对时间序列聚合事件生成异常。你可以在管道内生成的事件上生成异常，也可以在直接进入管道的事件（如 OpenTelemetry 指标）上生成异常。你可以将这些滚动窗口聚合的时间序列事件输入到 [`anomaly_detector` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/anomaly-detector/)，它会训练模型并生成带有等级分数的异常。然后你可以配置管道将异常写入单独的索引，以创建文档监控并触发快速告警。

## 来自日志的指标

以下管道从 HTTP source（如 FluentBit）接收日志，通过将 `log` 键中的值与 [Grok Apache Common Log Format](https://httpd.apache.org/docs/2.4/logs.html#accesslog) 匹配来从日志中提取重要值，然后将 grok 处理后的日志转发到 `log-to-metrics-pipeline` 管道和名为 `logs` 的 OpenSearch 索引。

`log-to-metrics-pipeline` 管道从 `apache-log-pipeline-with-metrics` 管道接收 grok 处理后的日志，对其进行聚合，并根据 `clientip` 和 `request` 键中的值派生直方图指标。然后它将直方图指标发送到名为 `histogram_metrics` 的 OpenSearch 索引以及 `log-to-metrics-anomaly-detector-pipeline` 管道。

`log-to-metrics-anomaly-detector-pipeline` 管道从 `log-to-metrics-pipeline` 管道接收聚合的直方图指标，并将其发送到 `anomaly_detector` processor，以使用 Random Cut Forest 算法检测异常。如果算法检测到异常，它会将其发送到名为 `log-metric-anomalies` 的 OpenSearch 索引。

```json
apache-log-pipeline-with-metrics:
  source:
    http:
      # 提供摄取的路径。${pipelineName} 将被替换为此管道配置的管道名称。
      # 在这种情况下，它将是"/apache-log-pipeline-with-metrics/logs"。这将是 FluentBit 输出 URI 值。
      path: "/${pipelineName}/logs"
  processor:
    - grok:
        match:
          log: [ "%{COMMONAPACHELOG_DATATYPED}" ]
  sink:
    - opensearch:
        ...
        index: "logs"
    - pipeline:
        name: "log-to-metrics-pipeline"

log-to-metrics-pipeline:
  source:
    pipeline:
      name: "apache-log-pipeline-with-metrics"
  processor:
    - aggregate:
        # 指定所需的标识键
        identification_keys: ["clientip", "request"]
        action:
          histogram:
            # 为以下每个字段指定适当的值
            key: "bytes"
            record_minmax: true
            units: "bytes"
            buckets: [0, 25000000, 50000000, 75000000, 100000000]
        # 选择所需的聚合期间
        group_duration: "30s"
  sink:
    - opensearch:
        ...
        index: "histogram_metrics"
    - pipeline:
        name: "log-to-metrics-anomaly-detector-pipeline"

log-to-metrics-anomaly-detector-pipeline:
  source:
    pipeline:
      name: "log-to-metrics-pipeline"
  processor:
    - anomaly_detector:
        # 指定要运行异常检测的键
        keys: [ "bytes" ]
        mode:
          random_cut_forest:
  sink:
    - opensearch:
        ...
        index: "log-metric-anomalies"
```
{% include copy-curl.html %}

## 来自追踪的指标

你可以从追踪中派生指标并在这些指标中查找异常。在此示例中，`entry-pipeline` 管道从 OpenTelemetry Collector 接收追踪数据并将其转发到以下管道：

- `span-pipeline` -- 从追踪中提取原始 span。管道将原始 span 发送到任何以 `otel-v1-apm-span` 为前缀的 OpenSearch 索引。

- `service-map-pipeline` -- 聚合和分析追踪以创建表示服务之间连接的文档。管道将这些文档发送到名为 `otel-v1-apm-service-map` 的 OpenSearch 索引。然后你可以通过 OpenSearch Dashboards 的 [Trace Analytics]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/) 插件查看服务映射的可视化。

- `trace-to-metrics-pipeline` -- 根据 `serviceName` 的值聚合和派生追踪的直方图指标。然后管道将派生的指标发送到名为 `metrics_for_traces` 的 OpenSearch 索引和 `trace-to-metrics-anomaly-detector-pipeline` 管道。

`trace-to-metrics-anomaly-detector-pipeline` 管道从 `trace-to-metrics-pipeline` 接收聚合的直方图指标，并将其发送到 `anomaly_detector` processor，以使用 Random Cut Forest 算法检测异常。如果算法检测到任何异常，它会将其发送到名为 `trace-metric-anomalies` 的 OpenSearch 索引。

```json
entry-pipeline:
  source:
    otel_trace_source:
      # 提供摄取的路径。${pipelineName} 将被替换为此管道配置的管道名称。
      # 在这种情况下，它将是"/entry-pipeline/v1/traces"。这将是 OpenTelemetry Exporter
      # 配置中的端点 URI 路径。
      # path: "/${pipelineName}/v1/traces"
  processor:
    - trace_peer_forwarder:
  sink:
    - pipeline:
        name: "span-pipeline"
    - pipeline:
        name: "service-map-pipeline"
    - pipeline:
        name: "trace-to-metrics-pipeline"

span-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - otel_trace_raw:
  sink:
    - opensearch:
        ...
        index_type: "trace-analytics-raw"

service-map-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - service_map:
  sink:
    - opensearch:
        ...
        index_type: "trace-analytics-service-map"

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
        # 选择所需的聚合期间
        group_duration: "30s"
  sink:
    - opensearch:
        ...
        index: "metrics_for_traces"
    - pipeline:
        name: "trace-to-metrics-anomaly-detector-pipeline"

trace-to-metrics-anomaly-detector-pipeline:
  source:
    pipeline:
      name: "trace-to-metrics-pipeline"
  processor:
    - anomaly_detector:
        # 以下键将在为 durationInNanos 生成的直方图的最大值中查找异常。
        keys: [ "max" ]
        mode:
          random_cut_forest:
  sink:
    - opensearch:
        ...
        index: "trace-metric-anomalies"
```
{% include copy-curl.html %}

## OpenTelemetry 指标

你可以创建一个管道来接收 OpenTelemetry 指标并检测这些指标中的异常。在此示例中，`entry-pipeline` 从 OpenTelemetry Collector 接收指标。如果指标类型为 `GAUGE` 且指标名称为 `totalApiBytesSent`，processor 将其发送到 `ad-pipeline` 管道。

`ad-pipeline` 管道从入口管道接收指标，并使用 [`anomaly_detector` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/anomaly-detector/) 对指标值执行异常检测。

```json
entry-pipeline:
  source:
    otel_metrics_source:
  processor:
    - otel_metrics:
  route:
    - gauge_route: '/kind = "GAUGE" and /name = "totalApiBytesSent"'
  sink:
    - pipeline:
        name: "ad-pipeline"
        routes:
          - gauge_route
    - opensearch:
        ...
        index: "otel-metrics"

ad-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
    processor:
      - anomaly_detector:
        # 使用"value"作为需要运行异常检测器的键
        keys: [ "value" ]
        mode:
          random_cut_forest:
    sink:
      - opensearch:
        ...
        index: otel-metrics-anomalies                     
```
{% include copy-curl.html %}
