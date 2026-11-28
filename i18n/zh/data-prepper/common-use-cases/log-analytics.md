---
layout: default
title: 日志分析
parent: 常见用例
nav_order: 30
---

# 日志分析

Data Prepper 是一个可扩展、可配置且可伸缩的解决方案，用于将日志摄取到 OpenSearch 和 Amazon OpenSearch Service。Data Prepper 支持通过 [HTTP Source](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/http-source/README.md) 从 [Fluent Bit](https://fluentbit.io/) 接收日志，并在通过 [OpenSearch sink](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/opensearch/README.md) 将日志摄取到 OpenSearch 之前使用 [Grok Processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/grok-processor/README.md) 处理这些日志。

以下图片显示了使用 Fluent Bit、Data Prepper 和 OpenSearch 进行日志分析所使用的所有组件。

![Log analytics component]({{site.url}}{{site.baseurl}}/images/data-prepper/log-analytics/log-analytics-components.jpg)

在应用程序环境中，运行 Fluent Bit。Fluent Bit 可以通过 Kubernetes、Docker 或 Amazon Elastic Container Service (Amazon ECS) 进行容器化。你也可以在 Amazon Elastic Compute Cloud (Amazon EC2) 上将 Fluent Bit 作为代理运行。配置 [Fluent Bit http output 插件](https://docs.fluentbit.io/manual/pipeline/outputs/http)以将日志数据导出到 Data Prepper。然后将 Data Prepper 部署为中间组件，并配置它将丰富的日志数据发送到你的 OpenSearch 集群。从那里，使用 OpenSearch Dashboards 进行更深入的可视化和分析。

## 日志分析管道

Data Prepper 中的日志分析管道是高度可定制的。以下图片显示了一个简单的管道。

![Log analytics component]({{site.url}}{{site.baseurl}}/images/data-prepper/log-analytics/log-ingestion-pipeline.jpg)

### HTTP source

[HTTP Source](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/http-source/README.md) 接受来自 Fluent Bit 的日志数据。此 source 以 JSON 数组格式接受日志数据，并支持 TLS/HTTPS 形式的行业标准加密和 HTTP 基本身份验证。

### Processor

Data Prepper 1.2 及以上版本附带 [Grok Processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/grok-processor/README.md)。Grok Processor 是一个非常有价值的工具，用于结构化和从日志中提取重要字段，使它们更易于查询。

Grok Processor 附带各种[默认模式](https://github.com/thekrakken/java-grok/blob/master/src/main/resources/patterns/patterns)，可以匹配常见的日志格式，如 Apache 日志或 syslog，但它可以轻松接受任何适合你特定日志格式的自定义模式。

有关 Grok 功能的更多信息，请参阅文档。

### Sink

有一个通用的 sink 将数据写入 OpenSearch 作为目标。[OpenSearch sink](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/opensearch/README.md) 具有与 OpenSearch 集群相关的配置选项，如端点、SSL/用户名、索引名称、索引模板和索引状态管理。

## 管道配置

以下部分讨论管道配置。

### 启用 SSL 和基本身份验证的示例管道

此示例管道配置为 `http-source` 启用了 SSL 和基本身份验证：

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
        # 由于我们正在对 Apache 日志进行 grok 匹配，因此将它们发送到名为 apache_logs 的 OpenSearch 索引是有意义的。
        # 你应该更改此设置以与你的 OpenSearch 索引设置方式相对应。
        index: apache_logs
```

此管道配置是 Apache 日志摄取的示例。别忘了你可以轻松配置 Grok Processor 以处理你自己的自定义日志。你需要为 OpenSearch 集群修改配置。

以下是你需要进行的主要更改：

* `hosts` – 设置为你的主机。
* `index` – 更改为你想要发送日志的 OpenSearch 索引。
* `username` – 提供你的 OpenSearch 用户名。
* `password` – 提供你的 OpenSearch 密码。
* `aws_sigv4` – 如果你使用带有 AWS 签名的 Amazon OpenSearch Service，请将其设置为 true。它将使用默认 AWS 凭据提供程序签署请求。
* `aws_region` – 如果你使用带有 AWS 签名的 Amazon OpenSearch Service，请将此值设置为集群所在的 AWS 区域。

## Fluent Bit

你需要在服务环境中运行 Fluent Bit。有关安装说明，请参阅 [Fluent Bit 入门](https://docs.fluentbit.io/manual/installation/getting-started-with-fluent-bit)。确保你可以配置 [Fluent Bit http output 插件](https://docs.fluentbit.io/manual/pipeline/outputs/http)到你的 Data Prepper HTTP source。以下是一个示例 `fluent-bit.conf`，它跟踪名为 `test.log` 的日志文件并将其转发到本地运行的 Data Prepper HTTP source，该 source 默认在端口 2021 上运行。

请注意，你应该根据 Fluent Bit 和 Data Prepper 的运行方式和位置调整文件 `path`、output `Host` 和 `Port`。

### 示例：未启用 SSL 和基本身份验证的 Fluent Bit 文件

以下是 HTTP source 上未启用 SSL 和基本身份验证的示例 `fluent-bit.conf` 文件：

```
[INPUT]
  name                  tail
  refresh_interval      5
  path                  test.log
  read_from_head        true

[OUTPUT]
  Name http
  Match *
  Host localhost
  Port 2021
  URI /log/ingest
  Format json
```

如果你的 HTTP source 启用了 SSL 和基本身份验证，你需要将 `http_User`、`http_Passwd`、`tls.crt_file` 和 `tls.key_file` 的详细信息添加到 `fluent-bit.conf` 文件中，如以下示例所示。

### 示例：启用 SSL 和基本身份验证的 Fluent Bit 文件

以下是 HTTP source 上启用 SSL 和基本身份验证的示例 `fluent-bit.conf` 文件：

```
[INPUT]
  name                  tail
  refresh_interval      5
  path                  test.log
  read_from_head        true

[OUTPUT]
  Name http
  Match *
  Host localhost
  http_User myuser
  http_Passwd mys3cret
  tls On
  tls.crt_file /full/path/to/certfile.crt
  tls.key_file /full/path/to/keyfile.key
  Port 2021
  URI /log/ingest
  Format json
```

# 后续步骤

有关通过 Docker 运行的 `FluentBit -> Data Prepper -> OpenSearch` 的 Apache 日志摄取的具体示例，请参阅 [Data Prepper Log Ingestion Demo Guide](https://github.com/opensearch-project/data-prepper/blob/main/examples/log-ingestion/README.md)。

未来，Data Prepper 将提供更多的 source 和 processor，使更复杂的日志分析管道成为可能。查看 [Data Prepper Project Roadmap](https://github.com/opensearch-project/data-prepper/projects/1) 了解即将推出的内容。

如果有特定的 source、processor 或 sink 你希望在日志分析工作流程中使用但目前不在路线图上，请通过创建 GitHub issue 引起我们的注意。此外，如果你有兴趣为 Data Prepper 做贡献，请参阅我们的[贡献指南](https://github.com/opensearch-project/data-prepper/blob/main/CONTRIBUTING.md)以及我们的[开发者指南](https://github.com/opensearch-project/data-prepper/blob/main/docs/developer_guide.md)和[插件开发指南](https://github.com/opensearch-project/data-prepper/blob/main/docs/plugin_development.md)。
