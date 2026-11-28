---
layout: default
title: Data Prepper 
nav_order: 1
has_children: false
has_toc: false
nav_exclude: true
permalink: /data-prepper/
redirect_from: 
  - /clients/data-prepper/index/
  - /monitoring-plugins/trace/data-prepper/
  - /data-prepper/index/
---

# Data Prepper

Data Prepper 是一个服务器端数据收集器，能够对数据进行过滤、丰富、转换、规范化和聚合，以用于下游分析和可视化。

Data Prepper 允许用户构建自定义管道以改善应用程序的运营视图。Data Prepper 的两个常见用途是链路追踪分析和日志分析。[链路追踪分析]({{site.url}}{{site.baseurl}}/observability-plugin/trace/index/)可以帮助你可视化事件流并识别性能问题，[日志分析]({{site.url}}{{site.baseurl}}/observability-plugin/log-analytics/)可以改善搜索、分析并提供对应用程序的洞察。

## 概念

Data Prepper 包含一个或多个**管道**，根据管道内设置的组件收集和过滤数据。每个组件都是可插拔的，使你能够使用自己的自定义实现。这些组件包括以下内容：

- 一个 [source](#source)
- 一个或多个 [sinks](#sink)
- （可选）一个 [buffer](#buffer)
- （可选）一个或多个 [processors](#processor)

Data Prepper 的单个实例可以有一个或多个管道。

每个管道定义包含两个必需组件：**source** 和 **sink**。如果 Data Prepper 管道中缺少 buffer 和 processor，Data Prepper 将使用默认 buffer 和空操作处理器。

### Source 

Source 是输入组件，定义 Data Prepper 管道消费事件的机制。一个管道只能有一个 source。Source 可以通过 HTTP 或 HTTPS 接收事件，也可以从外部端点（如用于追踪和指标的 OTeL Collector 和 Amazon Simple Storage Service (Amazon S3)）读取来消费事件。Source 根据事件的格式（如字符串、JSON、Amazon CloudWatch 日志或 open telemetry trace）有自己的配置选项。Source 组件消费事件并将其写入 buffer 组件。

### Buffer

Buffer 组件充当 source 和 sink 之间的层。Buffer 可以是基于内存的，也可以是基于磁盘的。默认 buffer 使用名为 `bounded_blocking` 的内存队列，该队列受事件数量限制。如果管道配置中没有明确提到 buffer 组件，Data Prepper 将使用默认的 `bounded_blocking`。

### Sink

Sink 是输出组件，定义 Data Prepper 管道发布事件的目的地。Sink 目的地可以是服务（如 OpenSearch 或 Amazon S3）或另一个 Data Prepper 管道。当使用另一个 Data Prepper 管道作为 sink 时，你可以根据数据需求将多个管道链接在一起。Sink 根据目的地类型包含自己的配置选项。

### Processor

Processor 是 Data Prepper 管道中的单元，可以在将记录发布到 sink 组件之前，使用所需的格式过滤、转换和丰富事件。如果管道配置中未定义 processor，事件将以 source 组件中定义的格式发布。你可以在管道中有多个 processor。当使用多个 processor 时，processor 按照它们在管道规范中定义的顺序运行。

## 示例管道配置

要了解所有管道组件如何在 Data Prepper 配置中运行，请参阅以下示例。每个管道配置使用 `yaml` 文件格式。

### 最小组件

此管道配置从文件 source 读取并写入同一路径中的另一个文件。它使用 buffer 和 processor 的默认选项。

```yml
sample-pipeline:
  source:
    file:
        path: <path/to/input-file>
  sink:
    - file:
        path: <path/to/output-file>
```

### 所有组件

以下管道使用从 `input-file` 读取字符串事件的 source。然后 source 将数据推送到 buffer，buffer 的最大大小限制为 `1024`。管道配置为有 `4` 个 worker，每个 worker 每 `100 毫秒`从 buffer 读取最多 `256` 个事件。每个 worker 运行 `string_converter` processor 并将 processor 的输出写入 `output-file`。

```yml
sample-pipeline:
  workers: 4 #worker 数量
  delay: 100 # 以毫秒为单位，worker 运行的频率
  source:
    file:
        path: <path/to/input-file>
  buffer:
    bounded_blocking:
      buffer_size: 1024 # buffer 接受的最大事件数
      batch_size: 256 # buffer 每次读取排出的最大事件数
  processor:
    - string_converter:
       upper_case: true
  sink:
    - file:
       path: <path/to/output-file>
```

## 后续步骤

要开始使用 Data Prepper 构建自己的自定义管道，请参阅[快速入门]({{site.url}}{{site.baseurl}}/clients/data-prepper/get-started/)。
