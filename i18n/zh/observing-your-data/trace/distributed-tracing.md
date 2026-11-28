---
layout: default
title: 分布式追踪
parent: 链路追踪分析
nav_order: 65
---

# 分布式追踪
这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/OpenSearch/issues/6750)。
{: .warning}

分布式追踪用于监控和调试分布式系统。你可以跟踪请求在系统中的流程并识别性能瓶颈和错误。_追踪_是请求流经分布式系统的完整端到端路径。它表示特定操作在分布式架构中穿越各种组件和服务的过程。在分布式追踪中，单个追踪包含一系列称为 _span_ 的带标签时间间隔。Span 有开始和结束时间，可能包括日志或标签等其他元数据来帮助分类发生的事情。

分布式追踪可用于以下目的：

- **优化性能：**识别并解决瓶颈，减少应用程序中的延迟。
- **故障排除错误：**快速定位分布式系统中错误或意外行为的来源。
- **分配资源：**通过了解不同服务的使用模式来优化资源分配。
- **可视化服务依赖关系：**可视化服务之间的依赖关系，帮助你管理架构。

## 分布式追踪管道

OpenSearch 提供了一个分布式追踪管道，可用于摄取、处理和可视化带有查询和告警功能的追踪数据。[OpenTelemetry](https://opentelemetry.io/) 是一个开源可观测性框架，提供一组 API、库、代理和收集器，用于生成、捕获和导出遥测数据。分布式追踪管道由以下组件组成：

- **检测：**使用 OpenTelemetry SDK 检测你的应用程序代码。
- **传播：**在请求通过系统传播时将追踪上下文注入请求。
- **收集：**从应用程序收集追踪数据。
- **处理：**从多个来源聚合追踪数据并用额外的元数据丰富它。
- **导出：**将追踪数据发送到后端进行存储和分析。

OpenSearch 通常被选为存储追踪数据的接收器。

## 链路追踪分析

OpenSearch 提供了一个 `trace-analytics` 插件，用于实时可视化追踪数据。该插件包括用于分析追踪数据的预构建仪表板，如服务地图、延迟直方图和错误率。借助 OpenSearch 的分布式追踪管道，你可以快速识别应用程序中的瓶颈和错误。有关更多信息，请参阅[链路追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/)文档。

## 入门

从 OpenSearch 2.10 开始，分布式追踪功能是实验性的。要开始使用分布式追踪功能，你需要首先使用 `opensearch.experimental.feature.telemetry.enabled` 功能标志启用它，然后使用动态设置 `telemetry.tracer.enabled` 激活追踪器。启用此功能时务必谨慎，因为它可能会消耗系统资源。以下部分描述了启用和配置分布式追踪的详细信息，包括按需故障排除和请求采样。

### 在使用 tarball 的节点上启用标志

启用标志通过新的 Java 虚拟机（JVM）参数切换，该参数在 `OPENSEARCH_JAVA_OPTS` 或 `config/jvm.options` 中设置。

#### 选项 1：在 `opensearch.yml` 文件中启用实验性功能标志

1. 切换到 OpenSearch 安装的顶级目录：

```bash
cd \path\to\opensearch
```

2. 打开 OpenSearch 配置文件夹，然后用文本编辑器打开 `opensearch.yml` 文件。
3. 添加以下行：

```bash
opensearch.experimental.feature.telemetry.enabled=true
```
{% include copy.html %}

4. 保存更改并关闭文件。

#### 选项 2：修改 jvm.options

在启动 OpenSearch 进程之前，将以下行添加到 `config/jvm.options` 以启用该功能及其依赖项：

```bash
-Dopensearch.experimental.feature.telemetry.enabled=true
```
{% include copy.html %}

运行 OpenSearch：

```bash
./bin/opensearch
```
{% include copy.html %}

#### 选项 3：从环境变量启用

作为直接修改 `config/jvm.options` 的替代方法，你可以使用环境变量定义属性。你可以在启动 OpenSearch 时通过单个命令启用此功能，或通过设置环境变量。

要在启动 OpenSearch 时内联添加这些标志，请运行以下命令：

```bash
OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true" ./opensearch-2.9.0/bin/opensearch
```
{% include copy.html %}

要在运行 OpenSearch 之前单独定义环境变量，请运行以下命令：

```bash
export OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true"
 ./bin/opensearch
```
{% include copy.html %}

### 使用 Docker 容器启用

如果你正在运行 Docker，请在 `docker-compose.yml` 的 `environment` 下添加以下行：

```bash
OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true"
```
{% include copy.html %}

### 为 OpenSearch 开发启用

要启用分布式追踪功能，你必须首先在构建 OpenSearch 之前将正确的属性添加到 `run.gradle`。有关如何使用 Gradle 构建 OpenSearch 的信息，请参阅[开发者指南](https://github.com/opensearch-project/OpenSearch/blob/main/DEVELOPER_GUIDE.md#gradle-build)。

将以下属性添加到 `run.gradle` 以启用该功能：

```json
testClusters {
  runTask {
    testDistribution = 'archive'
 if (numZones > 1) numberOfZones = numZones
    if (numNodes > 1) numberOfNodes = numNodes
    systemProperty 'opensearch.experimental.feature.telemetry.enabled', 'true'
    }
 }
 ```
 {% include copy.html %}

### 启用分布式追踪

启用功能标志后，你可以使用以下动态设置启用追踪器（默认禁用），该设置在运行的集群中启用追踪：

```bash
telemetry.tracer.enabled=true
```
{% include copy.html %}

## 安装 OpenSearch OpenTelemetry 插件

OpenSearch 分布式追踪框架旨在通过插件支持各种遥测解决方案。OpenSearch OpenTelemetry 插件 `telemetry-otel` 可用，必须安装才能启用追踪。以下指南为你提供安装说明。

### 导出器

目前，分布式追踪功能为 HTTP 请求和部分传输请求生成追踪和 span。这些追踪和 span 最初使用 OpenTelemetry `BatchSpanProcessor` 保存在内存中，然后根据配置的设置发送到导出器。以下是关键组件：

1. **Span 处理器：**当 span 在请求路径上结束时，OpenTelemetry 将它们提供给 `SpanProcessor` 进行处理和导出。OpenSearch 分布式追踪框架使用 `BatchSpanProcessor`，它按特定的可配置间隔批处理 span，然后将它们发送到导出器。`BatchSpanProcessor` 有以下可用配置：
    - `telemetry.otel.tracer.exporter.max_queue_size`：定义最大队列大小。当队列达到此值时，它将写入导出器。默认为 `2048`。
    - `telemetry.otel.tracer.exporter.delay`：定义延迟——一段时间后，队列中的 span 将被刷新，即使没有足够的 span 来填充 `max_queue_size`。默认为 `2 秒`。
    - `telemetry.otel.tracer.exporter.batch_size`：配置每次导出的最大批大小以减少输入/输出。此值应始终小于 `max_queue_size`。默认为 `512`。
2. **导出器：**导出器负责持久化数据。OpenTelemetry 提供了多个开箱即用的导出器，OpenSearch 支持以下导出器：
    - `LoggingSpanExporter`：将 span 导出到日志文件，在日志目录中生成单独的文件 `_otel_traces.log`。默认为 `telemetry.otel.tracer.span.exporter.class=io.opentelemetry.exporter.logging.LoggingSpanExporter`。
    - `OtlpGrpcSpanExporter`：通过 gRPC 导出 span。要使用此导出器，你需要在节点上安装 `otel-collector`。默认情况下，它写入 http://localhost:4317/ 端点。要使用此导出器，请设置以下静态设置：`telemetry.otel.tracer.span.exporter.class=org.opensearch.telemetry.tracing.exporter.OtlpGrpcSpanExporterProvider`。
    - `LoggingSpanExporter`：将 span 导出到日志文件，在日志目录中生成单独的文件 `_otel_traces.log`。默认为 `telemetry.otel.tracer.span.exporter.class=io.opentelemetry.exporter.logging.LoggingSpanExporter`。

### 采样

分布式追踪可能会生成大量 span，不必要地消耗系统资源。为了减少追踪数量（也称为_样本_），你可以配置不同的采样阈值。默认情况下，采样配置为仅包括所有 HTTP 请求的 1%。采样有以下类型：

1. **头采样：**在启动请求的根 span 之前做出采样决策。OpenSearch 支持两种头采样方法：
    - **概率型：**对传入请求的总体限制，可通过 `telemetry.tracer.sampler.probability` 设置动态调整。此设置范围在 0 到 1 之间。默认为 0.01，表示采样 1% 的传入请求。
    - **按需：**为了调试特定请求，你可以在 HTTP 头中发送 `trace=true` 属性，导致这些请求被采样，而不管概率采样设置如何。
2. **尾采样：**要配置尾采样，请按照 [OpenTelemetry 尾采样文档](https://opentelemetry.io/docs/concepts/sampling/#tail-sampling)中的说明操作。配置取决于你选择的收集器类型。

### Span 收集

`SpanProcessor` 将 span 写入导出器，导出器的选择定义了端点，可以是日志或 gRPC。要使用 gRPC 收集 span，你需要将收集器配置为在每个 OpenSearch 节点上作为 sidecar 进程运行。从收集器，这些 span 可以写入你选择的接收器，如 Jaeger、Prometheus、Grafana 或 FileStore，以进行进一步分析。
