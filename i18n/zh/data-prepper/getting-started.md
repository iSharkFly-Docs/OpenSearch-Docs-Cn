---
layout: default
title: 快速入门
nav_order: 5
redirect_from:
  - /clients/data-prepper/get-started/
---

# Data Prepper 快速入门

Data Prepper 是一个独立组件，而非 OpenSearch 插件，它将数据转换为可供 OpenSearch 使用的格式。它不包含在一体化 OpenSearch 安装包中。

如果你正在从 Open Distro Data Prepper 迁移，请参阅[从 Open Distro 迁移]({{site.url}}{{site.baseurl}}/data-prepper/migrate-open-distro/)。
{: .note}

## 1. 安装 Data Prepper

有两种安装 Data Prepper 的方式：你可以运行 Docker 镜像或从源代码构建。

使用 Data Prepper 的最简单方式是运行 Docker 镜像。如果你有可用的 [Docker](https://www.docker.com)，我们建议你使用此方法。运行以下命令：

```
docker pull opensearchproject/data-prepper:latest
```
{% include copy.html %}

如果你有需要从源代码构建的特殊要求，或者你想贡献代码，请参阅[开发者指南](https://github.com/opensearch-project/data-prepper/blob/main/docs/developer_guide.md)。

## 2. 配置 Data Prepper

运行 Data Prepper 实例需要两个配置文件。你也可以选择配置 Log4j 2 配置文件。有关更多信息，请参阅[配置 Log4j]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/configuring-log4j/)。以下列表描述了每个配置文件的用途：

* `pipelines.yaml`：此文件描述要运行的数据管道，包括 source、processor 和 sink。
* `data-prepper-config.yaml`：此文件包含 Data Prepper 服务器设置，允许你与公开的 Data Prepper 服务器 API 进行交互。
* `log4j2-rolling.properties`（可选）：此文件包含 Log4j 2 配置选项，可以是 JSON、YAML、XML 或 .properties 文件类型。

对于 2.0 之前的 Data Prepper 版本，`.jar` 文件期望管道配置文件路径后跟服务器配置文件路径。请参阅以下配置路径示例：

```
java -jar data-prepper-core-$VERSION.jar pipelines.yaml data-prepper-config.yaml
```

你可以选择在命令中添加 `"-Dlog4j.configurationFile=config/log4j2.properties"` 以传递自定义 Log4j 2 配置文件。如果你不提供属性文件，Data Prepper 将默认使用 `shared-config` 目录中的 `log4j2.properties` 文件。


从 Data Prepper 2.0 开始，你可以使用以下 `data-prepper` 脚本启动 Data Prepper，无需任何额外的命令行参数：

```
bin/data-prepper
```

配置文件从应用程序主目录中的特定子目录读取：
1. `pipelines/`：用于管道配置。管道配置可以写在一个或多个 YAML 文件中。
2. `config/data-prepper-config.yaml`：用于 Data Prepper 服务器配置。

你可以提供自己的管道配置文件路径，后跟服务器配置文件路径。但是，此方法在未来版本中将不再支持。请参阅以下示例：
```
bin/data-prepper pipelines.yaml data-prepper-config.yaml
```

Log4j 2 配置文件从应用程序主目录中的 `config/log4j2.properties` 文件读取。

要配置 Data Prepper，请参阅以下各用例的信息：

* [链路追踪分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/trace-analytics/)：了解如何收集追踪数据并自定义摄取和转换该数据的管道。
* [日志分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/log-analytics/)：了解如何为日志可观测性设置 Data Prepper。

## 3. 定义管道

使用以下配置创建名为 `pipelines.yaml` 的 Data Prepper 管道文件：

```yml
simple-sample-pipeline:
  workers: 2
  delay: "5000"
  source:
    random:
  sink:
    - stdout:
```
{% include copy.html %}

## 4. 运行 Data Prepper

使用你的管道配置 YAML 运行以下命令。

```bash
docker run --name data-prepper \
    -v /${PWD}/pipelines.yaml:/usr/share/data-prepper/pipelines/pipelines.yaml \
    opensearchproject/data-prepper:latest
    
```
{% include copy.html %}

上面的示例管道配置演示了一个简单的管道，其中 source（`random`）将数据发送到 sink（`stdout`）。有关更高级管道配置的示例，请参阅[管道]({{site.url}}{{site.baseurl}}/clients/data-prepper/pipelines/)。

启动 Data Prepper 后，你应该会看到日志输出，几秒钟后会出现一些 UUID：

```yml
2021-09-30T20:19:44,147 [main] INFO  com.amazon.dataprepper.pipeline.server.DataPrepperServer - Data Prepper server running at :4900
2021-09-30T20:19:44,681 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:45,183 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:45,687 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:46,191 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:46,694 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:47,200 [random-source-pool-0] INFO  com.amazon.dataprepper.plugins.source.RandomStringSource - Writing to buffer
2021-09-30T20:19:49,181 [simple-test-pipeline-processor-worker-1-thread-1] INFO  com.amazon.dataprepper.pipeline.ProcessWorker -  simple-test-pipeline Worker: Processing 6 records from buffer
07dc0d37-da2c-447e-a8df-64792095fb72
5ac9b10a-1d21-4306-851a-6fb12f797010
99040c79-e97b-4f1d-a70b-409286f2a671
5319a842-c028-4c17-a613-3ef101bd2bdd
e51e700e-5cab-4f6d-879a-1c3235a77d18
b4ed2d7e-cf9c-4e9d-967c-b18e8af35c90
```
本页的其余部分提供了从 Docker 镜像运行 Data Prepper 的示例。如果你是从源代码构建的，请参阅[开发者指南](https://github.com/opensearch-project/data-prepper/blob/main/docs/developer_guide.md)以获取更多信息。

无论你如何配置管道，运行 Data Prepper 的方式都是相同的。你运行 Docker 镜像并修改 `pipelines.yaml` 和 `data-prepper-config.yaml` 文件。

对于 Data Prepper 2.0 或更高版本，使用此命令：

```
docker run --name data-prepper -p 4900:4900 -v ${PWD}/pipelines.yaml:/usr/share/data-prepper/pipelines/pipelines.yaml -v ${PWD}/data-prepper-config.yaml:/usr/share/data-prepper/config/data-prepper-config.yaml opensearchproject/data-prepper:latest
```
{% include copy.html %}

对于 2.0 之前的 Data Prepper 版本，使用此命令：

```
docker run --name data-prepper -p 4900:4900 -v ${PWD}/pipelines.yaml:/usr/share/data-prepper/pipelines.yaml -v ${PWD}/data-prepper-config.yaml:/usr/share/data-prepper/data-prepper-config.yaml opensearchproject/data-prepper:1.x
```
{% include copy.html %}

Data Prepper 运行后，它会处理数据直到关闭。完成后，使用以下命令关闭它：

```
POST /shutdown
```
{% include copy-curl.html %}

### 其他配置

对于 Data Prepper 2.0 或更高版本，Log4j 2 配置文件从应用程序主目录中的 `config/log4j2.properties` 读取。默认情况下，它使用 *shared-config* 目录中的 `log4j2-rolling.properties`。

对于 Data Prepper 1.5 或更早版本，如果你想传递自定义 log4j2 属性文件，可以选择在命令中添加 `"-Dlog4j.configurationFile=config/log4j2.properties"`。如果未提供属性文件，Data Prepper 将默认使用 *shared-config* 目录中的 log4j2.properties 文件。

## 后续步骤

链路追踪分析是 Data Prepper 的重要用例。如果你尚未配置它，请参阅[链路追踪分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/trace-analytics/)。

日志摄取也是 Data Prepper 的重要用例。要了解更多信息，请参阅[日志分析]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/log-analytics/)。

要了解如何使用 Logstash 配置运行 Data Prepper，请参阅[从 Logstash 迁移]({{site.url}}{{site.baseurl}}/data-prepper/migrating-from-logstash-data-prepper/)。

有关如何监控 Data Prepper 的信息，请参阅[监控]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/monitoring/)。

## 更多示例

有关 Data Prepper 的更多示例，请参阅 Data Prepper 仓库中的 [examples](https://github.com/opensearch-project/data-prepper/tree/main/examples/)。
