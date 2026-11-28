---
layout: default
title: 从 Logstash 迁移
nav_order: 25
redirect_from: 
  - /data-prepper/configure-logstash-data-prepper/
---

# 从 Logstash 迁移

你可以使用 Logstash 配置运行 Data Prepper。

如[Data Prepper 快速入门]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/)中所述，你需要使用 `pipelines.yaml` 文件配置 Data Prepper 管道。

或者，如果你有 Logstash 配置 `logstash.conf`，你可以用它来配置 Data Prepper，而不是 `pipelines.yaml`。

## 支持的插件

从 Data Prepper 1.2 版本开始，支持 Logstash 配置中的以下插件：
* HTTP Input 插件
* Grok Filter 插件
* Elasticsearch Output 插件
* Amazon Elasticsearch Output 插件

## 限制
* 除了支持的插件外，Logstash 配置中的所有其他插件都会抛出 `Exception` 并无法运行。
* 从 Data Prepper 1.2 版本开始，不支持 Logstash 配置中的条件语句。

## 使用 Logstash 配置运行 Data Prepper

1. 要安装 Data Prepper 的 Docker 镜像，请参阅 [Data Prepper 快速入门]({{site.url}}{{site.baseurl}}/data-prepper/getting-started#1-installing-data-prepper)中的"安装 Data Prepper"。

2. 通过提供你的 `logstash.conf` 配置来运行步骤 1 中安装的 Docker 镜像。

```
docker run --name data-prepper -p 4900:4900 -v ${PWD}/logstash.conf:/usr/share/data-prepper/pipelines.conf opensearchproject/data-prepper:latest pipelines.conf
```

`logstash.conf` 文件通过将 Logstash 配置中的插件和属性映射到 Data Prepper 中相应的插件和属性来转换为 `logstash.yaml`。
你可以在存储 `logstash.conf` 的同一目录中找到转换后的 `logstash.yaml` 文件。


终端中的以下输出表明 Data Prepper 正在正确运行：

```
INFO  org.opensearch.dataprepper.pipeline.ProcessWorker - log-pipeline Worker: No records received from buffer
```
