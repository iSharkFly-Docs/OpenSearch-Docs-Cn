---
layout: default
title: 应用程序性能监控
parent: 可观测性工作空间应用
nav_order: 50
has_children: true
has_toc: false
redirect_from:
   - /observing-your-data/apm/
---

# 应用程序性能监控
**3.6 版本引入**
{: .label .label-purple }

应用程序性能监控（APM）通过将服务拓扑数据与速率、错误、持续时间（RED）指标相结合，提供对分布式应用程序的实时监控。APM 提供服务健康状况的统一视图，使您能够快速识别微服务架构中的性能瓶颈和故障。

## 先决条件

APM 需要以下组件:

- 具有可观测性工作空间并启用 APM 设置的 OpenSearch 集群和 OpenSearch Dashboards。有关更多信息，请参阅[可观测性工作空间应用]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/)。
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)。
- [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/)。
- 用于指标存储的 [Prometheus](https://prometheus.io/)，作为 [Prometheus 数据源]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)连接到 OpenSearch。
- 使用 [OpenTelemetry](https://opentelemetry.io/docs/instrumentation/) 进行检测的应用程序。

## APM 架构

以下图像显示了 APM 架构。

![APM architecture]({{site.url}}{{site.baseurl}}/images/apm/architecture.png)

APM 使用以下数据管道来收集、处理和可视化应用程序遥测数据：

1. **[OpenTelemetry SDK](https://opentelemetry.io/docs/instrumentation/)** 对您的应用程序代码进行检测以生成追踪、日志和指标。
2. **[OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)** 通过 OTLP（端口 4317 上的 gRPC 或端口 4318 上的 HTTP）接收遥测数据，处理它，并将其路由到 Data Prepper 和 Prometheus。
3. **[OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/)** 处理追踪并使用 [`otel_apm_service_map` 处理器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/otel-apm-service-map/)生成服务映射和 RED 指标。
4. **OpenSearch** 存储追踪数据、日志和服务拓扑信息。
5. **Prometheus** 通过远程写入存储时间序列 RED 指标。
6. **OpenSearch Dashboards** 提供 APM 用户界面以进行可视化和分析。

## 配置 APM

要配置 APM，请完成以下步骤：

1. **创建可观测性工作空间**：APM 功能仅在可观测性工作空间中可用。要了解如何启用和创建工作空间，请参阅 [OpenSearch Dashboards 的工作空间]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace/)。

2. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件中：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   explore.discoverTraces.enabled: true
   explore.discoverMetrics.enabled: true
   ```
   {% include copy.html %}

3. **检测您的应用程序**：将 [OpenTelemetry SDK](https://opentelemetry.io/docs/instrumentation/) 集成到您的应用程序代码中以生成追踪和日志数据。

4. **配置遥测摄取**：设置 OpenTelemetry Collector 和 Data Prepper 以处理遥测数据并将其路由到 OpenSearch 和 Prometheus。请参阅[配置遥测摄取]({{site.url}}{{site.baseurl}}/observing-your-data/apm/configuring-telemetry-ingestion/)。

5. **在 OpenSearch Dashboards 中配置 APM**：在您的可观测性工作空间中创建数据集、索引模式并连接数据源。请参阅[在 OpenSearch Dashboards 中配置 APM]({{site.url}}{{site.baseurl}}/observing-your-data/apm/configuring-apm/)。

## 使用 APM

完成设置步骤后，使用以下 APM 页面监控您的服务：

- [**服务**]({{site.url}}{{site.baseurl}}/observing-your-data/apm/services/)：查看所有已检测服务的集中目录，包括关键性能指标、每个操作的指标和依赖信息。
- [**拓扑图**]({{site.url}}{{site.baseurl}}/observing-your-data/apm/application-map/)：探索从追踪数据自动生成的交互式拓扑可视化，每个服务节点上叠加了 RED 指标。

APM 与旧版的[应用程序分析]({{site.url}}{{site.baseurl}}/observing-your-data/app-analytics/)和[追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/)功能不同。APM 提供了一种更加集成的体验，将服务拓扑、RED 指标和上下文关联组合到单个工作流中。
{: .note}

## 后续步骤

- [配置遥测摄取]({{site.url}}{{site.baseurl}}/observing-your-data/apm/configuring-telemetry-ingestion/)：设置 OpenTelemetry Collector 和 Data Prepper 以处理遥测数据并将其路由到 OpenSearch 和 Prometheus。
