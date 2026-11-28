---
layout: default
title: 监控
parent: 管理 Data Prepper
nav_order: 25
---
 
# 使用指标监控 Data Prepper

你可以使用 [Micrometer](https://micrometer.io/) 通过指标监控 Data Prepper。有两种类型的指标：JVM/系统指标和插件指标。[Prometheus](https://prometheus.io/) 用作默认的指标后端。

## JVM 和系统指标

JVM 和系统指标是用于监控 Data Prepper 实例的运行时指标。它们包括类加载器、内存、垃圾回收、线程等的指标。有关更多信息，请参阅 [JVM 和系统指标](https://micrometer.io/?/docs/ref/jvm)。

### 命名

JVM 和系统指标遵循 [Micrometer](https://micrometer.io/?/docs/concepts#_naming_meters) 中的预定义名称。例如，内存使用的 Micrometer 指标名称是 `jvm.memory.used`。Micrometer 更改名称以匹配指标系统。按照相同的示例，`jvm.memory.used` 向 Prometheus 报告为 `jvm_memory_used`，向 Amazon CloudWatch 报告为 `jvm.memory.used.value`。

### 服务

默认情况下，指标从 Data Prepper 服务器上的 **/metrics/sys** 端点以 Prometheus 抓取格式提供。你可以配置 Prometheus 从 Data Prepper URL 抓取。然后 Prometheus 轮询 Data Prepper 获取指标并将其存储在数据库中。要可视化数据，你可以设置任何接受 Prometheus 指标的前端，例如 [Grafana](https://prometheus.io/docs/visualization/grafana/)。你可以更新配置以将指标提供给其他注册表，如 Amazon CloudWatch，它不需要或托管端点，而是直接将指标发布到 CloudWatch。

## 插件指标

插件报告自己的指标。Data Prepper 使用命名约定来帮助保持指标的一致性。插件指标不使用维度。


1. AbstractBuffer
    - Counter
        - `recordsWritten`：写入缓冲区的记录数
        - `recordsRead`：从缓冲区读取的记录数
        - `recordsProcessed`：从缓冲区读取并标记为已处理的记录数
        - `writeTimeouts`：缓冲区中写入超时的计数
    - Gauge
        - `recordsInBuffer`：缓冲区中的记录数
        - `recordsInFlight`：从缓冲区读取并正在由 data-prepper 下游（例如 processor、sink）处理的记录数
    - Timer
        - `readTimeElapsed`：从缓冲区读取所用的时间
        - `checkpointTimeElapsed`：检查点所用的时间
2. AbstractProcessor
    - Counter
        - `recordsIn`：进入 processor 的记录数
        - `recordsOut`：从 processor 输出的记录数
    - Timer
        - `timeElapsed`：processor 初始化期间所用的时间
3. AbstractSink
    - Counter
        - `recordsIn`：进入 sink 的记录数
    - Timer
        - `timeElapsed`：sink 执行期间所用的时间

### 命名

指标遵循 **PIPELINE_NAME_PLUGIN_NAME_METRIC_NAME** 的命名约定。例如，名为 **output-pipeline** 的管道中 **opensearch-sink** 插件的 **recordsIn** 指标具有 **output-pipeline_opensearch_sink_recordsIn** 的限定名称。

### 服务

默认情况下，指标从 Data Prepper 服务器上的 **/metrics/sys** 端点以 Prometheus 抓取格式提供。你可以配置 Prometheus 从 Data Prepper URL 抓取。Data Prepper 服务器端口的默认值为 `4900`，你可以修改它，此端口可用于任何接受 Prometheus 指标的前端，例如 [Grafana](https://prometheus.io/docs/visualization/grafana/)。你可以更新配置以将指标提供给其他注册表，如 CloudWatch，它不需要或托管端点，而是直接将指标发布到 CloudWatch。
