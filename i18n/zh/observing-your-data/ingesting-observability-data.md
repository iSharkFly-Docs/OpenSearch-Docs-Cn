---
layout: default
title: 采集可观测性数据
nav_order: 20
---

# 采集可观测性数据

在您可以在 OpenSearch Dashboards 中分析可观测性数据之前，您的应用程序必须将数据发送到 OpenSearch 或 OpenSearch 可以查询的后端。日志和追踪存储在 OpenSearch 索引中。指标存储在 Prometheus 中，OpenSearch 通过 Prometheus 数据源查询它，或者存储在 OpenSearch 索引中。

文档中描述的设置使用以下组件：

- 使用 [OpenTelemetry](https://opentelemetry.io/docs/) SDK 检测的应用程序生成追踪、指标和日志。
- 日志收集器，如 [Fluent Bit](https://docs.fluentbit.io/manual/)，读取日志文件并发送日志行。
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) 从应用程序接收数据并按类型路由。
- [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) 解析和丰富日志和追踪，并将它们写入 OpenSearch 索引。
- [Prometheus](https://prometheus.io/) 存储指标。OpenSearch 通过 [Prometheus 数据源]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)查询 Prometheus，因此 Prometheus 服务器必须可以从 OpenSearch 节点访问。

## 采集路径

下表列出了可观测性数据到达 OpenSearch 或 Prometheus 的典型路径。找到您想要采集的数据类型，然后按照其路径的设置说明进行操作。

| 数据 | 路径 | 设置 |
|:---|:---|:---|
| 日志 | 日志收集器或 OpenTelemetry Collector → Data Prepper → OpenSearch 索引 <br><br> 或 <br><br> 日志收集器 → OpenSearch 索引 | [日志分析入门]({{site.url}}{{site.baseurl}}/observing-your-data/log-ingestion/)（Fluent Bit 教程）<br> [将日志数据采集到 OpenSearch]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/ingesting-log-data/) <br> [日志分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/log-analytics/) <br> [OTel 日志源]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/otel-logs-source/) <br> [Fluent Bit OpenSearch 输出](https://docs.fluentbit.io/manual/pipeline/outputs/opensearch) <br> [Logstash]({{site.url}}{{site.baseurl}}/tools/logstash/index/) |
| 追踪 | 检测的应用程序 → OpenTelemetry Collector → Data Prepper → OpenSearch 跨度和服务映射索引 | [追踪分析入门]({{site.url}}{{site.baseurl}}/observing-your-data/trace/getting-started/)（Jaeger HotROD 教程）<br> [使用 Data Prepper 进行追踪分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/trace-analytics/) <br> [OTel 追踪源]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/otel-trace-source/) |
| 指标 | 检测的应用程序 → OpenTelemetry Collector → Prometheus <br><br> 或 <br><br> 检测的应用程序 → OpenTelemetry Collector → Data Prepper → OpenSearch 索引 | [将 Prometheus 连接到 OpenSearch]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/) <br> [指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/) <br> [OTel 指标源]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/otel-metrics-source/) |
| APM 的日志、追踪和指标 | 检测的应用程序 → OpenTelemetry Collector → Data Prepper → OpenSearch 索引（日志和追踪）和 Prometheus（指标） | [配置遥测采集]({{site.url}}{{site.baseurl}}/observing-your-data/apm/configuring-telemetry-ingestion/) |
| 代理追踪 | 使用 OpenSearch 生成式 AI 可观测性 SDK 检测的应用程序 → OpenTelemetry Collector → Data Prepper → OpenSearch 索引 | [检测您的应用程序]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/instrument/) |

追踪分析和 APM 需要其 Data Prepper 管道创建的数据，因此请按照您计划使用的应用程序的设置说明进行操作。

## 相关文档

- 要为常见数据源安装预配置的仪表板和可视化，请参阅[集成]({{site.url}}{{site.baseurl}}/dashboards/integrations/index/)。
- 有关某些经典可观测性应用程序所需的索引命名约定和字段映射，请参阅[可观测性简单模式]({{site.url}}{{site.baseurl}}/observing-your-data/ss4o/)。
