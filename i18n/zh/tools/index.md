---
layout: default
title: 工具
nav_order: 50
has_children: false
nav_exclude: true
permalink: /tools/
redirect_from:
  - /clients/agents-and-ingestion-tools/index/
  - /tools/index/
---

# OpenSearch 工具

本节提供 OpenSearch 支持的工具文档，包括：

- [代理和数据摄取工具](#代理和数据摄取工具)
- [OpenSearch CLI](#opensearch-cli)
- [OpenSearch Kubernetes 操作器](#opensearch-kubernetes-操作器)
- [OpenSearch 升级、迁移和比较工具](#opensearch-升级迁移和比较工具)

有关 Data Prepper 的信息，这是一个服务端数据收集器，用于过滤、丰富、转换、规范化和聚合数据以供下游分析和可视化使用，请参阅 [Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/index/)。

## 代理和数据摄取工具

历史上，许多流行的代理和数据摄取工具都与 Elasticsearch OSS 配合使用，例如 Beats、Logstash、Fluentd、FluentBit 和 OpenTelemetry。OpenSearch 旨在继续支持广泛的代理和数据摄取工具，但并非所有工具都经过测试或明确添加了 OpenSearch 兼容性。

作为中间兼容性解决方案，OpenSearch 有一个设置，指示集群返回版本 7.10.2 而不是实际版本。

如果你使用包含版本检查的客户端，例如 7.x - 7.12.x 版本的 Logstash OSS 或 Filebeat OSS，请启用该设置：

```json
PUT _cluster/settings
{
  "persistent": {
    "compatibility": {
      "override_main_response_version": true
    }
  }
}
```

[就像任何其他设置一样]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/)，另一种方法是在每个节点的 `opensearch.yml` 中添加以下行，然后重新启动节点：

```yml
compatibility.override_main_response_version: true
```

Logstash OSS 8.0 引入了一个破坏性更改，所有插件默认在 ECS 兼容模式下运行。如果你使用兼容的 [OSS 客户端](#兼容性矩阵)，必须覆盖默认值以保持旧版行为：

```yml
ecs_compatibility => disabled
```

### 下载

你可以从 [OpenSearch 下载](https://opensearch.org/downloads.html) 下载 Logstash 的 OpenSearch 输出插件。Logstash 输出插件与 OpenSearch 和 Elasticsearch OSS（7.10.2 或更低版本）兼容。

以下是具有 OpenSearch 兼容性的最新版本 Beats OSS。有关更多信息，请参阅下面的兼容性矩阵部分。

- [Filebeat OSS 7.12.1](https://www.elastic.co/downloads/past-releases/filebeat-oss-7-12-1)
- [Metricbeat OSS 7.12.1](https://www.elastic.co/downloads/past-releases/metricbeat-oss-7-12-1)
- [Packetbeat OSS 7.12.1](https://www.elastic.co/downloads/past-releases/packetbeat-oss-7-12-1)
- [Heartbeat OSS 7.12.1](https://elastic.co/downloads/past-releases/heartbeat-oss-7-12-1)
- [Winlogbeat OSS 7.12.1](https://www.elastic.co/downloads/past-releases/winlogbeat-oss-7-12-1)
- [Auditbeat OSS 7.12.1](https://elastic.co/downloads/past-releases/auditbeat-oss-7-12-1)

部分用户报告这些版本的 Beats 在使用摄取管道时存在兼容性问题。如果你在 OpenSearch 中使用摄取管道，请考虑使用 7.10.2 版本的 Beats。
{: .note }


## 兼容性矩阵

*斜体*单元格未经测试，但根据现有信息表示理论上应该是什么值。


### Logstash 兼容性矩阵

| | Logstash OSS 7.0.0 至 7.11.x | Logstash OSS 7.12.x\* | Logstash 7.13.x-7.16.x（无 OpenSearch 输出插件） | Logstash 7.13.x-7.16.x（有 OpenSearch 输出插件） | Logstash 8.x+（有 OpenSearch 输出插件）
| :---| :--- | :--- | :--- | :--- | :--- |
| Elasticsearch OSS 7.0.0 至 7.9.x | *是* | *是* | *否* | *是* | *是* |
| Elasticsearch OSS 7.10.2 | *是* | *是* | *否* | *是* | *是* |
| ODFE 1.0 至 1.12 | *是* | *是* | *否* | *是* | *是* |
| ODFE 1.13 | *是* | *是* | *否* | *是* | *是* |
| OpenSearch 1.x 至 2.x | 通过版本设置支持 | 通过版本设置支持 | *否* | *是* | 是，需要 Elastic Common Schema 设置 |

\* 与 Elasticsearch OSS 兼容的最新版本。


### Beats 兼容性矩阵

| | Beats OSS 7.0.0 至 7.11.x\*\* | Beats OSS 7.12.x\* | Beats 7.13.x |
| :--- | :--- | :--- | :--- |
| Elasticsearch OSS 7.0.0 至 7.9.x | *是* | *是* | 否 |
| Elasticsearch OSS 7.10.2 | *是* | *是* | 否 |
| ODFE 1.0 至 1.12 | *是* | *是* | 否 |
| ODFE 1.13 | *是* | *是* | 否 |
| OpenSearch 1.x 至 2.x | 通过版本设置支持 | 通过版本设置支持 | 否 |
| Logstash OSS 7.0.0 至 7.11.x | *是* | *是* | *是* |
| Logstash OSS 7.12.x\* | *是* | *是* | *是* |
| Logstash 7.13.x（有 OpenSearch 输出插件） | *是* | *是* | *是* |

\* 与 Elasticsearch OSS 兼容的最新版本。

\*\* Beats OSS 包括所有 Apache 2.0 Beats 代理（即 Filebeat、Metricbeat、Auditbeat、Heartbeat、Winlogbeat 和 Packetbeat）。

OpenSearch 不支持 7.12.x 之后的 Beats 版本。如果必须将环境中的 Beats 代理更新到较新版本，可以通过将 Beats 流量定向到 Logstash 并使用 Logstash 输出插件将数据摄取到 OpenSearch 来解决不兼容问题。
{: .warning }

有关日志和指标收集工具的建议，请参阅[常见问题](https://opensearch.org/faq/#q1.20)。

## OpenSearch CLI

OpenSearch CLI 命令行界面（opensearch-cli）让你可以从命令行管理 OpenSearch 集群并自动化任务。有关 OpenSearch CLI 的更多信息，请参阅 [OpenSearch CLI]({{site.url}}{{site.baseurl}}/tools/cli/)。

## OpenSearch Kubernetes 操作器

OpenSearch Kubernetes 操作器是一个开源 Kubernetes 操作器，可帮助在容器化环境中自动部署和配置 OpenSearch 和 OpenSearch Dashboards。有关如何使用该操作器的信息，请参阅 [OpenSearch Kubernetes 操作器]({{site.url}}{{site.baseurl}}/tools/k8s-operator/)。

## OpenSearch 升级、迁移和比较工具

OpenSearch 迁移工具有助于迁移到 OpenSearch 和升级到更新版本的 OpenSearch。这些工具可以帮助你使用 Docker 容器在本地设置概念验证环境，或使用一键部署脚本部署到 AWS。这使你能够在迁移之前更有效地微调集群配置和管理工作负载。

有关 OpenSearch 迁移工具的更多信息，请参阅 [OpenSearch Migration GitHub 仓库](https://github.com/opensearch-project/opensearch-migrations/tree/capture-and-replay-v0.1.0)中的文档。
