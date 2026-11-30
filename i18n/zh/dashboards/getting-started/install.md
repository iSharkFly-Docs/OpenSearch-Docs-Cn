---
layout: default
title: 安装 OpenSearch Dashboards
parent: 入门指南
nav_order: 10
---

# 安装 OpenSearch Dashboards

OpenSearch Dashboards 是 OpenSearch 的用户界面。要使用您自己的实例跟随教程，请按照以下步骤安装 OpenSearch 和 OpenSearch Dashboards。

## 步骤 1: 安装 OpenSearch 和 OpenSearch Dashboards

选择以下选项之一:

- 要使用 Docker 试用 OpenSearch 和 OpenSearch Dashboards，请按照[安装快速入门]({{site.url}}{{site.baseurl}}/getting-started/quickstart/)进行操作。

- 要为生产环境安装 OpenSearch Dashboards，请首先使用[安装 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/) 中的方法之一安装 OpenSearch，然后使用[安装 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/) 中的方法之一安装 OpenSearch Dashboards。

## 步骤 2 (可选): 配置 OpenSearch Dashboards

您可以在 `opensearch_dashboards.yml` 文件中配置 OpenSearch Dashboards 设置。此文件控制服务器选项、身份验证、插件设置和[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)等功能。更改配置文件后，重新启动 OpenSearch Dashboards 以使更改生效。

有关完整的设置列表，请参阅[配置 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-dashboards/)。

某些设置也可以在 OpenSearch Dashboards 中更改，而无需编辑 `opensearch_dashboards.yml`。有关更多信息，请参阅[高级设置]({{site.url}}{{site.baseurl}}/dashboards/management/advanced-settings/)。

## 后续步骤

- 在[访问 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/dashboards/getting-started/access/) 中了解如何导航界面。
