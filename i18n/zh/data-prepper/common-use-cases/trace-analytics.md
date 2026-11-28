---
layout: default
title: 链路追踪分析
parent: 常见用例
nav_order: 60
---

# 链路追踪分析

链路追踪分析允许你收集追踪数据并自定义管道来摄取和转换数据以在 OpenSearch 中使用。以下内容概述了 Data Prepper 中的链路追踪分析工作流程、如何配置它以及如何可视化追踪数据。

## 介绍

当使用 Data Prepper 作为服务器端组件收集追踪数据时，你可以自定义 Data Prepper 管道来摄取和转换数据以在 OpenSearch 中使用。转换后，你可以可视化转换后的追踪数据，以便在 OpenSearch Dashboards 内的 Observability 插件中使用。追踪数据提供了对应用程序性能的可见性，并帮助你获取有关各个追踪的更多信息。

以下流程图说明了链路追踪分析工作流程，从运行 OpenTelemetry Collector 到使用 OpenSearch Dashboards 进行可视化。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper/trace-analytics/trace-analytics-components.jpg" alt="Trace analytics component overview">{: .img-fluid}

要监控链路追踪分析，你需要在服务环境中设置以下组件：
- 向应用程序添加**检测**，以便它可以生成遥测数据并将其发送到 OpenTelemetry collector。
- 运行 **OpenTelemetry collector** 作为 Amazon Elastic Kubernetes Service (Amazon EKS) 的 sidecar 或 daemonset、Amazon Elastic Container Service (Amazon ECS) 的 sidecar 或 Amazon Elastic Compute Cloud (Amazon EC2) 上的代理。你应该配置 collector 将追踪数据导出到 Data Prepper。
- 部署 **Data Prepper** 作为 OpenSearch 的摄取收集器。配置它将丰富的追踪数据发送到你的 OpenSearch 集群或 Amazon OpenSearch Service 域。
- 使用 **OpenSearch Dashboards** 可视化和检测分布式应用程序中的问题。

## 链路追踪分析管道

要在 Data Prepper 中监控链路追踪分析，我们提供三个管道：`entry-pipeline`、`raw-trace-pipeline` 和 `service-map-pipeline`。以下图片概述了这些管道如何协同工作以监控链路追踪分析。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper/trace-analytics/trace-analytics-pipeline.jpg" alt="Trace analytics pipeline overview">{: .img-fluid}


### OpenTelemetry trace source
 
[OpenTelemetry source]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/otel-trace-raw/) 接受来自 OpenTelemetry Collector 的追踪数据。该 source 遵循 [OpenTelemetry Protocol](https://github.com/open-telemetry/opentelemetry-specification/tree/master/specification/protocol) 并正式支持通过 gRPC 传输和使用行业标准加密（TLS/HTTPS）。

### Processor

链路追踪分析功能有三个 processor：

* *otel_traces_raw* - *otel_traces_raw* processor 从 [*otel-trace-source*]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/otel-trace/) 接收 [span](https://github.com/opensearch-project/data-prepper/blob/fa65e9efb3f8d6a404a1ab1875f21ce85e5c5a6d/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/trace/Span.java) 记录的集合，并执行有状态处理、提取和完成与 trace-group 相关的字段。
* *otel_traces_group* - *otel_traces_group* processor 通过查找 OpenSearch 后端来填充 [span](https://github.com/opensearch-project/data-prepper/blob/298e7931aa3b26130048ac3bde260e066857df54/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/trace/Span.java) 记录集合中缺失的与 trace-group 相关的字段。
* *service_map_stateful* – *service_map_stateful* processor 对追踪数据执行所需的预处理并构建元数据以显示 `service-map` 仪表板。


### OpenSearch sink

OpenSearch 提供了一个通用的 sink，将数据写入 OpenSearch 作为目标。[OpenSearch sink]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/) 具有与 OpenSearch 集群相关的配置选项，如端点、SSL、用户名/密码、索引名称、索引模板和索引状态管理。

该 sink 为链路追踪分析功能提供特定配置。这些配置允许 sink 使用特定于链路追踪分析的索引和索引模板。以下 OpenSearch 索引特定于链路追踪分析：

* *otel-v1-apm-span* – *otel-v1-apm-span* 索引存储来自 [otel_traces_raw]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/otel-trace-raw/) processor 的输出。
* *otel-v1-apm-service-map* – *otel-v1-apm-service-map* 索引存储来自 [service_map_stateful]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/service-map-stateful/) processor 的输出。

## 追踪调优

从 0.8.x 版本开始，Data Prepper 支持链路追踪分析的垂直和水平扩展。你可以调整单个 Data Prepper 实例的大小以满足工作负载的需求并进行垂直扩展。

你可以通过使用核心[对等转发器]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/peer-forwarder/)部署多个 Data Prepper 实例以形成集群来进行水平扩展。这使 Data Prepper 实例能够与集群中的实例通信，并且是水平扩展部署所必需的。

### 扩展建议

使用以下推荐配置来扩展 Data Prepper。我们建议你根据需求修改参数。我们还建议你监控 Data Prepper 主机指标和 OpenSearch 指标，以确保配置按预期工作。

#### Buffer

Data Prepper 处理的追踪请求总数等于 `otel-trace-pipeline` 和 `raw-pipeline` 中 `buffer_size` 值的总和。发送到 OpenSearch 的追踪请求总数等于 `raw-trace-pipeline` 中 `batch_size` 和 `workers` 的乘积。有关 `raw-pipeline` 的更多信息，请参阅[链路追踪分析管道]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/pipelines)。


我们建议在更改 buffer 设置时：
 * `otel-trace-pipeline` 和 `raw-pipeline` 中的 `buffer_size` 值应该相同。
 * `buffer_size` 应该大于或等于 `raw-pipeline` 中的 `workers` * `batch_size`。
 

#### Workers 

`workers` 设置确定 Data Prepper 用于处理来自 buffer 的请求的线程数。我们建议根据 CPU 利用率设置 `workers`。此值可以高于可用处理器的数量，因为 Data Prepper 在将数据发送到 OpenSearch 时使用大量输入/输出时间。

#### Heap

通过设置 `JVM_OPTS` 环境变量来配置 Data Prepper 堆。我们建议将堆值设置为最小值 `4` * `batch_size` * `otel_send_batch_size` * `单个 span 的最大大小`。

如 [OpenTelemetry Collector](#opentelemetry-collector) 部分所述，在 OpenTelemetry Collector 配置中将 `otel_send_batch_size` 设置为 `50`。

#### 本地磁盘

Data Prepper 使用本地磁盘存储服务映射处理所需的元数据，因此我们建议只存储以下关键字段：`traceId`、`spanId`、`parentSpanId`、`spanKind`、`spanName` 和 `serviceName`。`service-map` 插件只存储两个文件，每个文件存储 `window_duration` 秒的数据。例如，测试吞吐量为 `3000 spans/秒` 时，总磁盘使用量为 `4 MB`。

Data Prepper 还使用本地磁盘写入日志。在最新版本的 Data Prepper 中，你可以将日志重定向到你首选的路径。


### AWS CloudFormation 模板和 Kubernetes/Amazon EKS 配置文件

[AWS CloudFormation](https://github.com/opensearch-project/data-prepper/blob/main/deployment-template/ec2/data-prepper-ec2-deployment-cfn.yaml) 模板提供了一种用户友好的机制来配置[追踪调优](#追踪调优)部分中描述的扩展属性。

[Kubernetes 配置文件](https://github.com/opensearch-project/data-prepper/blob/main/examples/dev/k8s/README.md)和 [Amazon EKS 配置文件](https://github.com/opensearch-project/data-prepper/blob/main/deployment-template/eks/README.md)可用于在集群部署中配置这些属性。

### 基准测试

基准测试在具有以下配置的 `r5.xlarge` EC2 实例上执行：
 
 * `buffer_size`：4096
 * `batch_size`：256
 * `workers`：8
 * `Heap`：10 GB
 
此设置能够在 `20` 百分 CPU 利用率下处理 `2100` spans/秒的吞吐量。

## 管道配置

以下部分提供不同类型管道的示例以及如何配置每种类型。

### 示例：链路追踪分析管道

以下示例演示如何构建支持 [OpenSearch Dashboards Observability 插件]({{site.url}}{{site.baseurl}}/observability-plugin/trace/ta-dashboards/)的管道。此管道从 OpenTelemetry Collector 获取数据，并使用另外两个管道作为 sink。这两个独立的管道服务于两个不同的目的，并写入不同的 OpenSearch 索引。第一个管道为 OpenSearch 准备追踪数据，并将 span 文档丰富和摄取到 OpenSearch 中的 span 索引中。第二个管道将追踪聚合为服务映射，并将服务映射文档写入 OpenSearch 中的服务映射索引中。

从 Data Prepper 2.0 版本开始，Data Prepper 不再支持 `otel_traces_raw_prepper` processor。`otel_traces_raw` processor 替换了 `otel_traces_raw_prepper` processor，并支持 Data Prepper 最近的一些数据模型更改。相反，你应该使用 `otel_traces_raw` processor。请参阅以下 YAML 文件示例：

```yml
entry-pipeline:
  delay: "100"
  source:
    otel_traces_source:
      ssl: false
  buffer:
    bounded_blocking:
      buffer_size: 10240
      batch_size: 160
  sink:
    - pipeline:
        name: "raw-trace-pipeline"
    - pipeline:
        name: "service-map-pipeline"
raw-pipeline:
  source:
    pipeline:
      name: "entry-pipeline"
  buffer:
    bounded_blocking:
      buffer_size: 10240
      batch_size: 160
  processor:
    - otel_traces_raw:
  sink:
    - opensearch:
        hosts: ["https://localhost:9200"]
        insecure: true
        username: admin
        password: admin
        index_type: trace-analytics-raw
service-map-pipeline:
  delay: "100"
  source:
    pipeline:
      name: "entry-pipeline"
  buffer:
    bounded_blocking:
      buffer_size: 10240
      batch_size: 160
  processor:
    - service_map_stateful:
  sink:
    - opensearch:
        hosts: ["https://localhost:9200"]
        insecure: true
        username: admin
        password: admin
        index_type: trace-analytics-service-map
```

要保持相似的摄取吞吐量和延迟，请根据客户端请求负载中估计的最大批处理大小来调整 `buffer_size` 和 `batch_size`。{: .tip}

#### 示例：`otel trace`

以下是启用了 SSL 和基本身份验证的示例 `otel-trace-source` .yaml 文件。请注意，你需要修改 `otel-collector-config.yaml` 文件以使用你自己的凭据。

```yaml
source:
  otel_traces_source:
    #record_type: event  # 使用 Data Prepper 1.x 时添加此项。此选项在 2.0 中已移除
    ssl: true
    sslKeyCertChainFile: "/full/path/to/certfile.crt"
    sslKeyFile: "/full/path/to/keyfile.key"
    authentication:
      http_basic:
        username: "my-user"
        password: "my_s3cr3t"
```

#### 示例：pipeline.yaml

以下是 `otel-trace-pipeline` 管道未启用 SSL 和基本身份验证的示例 `pipeline.yaml` 文件：

```yaml
otel-trace-pipeline:
  # workers 是每个管道中处理数据的线程数。
  # 我们建议所有管道使用相同的值。
  # 默认值为 1，根据运行 Data Prepper 的机器设置一个值
  workers: 8 
  # delay（以毫秒为单位）是 worker 线程处理数据的频率。
  # 建议不要更改此配置，因为我们希望 entry-pipeline 尽快处理
  # 默认值为 3_000 毫秒
  delay: "100" 
  source:
    otel_traces_source:
      #record_type: event  # 使用 Data Prepper 1.x 时添加此项。此选项在 2.0 中已移除
      ssl: false # 更改此项以启用传输中的加密
      authentication:
        unauthenticated:
  buffer:
    bounded_blocking:
       # buffer_size 是 data prepper 应保留在内存中的来自 otel-collector 的 ExportTraceRequest 数量。
       # 我们建议所有管道保持相同的 buffer_size。
       # 确保你配置了足够的堆
       # 默认值为 512
       buffer_size: 512
       # 这是每个 worker 线程在 delay 内处理的最大请求数。
       # 默认值为 8。
       # 确保 buffer_size >= workers * batch_size
       batch_size: 8
  sink:
    - pipeline:
        name: "raw-trace-pipeline"
    - pipeline:
        name: "entry-pipeline"
raw-pipeline:
  # 配置与 otel-trace-pipeline 相同
  workers: 8 
  # 我们建议对 raw-pipeline 使用默认值。
  delay: "3000" 
  source:
    pipeline:
      name: "entry-pipeline"
  buffer:
      bounded_blocking:
         # 配置与 entry-pipeline 相同的值
         # 确保你配置了足够的堆
         # 默认值为 512
         buffer_size: 512
         # raw processor 对 OpenSearch sink 进行批量请求，因此将 batch_size 配置得更高。
         # 如果你使用推荐的 otel-collector 设置，每个 ExportTraceRequest 最多可包含 50 个 span。https://github.com/opensearch-project/data-prepper/tree/v0.7.x/deployment/aws
         # batch_size 为 64 时，每个 worker 线程可处理多达 3200 个 span（64 * 50）
         batch_size: 64
  processor:
    - otel_traces_raw:
    - otel_traces_group:
        hosts: [ "https://localhost:9200" ]
        # 更改为你的凭据
        username: "admin"
        password: "admin"
        # 如果你正在访问带有自签名证书的 OpenSearch 集群，请添加证书文件
        #cert: /path/to/cert
        # 如果你正在连接到没有细粒度访问控制的 Amazon OpenSearch Service 域，
        # 请启用这些设置。注释掉上面的用户名和密码。
        #aws_sigv4: true
        #aws_region: us-east-1
  sink:
    - opensearch:
        hosts: [ "https://localhost:9200" ]
        index_type: trace-analytics-raw
        # 更改为你的凭据
        username: "admin"
        password: "admin"
        # 如果你正在访问带有自签名证书的 OpenSearch 集群，请添加证书文件
        #cert: /path/to/cert
        # 如果你正在连接到没有细粒度访问控制的 Amazon OpenSearch Service 域，
        # 请启用这些设置。注释掉上面的用户名和密码。
        #aws_sigv4: true
        #aws_region: us-east-1
service-map-pipeline:
  workers: 8
  delay: "100"
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - service_map_stateful:
        # window duration 是 data prepper 存储最新追踪数据以评估服务映射关系的最大时间长度。
        # 默认值为 3 分钟，这意味着我们可以检测过去 3 分钟报告的 span 之间的服务关系。
        # 如果你的应用程序延迟较高，请设置更高的值。
        window_duration: 180 
  buffer:
      bounded_blocking:
         # buffer_size 是 data prepper 应保留在内存中的来自 otel-collector 的 ExportTraceRequest 数量。
         # 我们建议所有管道保持相同的 buffer_size。
         # 确保你配置了足够的堆
         # 默认值为 512
         buffer_size: 512
         # 这是每个 worker 线程在 delay 内处理的最大请求数。
         # 默认值为 8。
         # 确保 buffer_size >= workers * batch_size
         batch_size: 8
  sink:
    - opensearch:
        hosts: [ "https://localhost:9200" ]
        index_type: trace-analytics-service-map
        # 更改为你的凭据
        username: "admin"
        password: "admin"
        # 如果你正在访问带有自签名证书的 OpenSearch 集群，请添加证书文件
        #cert: /path/to/cert
        # 如果你正在连接到没有细粒度访问控制的 Amazon OpenSearch Service 域，
        # 请启用这些设置。注释掉上面的用户名和密码。
        #aws_sigv4: true
        #aws_region: us-east-1
```

你需要为 OpenSearch 集群修改上述配置，以使配置与你的环境匹配。请注意，它有两个需要修改的 `opensearch` sink。
{: .note}

你必须进行以下更改：
* `hosts` – 设置为你的主机。
* `username` – 提供你的 OpenSearch 用户名。
* `password` – 提供你的 OpenSearch 密码。
* `aws_sigv4` – 如果你使用带有 AWS 签名的 Amazon OpenSearch Service，请将此值设置为 `true`。它将使用默认 AWS 凭据提供程序签署请求。
* `aws_region` – 如果你使用带有 AWS 签名的 Amazon OpenSearch Service，请将此值设置为你的 AWS 区域。

有关 OpenSearch sink 的其他可用配置，请参阅 [Data Prepper OpenSearch sink]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/)。

## OpenTelemetry Collector

你需要在服务环境中运行 OpenTelemetry Collector。按照[入门](https://opentelemetry.io/docs/collector/getting-started/#getting-started)安装 OpenTelemetry collector。确保使用为 Data Prepper 实例配置的导出器配置 collector。以下示例 `otel-collector-config.yaml` 文件从各种检测接收数据并将其导出到 Data Prepper。

### 示例 otel-collector-config.yaml 文件

以下是示例 `otel-collector-config.yaml` 文件：

```
receivers:
  jaeger:
    protocols:
      grpc:
  otlp:
    protocols:
      grpc:
  zipkin:

processors:
  batch/traces:
    timeout: 1s
    send_batch_size: 50

exporters:
  otlp/data-prepper:
    endpoint: localhost:21890
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [jaeger, otlp, zipkin]
      processors: [batch/traces]
      exporters: [otlp/data-prepper]
```

在服务环境中运行 OpenTelemetry 后，你必须配置应用程序以使用 OpenTelemetry Collector。OpenTelemetry Collector 通常与应用程序一起运行。

## 后续步骤和更多信息

[OpenSearch Dashboards Observability 插件]({{site.url}}{{site.baseurl}}/observability-plugin/trace/ta-dashboards/)文档提供了有关配置 OpenSearch 以在 OpenSearch Dashboards 中查看链路追踪分析的更多信息。

有关如何调优和扩展 Data Prepper 以进行链路追踪分析的更多信息，请参阅[追踪调优](#追踪调优)。

## 迁移到 Data Prepper 2.0

从 Data Prepper 1.4 版本开始，追踪处理使用 Data Prepper 的事件模型。这允许管道作者配置其他 processor 来修改 span 或追踪。为了提供迁移路径，Data Prepper 1.4 版本引入了以下更改：

* `otel_traces_source` 有一个可选的 `record_type` 参数，可以设置为 `event`。配置后，它将输出事件对象。
* `otel_traces_raw` 替换 `otel_traces_raw_prepper` 用于基于事件的 span。
* `otel_traces_group` 替换 `otel_traces_group_prepper` 用于基于事件的 span。

在 Data Prepper 2.0 版本中，`otel_traces_source` 将只输出事件。Data Prepper 2.0 版本还完全移除了 `otel_traces_raw_prepper` 和 `otel_traces_group_prepper`。要迁移到 Data Prepper 2.0 版本，你可以使用事件模型配置追踪管道。
