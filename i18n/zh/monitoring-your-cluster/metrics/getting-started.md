---
layout: default
title: 指标框架
parent: Trace Analytics
nav_order: 65
redirect_from:
  - /monitoring-your-cluster/metrics/
---

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/OpenSearch/issues/10141)。
{: .warning}

虽然 OpenSearch Stats API 提供了对每个节点和整个 OpenSearch 集群内部工作原理的洞察，但统计数据缺乏某些细节（如百分位数），并且不提供更丰富的指标类型（如直方图）的语义。因此，仅使用 Stats API 时，识别集群统计数据中的异常值变得具有挑战性。

指标框架功能为有效监控 OpenSearch 集群添加了全面的指标支持。使用指标框架 API、插件和扩展，开发人员可以添加新的监控指标。此外，OpenSearch 发行版捆绑了 `telemetry-otel` 插件，该插件提供了基于 [OpenTelemetry](https://opentelemetry.io) Java SDK 的指标检测实现。


## 入门

指标框架功能从 OpenSearch 2.11 开始处于实验阶段。要开始使用指标框架功能，你需要首先使用 `opensearch.experimental.feature.telemetry.enabled` 功能标志启用 `telemetry feature`，然后再使用指标框架功能标志。

启用此功能可能会消耗系统资源。在启用指标框架功能之前，请确定你是否有足够的集群资源可供分配。
{: .warning}

### 使用 tarball 在节点上启用功能标志

`enable` 标志通过 Java 虚拟机（JVM）参数切换，该参数在 `OPENSEARCH_JAVA_OPTS` 或 `config/jvm.options` 中设置。

#### 选项 1：在 `opensearch.yml` 文件中启用实验性功能标志

1. 使用以下命令导航到你的 OpenSearch 目录：

  ```bash
  cd \path\to\opensearch
  ```

2. 打开你的 `opensearch.yaml` 文件。
3. 将以下设置添加到 `opensearch.yaml`：

  ```bash
  opensearch.experimental.feature.telemetry.enabled=true
  ```
  {% include copy.html %}

4. 保存更改并关闭文件。

#### 选项 2：修改 jvm.options

要使用 `jvm` 启用指标框架功能，请在启动 OpenSearch 之前将以下行添加到 `config/jvm.options`：

```bash
-Dopensearch.experimental.feature.telemetry.enabled=true
```
{% include copy.html %}

#### 选项 3：从环境变量启用

你可以通过将指标框架环境变量添加到 `OPENSEARCH_JAVA_OPTS` 命令来使用单个命令启用指标框架功能，如以下示例所示：

```bash
OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true" ./opensearch-2.9.0/bin/opensearch
```
{% include copy.html %}

你也可以在运行 OpenSearch 之前单独定义环境变量，方法是运行以下命令：

```bash
export OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true"
 ./bin/opensearch
```
{% include copy.html %}

### 使用 Docker 启用

如果你使用 Docker 运行 OpenSearch，请在 `docker-compose.yml` 的 `environment` 下添加以下行：

```bash
OPENSEARCH_JAVA_OPTS="-Dopensearch.experimental.feature.telemetry.enabled=true"
```
{% include copy.html %}


### 启用指标框架功能

启用功能标志后，你可以使用以下设置启用指标框架功能，该设置在 `opensearch.yaml` 文件中启用指标：

```bash
telemetry.feature.metrics.enabled=true
```

指标框架功能通过插件支持各种遥测解决方案。使用以下说明启用 `telemetry-otel` 插件：


1. **发布间隔：** 指标框架功能可以在本地聚合具有已配置发布间隔唯一信息的指标，然后导出这些指标。默认情况下，间隔为 1 分钟。但是，你可以使用 `telemetry.otel.metrics.publish.interval` 集群设置更改间隔。
2. **导出器：** 导出器负责持久化数据。OpenTelemetry 提供了几个开箱即用的导出器。OpenSearch 支持以下导出器：
    - `LoggingMetricExporter`：将指标导出到日志文件，在 logs 目录中生成一个单独的文件 `_otel_metrics.log`。默认值是 `telemetry.otel.metrics.exporter.class=io.opentelemetry.exporter.logging.LoggingMetricExporter`。
    - `OtlpGrpcMetricExporter`：通过 gRPC 导出 span。要使用此导出器，你需要在节点上安装 `otel-collector`。默认情况下，它写入 http://localhost:4317/ 端点。要使用此导出器，请设置以下静态设置：`telemetry.otel.metrics.exporter.class=io.opentelemetry.exporter.otlp.metrics.OtlpGrpcMetricExporter`。
