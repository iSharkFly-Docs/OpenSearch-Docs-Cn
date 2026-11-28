---
layout: default
title: 入门指南
parent: 链路追踪分析
nav_order: 1
redirect_from:
  - /observability-plugin/trace/get-started/
  - /monitoring-plugins/trace/get-started/
---

# 链路追踪分析入门指南

OpenSearch 链路追踪分析由两个组件组成——Data Prepper 和链路追踪分析 OpenSearch Dashboards 插件。Data Prepper 仓库包含多个[示例应用程序](https://github.com/opensearch-project/data-prepper/tree/main/examples)，你可以使用它们来入门。

## 数据的基本流程

![从分布式应用程序到 OpenSearch 的数据流图]({{site.url}}{{site.baseurl}}/images/ta.svg)

1. 链路追踪分析依赖于你向应用程序添加检测并生成追踪数据。[OpenTelemetry 文档](https://opentelemetry.io/docs/)包含许多编程语言的示例应用程序，可以帮助你入门，包括 Java、Python、Go 和 JavaScript。

   （在下面的 [Jaeger HotROD](#jaeger-hotrod) 示例中，一个额外的组件——Jaeger 代理——与应用程序一起运行并将数据发送到 OpenTelemetry Collector，但概念类似。）

1. [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/getting-started/) 从应用程序接收数据并将其格式化为 OpenTelemetry 数据。

1. [Data Prepper]({{site.url}}{{site.baseurl}}/clients/data-prepper/index/) 处理 OpenTelemetry 数据，将其转换为适合在 OpenSearch 中使用的格式，并将其索引到 OpenSearch 集群。

1. [链路追踪分析 OpenSearch Dashboards 插件]({{site.url}}{{site.baseurl}}/observing-your-data/trace/ta-dashboards/)以近实时的方式将数据显示为一系列图表和表格，重点关注服务架构、延迟、错误率和吞吐量。

## Jaeger HotROD

链路追踪分析示例应用程序之一是 Jaeger HotROD 演示，它模拟数据流经分布式应用程序的流程。

下载或克隆 [Data Prepper 仓库](https://github.com/opensearch-project/data-prepper)。然后导航到 `examples/jaeger-hotrod/` 并在文本编辑器中打开 `docker-compose.yml`。此文件包含[数据基本流程](#数据的基本流程)中每个元素的容器：

- 带有 Jaeger 代理（`jaeger-agent`）的分布式应用程序（`jaeger-hot-rod`）
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/getting-started/)（`otel-collector`）
- Data Prepper（`data-prepper`）
- 单节点 OpenSearch 集群（`opensearch`）
- OpenSearch Dashboards（`opensearch-dashboards`）

关闭文件并运行 `docker-compose up --build`。容器启动后，在 Web 浏览器中导航到 `http://localhost:8080`。

![HotROD Web 界面]({{site.url}}{{site.baseurl}}/images/hot-rod.png)

点击 Web 界面中的一个按钮向应用程序发送请求。每个请求都会在组成应用程序的服务之间启动一系列操作。从控制台日志中，你可以看到这些操作共享相同的 `trace-id`，这使你可以将请求中的所有操作作为单个*追踪*来跟踪：

```
jaeger-hot-rod  | http://0.0.0.0:8081/customer?customer=392
jaeger-hot-rod  | 2020-11-19T16:29:53.425Z	INFO	frontend/server.go:92	HTTP request received	{"service": "frontend", "trace_id": "12091bd60f45ea2c", "span_id": "12091bd60f45ea2c", "method": "GET", "url": "/dispatch?customer=392&nonse=0.6509021735471818"}
jaeger-hot-rod  | 2020-11-19T16:29:53.426Z	INFO	customer/client.go:54	Getting customer{"service": "frontend", "component": "customer_client", "trace_id": "12091bd60f45ea2c", "span_id": "12091bd60f45ea2c", "customer_id": "392"}
jaeger-hot-rod  | 2020-11-19T16:29:53.430Z	INFO	customer/server.go:67	HTTP request received	{"service": "customer", "trace_id": "12091bd60f45ea2c", "span_id": "252ff7d0e1ac533b", "method": "GET", "url": "/customer?customer=392"}
jaeger-hot-rod  | 2020-11-19T16:29:53.430Z	INFO	customer/database.go:73	Loading customer{"service": "customer", "component": "mysql", "trace_id": "12091bd60f45ea2c", "span_id": "252ff7d0e1ac533b", "customer_id": "392"}
```

这些操作还有一个 `span_id`。*Span* 是来自单个服务的工作单元。每个追踪包含若干个 span。在应用程序开始处理请求后不久，你可以看到 OpenTelemetry Collector 开始导出 span：

```
otel-collector  | 2020-11-19T16:29:53.781Z	INFO	loggingexporter/logging_exporter.go:296	TraceExporter	{"#spans": 1}
otel-collector  | 2020-11-19T16:29:53.787Z	INFO	loggingexporter/logging_exporter.go:296	TraceExporter	{"#spans": 3}
```

然后 Data Prepper 处理来自 OpenTelemetry Collector 的数据并将其索引：

```
data-prepper  | 1031918 [service-map-pipeline-process-worker-2-thread-1] INFO  com.amazon.dataprepper.pipeline.ProcessWorker  –  service-map-pipeline Worker: Processing 3 records from buffer
data-prepper  | 1031923 [entry-pipeline-process-worker-1-thread-1] INFO  com.amazon.dataprepper.pipeline.ProcessWorker  –  entry-pipeline Worker: Processing 1 records from buffer
```

最后，你可以看到 OpenSearch 节点响应索引请求。

```
node-0.example.com  | [2020-11-19T16:29:55,064][INFO ][o.e.c.m.MetadataMappingService] [9fb4fb37a516] [otel-v1-apm-span-000001/NGYbmVD9RmmqnxjfTzBQsQ] update_mapping [_doc]
node-0.example.com  | [2020-11-19T16:29:55,267][INFO ][o.e.c.m.MetadataMappingService] [9fb4fb37a516] [otel-v1-apm-span-000001/NGYbmVD9RmmqnxjfTzBQsQ] update_mapping [_doc]
```

在新的终端窗口中，运行以下命令查看 OpenSearch 集群中的一个原始文档：

```bash
curl -X GET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200/otel-v1-apm-span-000001/_search?pretty&size=1'
```

在 Web 浏览器中导航到 `http://localhost:5601` 并选择**链路追踪分析**。你可以看到在 Jaeger HotROD Web 界面中单击一次的结果：每个 API 和 HTTP 方法的追踪数量、延迟趋势、服务架构的彩色地图，以及可用于深入查看各个操作的追踪 ID 列表。

如果你没有看到你的追踪，请在 OpenSearch Dashboards 中调整时间范围。有关使用该插件的更多信息，请参阅 [OpenSearch Dashboards 插件]({{site.url}}{{site.baseurl}}/observing-your-data/trace/ta-dashboards/)。
