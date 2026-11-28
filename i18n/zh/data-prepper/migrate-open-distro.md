---
layout: default
title: 从 Open Distro 迁移
nav_order: 30
---

# 从 Open Distro 迁移

现有用户可以从 Open Distro Data Prepper 迁移到 OpenSearch Data Prepper。从 Data Prepper 1.1 版本开始，只有一个 OpenSearch Data Prepper 发行版。

## 更改管道配置

`elasticsearch` sink 已更改为 `opensearch`。因此，请更改你现有的管道以使用 `opensearch` 插件而不是 `elasticsearch`。

虽然 Data Prepper 插件名为 `opensearch`，但它仍然兼容 Open Distro 和 ElasticSearch 7.x。
{: .note}

## 更新 Docker 镜像

在你的 Data Prepper Docker 配置中，将 `amazon/opendistro-for-elasticsearch-data-prepper` 调整为 `opensearchproject/data-prepper`。此更改将下载最新的 Data Prepper Docker 镜像。

## 后续步骤

有关 Data Prepper 配置的更多信息，请参阅 [Data Prepper 快速入门]({{site.url}}{{site.baseurl}}/clients/data-prepper/get-started/)。
