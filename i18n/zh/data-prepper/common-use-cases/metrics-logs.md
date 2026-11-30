---
layout: default
title: 从日志中派生指标
parent: 常见用例
nav_order: 15
---

# 从日志中派生指标

您可以使用 OpenSearch Data Prepper 从日志中派生指标。

以下示例管道使用 [`http` 源插件]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/http-source) 和 [`grok` 处理器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/grok/) 接收传入的日志。然后使用 [`aggregate` 处理器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/aggregate/) 提取在 30 秒窗口期间聚合的字节指标，并从结果中派生直方图。

此管道将数据写入两个不同的 OpenSearch 索引：

- `logs`：此索引存储经 `grok` 处理器处理后的原始未聚合日志事件。
- `histogram_metrics`：此索引存储使用 `aggregate` 处理器从日志事件中提取的派生直方图指标。

该管道包含两个子管道：

- `apache-log-pipeline-with-metrics`：通过 HTTP 客户端（如 FluentBit）接收日志，使用 `grok` 通过将日志键中的值与 [Apache 通用日志格式](https://httpd.apache.org/docs/2.4/logs.html#accesslog) 进行匹配来从日志中提取重要值。然后将经过 grok 处理的日志转发到两个目标：

 - 名为 `logs` 的 OpenSearch 索引，用于存储原始日志事件。
 - `log-to-metrics-pipeline`，用于进一步聚合和指标派生。

- `log-to-metrics-pipeline`：从 `apache-log-pipeline-with-metrics` 管道接收经过 grok 处理的日志，聚合日志，并根据 `clientip` 和 `request` 键中的值派生字节的直方图指标。最后，它将派生的直方图指标发送到名为 `histogram_metrics` 的 OpenSearch 索引。
  
#### 示例管道

```json
apache-log-pipeline-with-metrics:
  source:
    http:
      # Provide the path for ingestion. ${pipelineName} will be replaced with pipeline name configured for this pipeline.
      # In this case it would be "/apache-log-pipeline-with-metrics/logs". This will be the FluentBit output URI value.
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
        # Specify the required identification keys
        identification_keys: ["clientip", "request"]
        action:
          histogram:
            # Specify the appropriate values for each of the following fields
            key: "bytes"
            record_minmax: true
            units: "bytes"
            buckets: [0, 25000000, 50000000, 75000000, 100000000]
        # Pick the required aggregation period
        group_duration: "30s"
  sink:
    - opensearch:
        ...
        index: "histogram_metrics"
```
{% include copy-curl.html %}
