---
layout: default
title: 监控设置
parent: 配置 OpenSearch
nav_order: 90
---

# 监控设置

OpenSearch 提供设置来监控集群健康和性能的各个方面，包括文件系统操作、JVM 垃圾收集、操作系统指标和进程统计信息。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 文件系统健康监控设置

OpenSearch 支持以下文件系统健康监控设置：

- `monitor.fs.health.enabled`（动态，布尔值）：启用文件系统健康监控以检测缓慢或无响应的文件系统操作。默认值为 `true`。

- `monitor.fs.health.healthy_timeout_threshold`（动态，时间单位）：将文件系统操作视为健康的阈值。耗时更长的操作将被标记为慢速。默认值为 `60s`。强制的最小值为 `1ms`。

- `monitor.fs.health.slow_path_logging_threshold`（动态，时间单位）：记录慢速文件系统路径操作的阈值。默认值为 `5s`。强制的最小值为 `1ms`。

- `monitor.fs.health.refresh_interval`（静态，时间单位）：文件系统健康监控的刷新间隔。默认值为 `60s`。最小值为 `1ms`。

- `monitor.fs.refresh_interval`（静态，时间单位）：文件系统统计监控的刷新间隔。默认值为 `1s`。最小值为 `1s`。

## JVM 监控设置

OpenSearch 支持以下 JVM 监控设置：

- `monitor.jvm.gc.enabled`（静态，布尔值）：启用 JVM 垃圾收集监控。默认值为 `true`。

- `monitor.jvm.gc.overhead.debug`（静态，整数）：用于调试日志记录的 GC 开销百分比阈值。默认值为 `10`。范围为 `0-100`。

- `monitor.jvm.gc.overhead.info`（静态，整数）：用于信息日志记录的 GC 开销百分比阈值。默认值为 `25`。范围为 `0-100`。

- `monitor.jvm.gc.overhead.warn`（静态，整数）：用于警告日志记录的 GC 开销百分比阈值。默认值为 `50`。范围为 `0-100`。

- `monitor.jvm.gc.refresh_interval`（静态，时间单位）：JVM GC 监控的刷新间隔。默认值为 `1s`。最小值为 `1s`。

- `monitor.jvm.refresh_interval`（静态，时间单位）：JVM 统计监控的刷新间隔。默认值为 `1s`。最小值为 `1s`。

## 操作系统和进程监控设置

OpenSearch 支持以下操作系统和进程监控设置：

- `monitor.os.refresh_interval`（静态，时间单位）：操作系统统计监控的刷新间隔。默认值为 `1s`。最小值为 `1s`。

- `monitor.process.refresh_interval`（静态，时间单位）：进程统计监控的刷新间隔。默认值为 `1s`。最小值为 `1s`。
