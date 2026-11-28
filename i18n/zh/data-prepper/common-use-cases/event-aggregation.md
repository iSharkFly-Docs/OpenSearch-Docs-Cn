---
layout: default
title: 事件聚合
parent: 常见用例
nav_order: 25
---

# 事件聚合

你可以使用 Data Prepper 在一段时间内聚合来自不同事件的数据。聚合事件可以帮助减少不必要的日志量，并管理像作为单独事件接收的多行日志这样的用例。[`aggregate` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/aggregate/) 是一个有状态的 processor，它根据一组指定标识键的值对事件进行分组，并对每个组执行可配置的操作。

`aggregate` processor 状态存储在内存中。例如，为了将四个事件组合成一个，processor 需要保留前三个事件的部分。事件聚合组的状态保持一段可配置的时间。根据你的日志、正在使用的聚合操作以及 processor 配置中的内存选项数量，聚合可能会在很长一段时间内进行。

## 基本用法

以下示例管道使用 [`grok` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/grok/) 提取字段 `sourceIp`、`destinationIp` 和 `port`，然后使用 [`aggregate` processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/aggregate/) 和 `put_all` 操作在 30 秒内对这些字段进行聚合。在 30 秒期限结束时，聚合的日志被发送到 OpenSearch sink。

```json
aggregate_pipeline:  
   source:
     http:
      path: "/${pipelineName}/logs"
   processor:
     - grok:
         match: 
           log: ["%{IPORHOST:sourceIp} %{IPORHOST:destinationIp} %{NUMBER:port:int}"]
     - aggregate:
         group_duration: "30s"
         identification_keys: ["sourceIp", "destinationIp", "port"]
         action:
           put_all:
   sink:
     - opensearch:
         ...
         index: aggregated_logs
```
{% include copy-curl.html %}

例如，考虑以下批量日志：

```json
{ "log": "127.0.0.1 192.168.0.1 80", "status": 200 }
{ "log": "127.0.0.1 192.168.0.1 80", "bytes": 1000 }
{ "log": "127.0.0.1 192.168.0.1 80" "http_verb": "GET" }
```
{% include copy-curl.html %}

`grok` processor 将提取键，使日志事件看起来像以下示例。这些事件现在拥有 `aggregate` processor 对 `identification_keys` 所需的数据。

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "port": 80, "status": 200 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "port": 80, "bytes": 1000 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "port": 80, "http_verb": "GET" }
```
{% include copy-curl.html %}

30 秒后，`aggregate` processor 将以下聚合日志写入 sink：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "port": 80, "status": 200, "bytes": 1000, "http_verb": "GET" }
```
{% include copy-curl.html %}

## 删除重复项

你可以通过从传入事件派生键并为 `aggregate` processor 指定 `remove_duplicates` 选项来删除重复条目。此操作立即处理组的第一个事件并丢弃该组中的所有后续事件。

在以下示例中，第一个事件使用标识键 `sourceIp` 和 `destinationIp` 进行处理：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }
```
{% include copy-curl.html %}

然后管道将丢弃以下事件，因为它具有相同的键：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 1000 }
```
{% include copy-curl.html %}

管道处理此事件并创建一个新组，因为 `sourceIp` 不同：

```json
{ "sourceIp": "127.0.0.2", "destinationIp": "192.168.0.1", "bytes": 1000 }
```
{% include copy-curl.html %}

## 日志聚合和条件路由

你可以使用多个插件将日志聚合与条件路由结合起来。在此示例中，管道 `log-aggregate-pipeline` 使用 HTTP 客户端（如 FluentBit）接收日志，并通过将 `log` 键中的值与 [Apache Common Log Format](https://httpd.apache.org/docs/2.4/logs.html) 匹配来从日志中提取重要值。

管道使用 Grok 模式从日志中提取的两个值包括 `response` 和 `clientip`。然后 `aggregate` processor 使用 `clientip` 值以及 `remove_duplicates` 选项来丢弃任何包含在给定 `group_duration` 内已处理的 `clientip` 的日志。

管道中存在三个路由或条件语句。这些路由将响应的值分为 `2xx`、`3xx`、`4xx` 和 `5xx` 响应。状态为 `2xx` 或 `3xx` 的日志发送到 `aggregated_2xx_3xx` 索引，状态为 `4xx` 的日志发送到 `aggregated_4xx 索引`，状态为 `5xx` 的日志发送到 `aggregated_5xx` 索引。

```json
log-aggregate-pipeline:
  source:
    http:
      # 提供摄取的路径。${pipelineName} 将被替换为此管道配置的管道名称。
      # 在这种情况下，它将是"/log-aggregate-pipeline/logs"。这将是 FluentBit 输出 URI 值。
      path: "/${pipelineName}/logs"
  processor:
    - grok:
        match:
          log: [ "%{COMMONAPACHELOG_DATATYPED}" ]
    - aggregate:
        identification_keys: ["clientip"]
        action:
          remove_duplicates:
        group_duration: "180s"
  route:
    - 2xx_status: "/response >= 200 and /response < 300"
    - 3xx_status: "/response >= 300 and /response < 400"
    - 4xx_status: "/response >= 400 and /response < 500"
    - 5xx_status: "/response >= 500 and /response < 600"
  sink:
    - opensearch:
        ...
        index: "aggregated_2xx_3xx"
        routes:
          - 2xx_status
          - 3xx_status
    - opensearch:
        ...
        index: "aggregated_4xx"
        routes:
          - 4xx_status
    - opensearch:
        ...
        index: "aggregated_5xx"
        routes:
          - 5xx_status
```
