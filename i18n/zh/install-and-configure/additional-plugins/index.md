---
layout: default
title: 附加插件
parent: 管理 OpenSearch 插件
nav_order: 10
has_children: true
has_toc: false
redirect_from:
  - /install-and-configure/additional-plugins/
---

# 附加插件

除了 OpenSearch 标准发行版提供的插件之外，还有许多其他可用的插件。这些附加插件是由 OpenSearch 开发人员或 OpenSearch 社区成员构建的。大多数插件在 GitHub 的 [OpenSearch/plugins](https://github.com/opensearch-project/OpenSearch/tree/main/plugins) 目录中维护，可以按名称安装，例如运行 `bin/opensearch-plugin install <plugin-name>`。要列出所有可以按名称安装的插件，请运行 `bin/opensearch-plugin install --help`。在单独的存储库中维护的插件（如 `opensearch-jvector`）必须从下载的包中安装。

下表列出了常用的附加插件以及每个插件可用的最早 OpenSearch 版本。

| 插件名称                                                                                                            | 最早可用版本 |
|:---|:---|
| `analysis-icu`                                                                                                           | 1.0.0                      |
| `analysis-kuromoji`                                                                                                      | 1.0.0                      |
| `analysis-nori`                                                                                                          | 1.0.0                      |
| [`analysis-phonenumber`]({{site.url}}{{site.baseurl}}/analyzers/supported-analyzers/phone-analyzers/)                  | 2.18.0                     |
| `analysis-phonetic`                                                                                                      | 1.0.0                      |
| `analysis-smartcn`                                                                                                       | 1.0.0                      |
| [`analysis-stempel`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/polish/)                                                                                                       | 1.0.0                      |
| [`analysis-ukrainian`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/ukrainian/)                                                                                                     | 1.0.0                      |
| `discovery-azure-classic`                                                                                                | 1.0.0                      |
| `discovery-ec2`                                                                                                          | 1.0.0                      |
| `discovery-gce`                                                                                                          | 1.0.0                      |
| [`ingest-attachment`]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/ingest-attachment-plugin/) | 1.0.0                      |
| `ingestion-kafka`                                                                                                         | 3.0.0                      |
| `ingestion-kinesis`                                                                                                       | 3.0.0                      |
| `mapper-annotated-text`                                                                                                  | 1.0.0                      |
| `mapper-murmur3`                                                                                                         | 1.0.0                      |
| [`mapper-size`]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/mapper-size-plugin/)             | 1.0.0                      |
| [`opensearch-jvector`]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/opensearch-jvector/)       | 3.5.0                      |
| `repository-azure`                                                                                                       | 1.0.0                      |
| `repository-gcs`                                                                                                         | 1.0.0                      |
| `repository-hdfs`                                                                                                        | 1.0.0                      |
| `repository-s3`                                                                                                          | 1.0.0                      |
| `store-smb`                                                                                                              | 1.0.0                      |
| `transport-grpc`                                                                                                         | 3.0.0                      |
| `workload-management` | 2.18.0 |

## 相关文档

- [管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)
- [`ingest-attachment` 插件]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/ingest-attachment-plugin/)
- [`mapper-size` 插件]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/mapper-size-plugin/)
- [`opensearch-jvector` 插件]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/opensearch-jvector/)
