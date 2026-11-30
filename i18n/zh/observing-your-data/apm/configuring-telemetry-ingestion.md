---
layout: default
title: 配置遥测数据采集
nav_order: 10
parent: 应用性能监控
grand_parent: 可观测性工作区应用
---

# 配置遥测数据采集
**3.6 版本引入**
{: .label .label-purple }

要使用 APM，您需要使用 OpenTelemetry Collector 和 Data Prepper 管道将应用追踪和日志采集到 OpenSearch 中。有关完整 APM 架构的概述，请参阅 [APM 架构]({{site.url}}{{site.baseurl}}/observing-your-data/apm/#apm-architecture)。

本页介绍如何配置 OpenTelemetry Collector 和 Data Prepper 以处理遥测数据并将其路由到 OpenSearch 和 Prometheus。

## 配置 OpenTelemetry Collector

[OpenTelemetry (OTel) Collector](https://opentelemetry.io/docs/collector/) 充当所有应用遥测数据的入口点。它通过 OpenTelemetry 协议（OTLP）接收数据，并将追踪和日志路由到 Data Prepper，同时将指标发送到 Prometheus。

以下示例显示了将遥测数据路由到 Data Prepper 和 Prometheus 的关键导出器和管道配置：

```yaml
exporters:
  otlp/opensearch:
    endpoint: "data-prepper:21893"
    tls:
      insecure: true
      insecure_skip_verify: true

  otlphttp/prometheus:
    endpoint: "http://prometheus:9090/api/v1/otlp"
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [resourcedetection, memory_limiter, transform, batch]
      exporters: [otlp/opensearch]

    metrics:
      receivers: [otlp]
      processors: [resourcedetection, memory_limiter, batch]
      exporters: [otlphttp/prometheus]

    logs:
      receivers: [otlp]
      processors: [resourcedetection, memory_limiter, transform, batch]
      exporters: [otlp/opensearch]
```
{% include copy.html %}

`otlp/opensearch` 导出器将追踪和日志发送到 Data Prepper。`otlphttp/prometheus` 导出器直接将指标发送到 Prometheus。有关包含接收器、处理器和遥测设置的完整 OTel Collector 配置示例，请参阅 [observability-stack 存储库](https://github.com/opensearch-project/observability-stack/blob/main/docker-compose/otel-collector/config.yaml)。
{: .note}

## 配置 Data Prepper 管道

Data Prepper 从 OTel Collector 接收遥测数据，并将其处理为 APM 所需的格式。管道架构通过专门的子管道路由数据，用于日志、追踪和服务映射生成。

以下示例显示了完整的 Data Prepper 管道配置：

```yaml
# 主 OTLP 管道 - 接收所有遥测数据并按类型路由
otlp-pipeline:
  source:
    otlp:
      ssl: false
  route:
    - logs: "getEventType() == \"LOG\""
    - traces: "getEventType() == \"TRACE\""
  sink:
    - pipeline:
        name: "otel-logs-pipeline"
        routes:
          - "logs"
    - pipeline:
        name: "otel-traces-pipeline"
        routes:
          - "traces"

# 日志处理管道
otel-logs-pipeline:
  workers: 5 # 设置工作线程的配置示例
  delay: 10 # 设置延迟的配置示例
  source:
    pipeline:
      name: "otlp-pipeline"
  buffer:
    bounded_blocking:
  sink:
    - opensearch:
        hosts: ["https://<opensearch-host>:9200"]
        username: <username>
        password: <password>
        insecure: true
        index_type: log-analytics-plain

# 追踪处理管道
otel-traces-pipeline:
  source:
    pipeline:
      name: "otlp-pipeline"
  sink:
    - pipeline:
        name: "traces-raw-pipeline"
    - pipeline:
        name: "service-map-pipeline"

# 原始追踪存储管道
traces-raw-pipeline:
  source:
    pipeline:
      name: "otel-traces-pipeline"
  processor:
    - otel_traces:
  sink:
    - opensearch:
        hosts: ["https://<opensearch-host>:9200"]
        username: <username>
        password: <password>
        insecure: true
        index_type: trace-analytics-plain-raw

# 服务映射和 APM 指标管道
service-map-pipeline:
  source:
    pipeline:
      name: "otel-traces-pipeline"
  processor:
    - otel_apm_service_map:
        group_by_attributes: [telemetry.sdk.language] # 添加任何资源属性以进行分组
  route:
    - otel_apm_service_map_route: 'getEventType() == "SERVICE_MAP"'
    - service_processed_metrics: 'getEventType() == "METRIC"'
  sink:
    - opensearch:
        hosts: ["https://<opensearch-host>:9200"]
        username: <username>
        password: <password>
        index_type: otel-v2-apm-service-map
        routes: [otel_apm_service_map_route]
        insecure: true
    - prometheus:
        url: "http://prometheus:9090/api/v1/write"
        routes: [service_processed_metrics]
```
{% include copy.html %}

### 管道架构

Data Prepper 管道使用以下步骤处理遥测数据：

1. 入口管道（`otlp-pipeline`）在端口 21893 上接收所有遥测数据，并将日志和追踪路由到各自的子管道。
2. 日志管道（`otel-logs-pipeline`）将 `time` 字段映射到 `@timestamp`，并使用 `log-analytics-plain` 索引类型将日志写入 OpenSearch。
3. 追踪管道（`otel-traces-pipeline`）将追踪分发到原始存储管道和服务映射管道。
4. 原始追踪管道（`traces-raw-pipeline`）使用 `otel_traces` 处理器处理单个追踪 span，并使用 `trace-analytics-plain-raw` 索引类型将它们存储在 OpenSearch 中。
5. 服务映射管道（`service-map-pipeline`）使用 `otel_apm_service_map` 处理器生成服务依赖关系映射和 RED 指标。服务映射拓扑数据写入 OpenSearch，RED 指标通过远程写入导出到 Prometheus。

`otel_apm_service_map` 处理器的两个关键配置选项是 `group_by_attributes`（确定如何在拓扑图中对服务进行分组）和 `window_duration`（设置聚合追踪数据的时间窗口）。有关完整的配置详细信息，请参阅 [APM 服务映射处理器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/otel-apm-service-map/)。
{: .note}

## 验证采集

配置 OTel Collector 和 Data Prepper 后，验证数据是否正确流动：

1. 验证在您的 OpenSearch 集群中创建了以下索引：
   - `otel-v1-apm-span-*`：原始追踪 span。
   - `otel-v2-apm-service-map`：服务拓扑数据。
   - `logs-otel-v1-*`：应用程序日志。

2. 验证 Data Prepper 远程写入目标在您的 Prometheus 实例中处于活动状态。

3. 在您的可观测性工作区中，选择左侧导航栏中的 **应用性能** > **服务**，以确认您的服务出现在[服务]({{site.url}}{{site.baseurl}}/observing-your-data/apm/services/)目录和[拓扑图]({{site.url}}{{site.baseurl}}/observing-your-data/apm/application-map/)中。

确保 OTel Collector、Data Prepper、OpenSearch 和 Prometheus 之间的所有端口映射都正确。端口不匹配是采集失败的常见原因。
{: .warning}

## 下一步

- [在 OpenSearch Dashboards 中配置 APM]({{site.url}}{{site.baseurl}}/observing-your-data/apm/configuring-apm/)：创建数据集、索引模式并配置 APM 设置以开始使用 APM 功能。
