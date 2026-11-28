---
layout: default
title: 管道
has_children: true
nav_order: 10
redirect_from:
  - /data-prepper/pipelines/
  - /clients/data-prepper/pipelines/
---

# 管道

以下图片说明了管道的工作原理。

<img src="{{site.url}}{{site.baseurl}}/images/data-prepper-pipeline.png" alt="Data Prepper pipeline">{: .img-fluid}

要使用 Data Prepper，你需要在配置 YAML 文件中定义管道。每个管道是 source、buffer、零个或多个 processor 以及一个或多个 sink 的组合。例如：

```yml
simple-sample-pipeline:
  workers: 2 # worker 数量
  delay: 5000 # 以毫秒为单位，worker 在读取尝试之间等待的时间
  source:
    random:
  buffer:
    bounded_blocking:
      buffer_size: 1024 # buffer 接受的最大记录数
      batch_size: 256 # 每次读取后 buffer 排出的最大记录数
  processor:
    - string_converter:
        upper_case: true
  sink:
    - stdout:
```

- Source 定义数据的来源。在这种情况下，source 是一个随机 UUID 生成器（`random`）。

- Buffer 在数据通过管道时存储数据。

  默认情况下，Data Prepper 使用其唯一的 buffer，即 `bounded_blocking` buffer，因此除非你开发了自定义 buffer 或需要调整 buffer 设置，否则可以省略此部分。

- Processor 对数据执行某些操作：过滤、转换、丰富等。

  你可以有多个 processor，它们从上到下按顺序运行，而不是并行运行。`string_converter` processor 通过将字符串转换为大写来转换字符串。

- Sink 定义数据的去向。在这种情况下，sink 是 stdout。

从 Data Prepper 2.0 开始，你可以在多个配置 YAML 文件中定义管道，其中每个文件包含一个或多个管道的配置。这使你可以更自由地组织和链接复杂的管道配置。要让 Data Prepper 正确加载你的管道配置，请将配置 YAML 文件放在应用程序主目录下的 `pipelines` 文件夹中（例如 `/usr/share/data-prepper`）。
{: .note }

## 端到端确认

Data Prepper 通过端到端（E2E）确认来确保从 source 写入并传递到 sink 的数据的持久性和可靠性。E2E 确认从 source 开始，它监控管道内设置的一批事件，并在这些事件成功推送到 sink 时等待肯定确认。当管道包含多个 sink（包括设置为其他 Data Prepper 管道的 sink）时，E2E 确认在事件被管道链中的最终 sink 接收时发送。

或者，当事件因任何原因无法传递到 sink 时，source 会发送否定确认。

当管道的任何组件失败且无法发送事件时，source 不会收到确认。在失败的情况下，管道的 source 会超时。这使你能够采取任何必要的措施来解决 source 故障，包括重新运行管道或记录故障。


## 条件路由

管道还支持**条件路由**，允许你根据特定条件将事件路由到不同的 sink。要向管道添加条件路由，请在 `route` 组件下指定命名路由列表，并在 sink 的 `routes` 属性下添加特定路由。任何具有 `routes` 属性的 sink 只会接受与至少一个路由条件匹配的事件。

在以下示例中，`application-logs` 是一个命名路由，条件设置为 `/log_type == "application"`。该路由使用 [Data Prepper 表达式](https://github.com/opensearch-project/data-prepper/tree/main/examples)来定义条件。Data Prepper 仅将满足条件的事件路由到第一个 OpenSearch sink。默认情况下，Data Prepper 将所有事件路由到未定义路由的 sink。在示例中，所有事件都路由到第三个 OpenSearch sink。

```yml
conditional-routing-sample-pipeline:
  source:
    http:
  processor:
  route:
    - application-logs: '/log_type == "application"'
    - http-logs: '/log_type == "apache"'
  sink:
    - opensearch:
        hosts: [ "https://opensearch:9200" ]
        index: application_logs
        routes: [application-logs]
    - opensearch:
        hosts: [ "https://opensearch:9200" ]
        index: http_logs
        routes: [http-logs]
    - opensearch:
        hosts: [ "https://opensearch:9200" ]
        index: all_logs
```


## 示例

本节提供一些管道示例，你可以用它们开始创建自己的管道。有关更多管道配置，请从以下每个组件的选项中选择：

- [Buffers]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/buffers/buffers/)
- [Processors]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/processors/)
- [Sinks]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/sinks/)
- [Sources]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/sources/)

Data Prepper 仓库有几个[示例应用程序](https://github.com/opensearch-project/data-prepper/tree/main/examples)可以帮助你入门。

### 日志摄取管道

以下示例 `pipeline.yaml` 文件为 `http-source` 启用了 SSL 和基本身份验证，演示如何使用 HTTP Source 和 Grok Prepper 插件来处理非结构化日志数据：


```yaml
log-pipeline:
  source:
    http:
      ssl_certificate_file: "/full/path/to/certfile.crt"
      ssl_key_file: "/full/path/to/keyfile.key"
      authentication:
        http_basic:
          username: "myuser"
          password: "mys3cret"
  processor:
    - grok:
        match:
          # 这将匹配具有"log"键的日志与 COMMONAPACHELOG 模式（例如：{ "log": "actual apache log..." }）
          # 你应该更改此设置以匹配你的日志格式。请参阅 grok 文档以开始。
          log: [ "%{COMMONAPACHELOG}" ]
  sink:
    - opensearch:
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
        # 由于我们正在对 Apache 日志进行 Grok 匹配，因此将它们发送到名为 apache_logs 的 OpenSearch 索引是有意义的。
        # 你应该更改此设置以与你的 OpenSearch 索引设置方式相对应。
        index: apache_logs
```

此示例使用弱安全性。我们强烈建议在生产环境中保护所有打开外部端口的插件。
{: .note}

### 链路追踪分析管道

以下示例演示如何构建支持[链路追踪分析 OpenSearch Dashboards 插件]({{site.url}}{{site.baseurl}}/observability-plugin/trace/ta-dashboards/)的管道。此管道从 OpenTelemetry Collector 获取数据，并使用另外两个管道作为 sink。这两个独立的管道为仪表板插件索引追踪和服务映射文档。

从 Data Prepper 2.0 开始，由于 Data Prepper 内部数据模型的演变，Data Prepper 不再支持 `otel_trace_raw_prepper` processor。
用户应该改用 `otel_trace_raw`。

```yml
entry-pipeline:
  delay: "100"
  source:
    otel_trace_source:
      ssl: false
  buffer:
    bounded_blocking:
      buffer_size: 10240
      batch_size: 160
  sink:
    - pipeline:
        name: "raw-pipeline"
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
    - otel_trace_raw:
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

要保持相似的摄取吞吐量和延迟，请根据客户端请求负载中估计的最大批处理大小来调整 `buffer_size` 和 `batch_size`。
{: .tip}

### 指标管道

Data Prepper 支持使用 OTel 进行指标摄取。它目前支持以下指标类型：

* Gauge
* Sum
* Summary
* Histogram

不支持其他类型。Data Prepper 会丢弃所有其他类型，包括 Exponential Histogram 和 Summary。此外，Data Prepper 不支持 Scope instrumentation。

要设置指标管道：

```yml
metrics-pipeline:
  source:
    otel_metrics_source:
  processor:
    - otel_metrics_raw_processor:
  sink:
    - opensearch:
      hosts: ["https://localhost:9200"]
      username: admin
      password: admin
```

### S3 日志摄取管道

以下示例演示如何使用 S3Source 和 Grok Processor 插件来处理来自 [Amazon Simple Storage Service](https://aws.amazon.com/s3/)（Amazon S3）的非结构化日志数据。此示例使用应用程序负载均衡器日志。当应用程序负载均衡器将日志写入 S3 时，S3 在 Amazon SQS 中创建通知。Data Prepper 监控这些通知并读取 S3 对象以获取日志数据并进行处理。

```yml
log-pipeline:
  source:
    s3:
      notification_type: "sqs"
      compression: "gzip"
      codec:
        newline:
      sqs:
        queue_url: "https://sqs.us-east-1.amazonaws.com/12345678910/ApplicationLoadBalancer"
      aws:
        region: "us-east-1"
        sts_role_arn: "arn:aws:iam::12345678910:role/Data-Prepper"

  processor:
    - grok:
        match:
          message: ["%{DATA:type} %{TIMESTAMP_ISO8601:time} %{DATA:elb} %{DATA:client} %{DATA:target} %{BASE10NUM:request_processing_time} %{DATA:target_processing_time} %{BASE10NUM:response_processing_time} %{BASE10NUM:elb_status_code} %{DATA:target_status_code} %{BASE10NUM:received_bytes} %{BASE10NUM:sent_bytes} \"%{DATA:request}\" \"%{DATA:user_agent}\" %{DATA:ssl_cipher} %{DATA:ssl_protocol} %{DATA:target_group_arn} \"%{DATA:trace_id}\" \"%{DATA:domain_name}\" \"%{DATA:chosen_cert_arn}\" %{DATA:matched_rule_priority} %{TIMESTAMP_ISO8601:request_creation_time} \"%{DATA:actions_executed}\" \"%{DATA:redirect_url}\" \"%{DATA:error_reason}\" \"%{DATA:target_list}\" \"%{DATA:target_status_code_list}\" \"%{DATA:classification}\" \"%{DATA:classification_reason}"]
    - grok:
        match:
          request: ["(%{NOTSPACE:http_method})? (%{NOTSPACE:http_uri})? (%{NOTSPACE:http_version})?"]
    - grok:
        match:
          http_uri: ["(%{WORD:protocol})?(://)?(%{IPORHOST:domain})?(:)?(%{INT:http_port})?(%{GREEDYDATA:request_uri})?"]
    - date:
        from_time_received: true
        destination: "@timestamp"


  sink:
    - opensearch:
        hosts: [ "https://localhost:9200" ]
        username: "admin"
        password: "admin"
        index: alb_logs
```

## 从 Logstash 迁移

Data Prepper 支持一组有限插件的 Logstash 配置文件。只需使用 logstash 配置来运行 Data Prepper。

```bash
docker run --name data-prepper \
    -v /full/path/to/logstash.conf:/usr/share/data-prepper/pipelines/pipelines.conf \
    opensearchproject/opensearch-data-prepper:latest
```

此功能受 Data Prepper 功能对等性的限制。截至 Data Prepper 1.2 版本，支持 Logstash 配置中的以下插件：

- HTTP Input 插件
- Grok Filter 插件
- Elasticsearch Output 插件
- Amazon Elasticsearch Output 插件

## 配置 Data Prepper 服务器

Data Prepper 本身提供管理 HTTP 端点，如 `/list` 用于列出管道和 `/metrics/prometheus` 用于提供 Prometheus 兼容的指标数据。这些端点所在的端口具有 TLS 配置，并由单独的 YAML 文件指定。默认情况下，这些端点由 Data Prepper docker 镜像保护。我们强烈建议为生产环境提供你自己的配置文件。以下是 `data-prepper-config.yaml` 的示例：

```yml
ssl: true
keyStoreFilePath: "/usr/share/data-prepper/keystore.jks"
keyStorePassword: "password"
privateKeyPassword: "other_password"
serverPort: 1234
```

要配置 Data Prepper 服务器，请使用附加的 yaml 文件运行 Data Prepper。

```bash
docker run --name data-prepper \
    -v /full/path/to/my-pipelines.yaml:/usr/share/data-prepper/pipelines/my-pipelines.yaml \
    -v /full/path/to/data-prepper-config.yaml:/usr/share/data-prepper/data-prepper-config.yaml \
    opensearchproject/data-prepper:latest
```

## 配置对等转发器

Data Prepper 提供 HTTP 服务，用于在 Data Prepper 节点之间转发事件以进行聚合。这是在集群部署中操作 Data Prepper 所必需的。目前，`aggregate`、`service_map_stateful` 和 `otel_trace_raw` processor 支持对等转发。对等转发器根据 processor 提供的标识键对事件进行分组。对于 `service_map_stateful` 和 `otel_trace_raw`，默认是 `traceId`，不能配置。对于 `aggregate` processor，可以使用 `identification_keys` 选项进行配置。

对等转发器通过三个选项之一支持对等发现：静态列表、DNS 记录查找或 AWS Cloud Map。可以使用 `discovery_mode` 选项配置对等发现。对等转发器还支持 SSL 进行验证和加密，以及 mTLS 在对等转发服务中进行相互身份验证。

要配置对等转发器，请将配置选项添加到[配置 Data Prepper 服务器](#配置-data-prepper-服务器)部分中提到的 `data-prepper-config.yaml`：

```yml
peer_forwarder:
  discovery_mode: dns
  domain_name: "data-prepper-cluster.my-domain.net"
  ssl: true
  ssl_certificate_file: "<cert-file-path>"
  ssl_key_file: "<private-key-file-path>"
  authentication:
    mutual_tls:
```


## 管道配置

从 Data Prepper 2.5 开始，当所有管道在单个管道配置 YAML 文件中定义时，共享管道组件可以在保留的 `pipeline_configurations` 部分下配置。
共享管道配置可以包含[扩展插件]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/configuring-data-prepper/#extension-plugins)中的某些组件，如以下示例所示，该示例引用 `opensearch` sink 的密钥配置：

```json
pipeline_configurations:
  aws:
    secrets:
      credential-secret-config:
        secret_id: <YOUR_SECRET_ID>
        region: <YOUR_REGION>
        sts_role_arn: <YOUR_STS_ROLE_ARN>
simple-sample-pipeline:
  ...
  sink:
    - opensearch:
        hosts: [ {% raw %}"${{aws_secrets:host-secret-config}}"{% endraw %} ]
        username: {% raw %}"${{aws_secrets:credential-secret-config:username}}"{% endraw %}
        password: {% raw %}"${{aws_secrets:credential-secret-config:password}}"{% endraw %}
        index: "test-migration"
```

当同一组件同时在 `pipelines.yaml` 和 `data-prepper-config.yaml` 中定义时，`pipelines.yaml` 中的定义将覆盖 `data-prepper-config.yaml` 中的对应项。有关共享管道组件的更多信息，请参阅 [AWS secrets 扩展插件]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/configuring-data-prepper/#aws-secrets-extension-plugin)获取详细信息。
