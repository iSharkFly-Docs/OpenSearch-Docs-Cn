---
layout: default
title: 将 Prometheus 连接到 OpenSearch
parent: 连接数据源
nav_order: 60
---

# 将 Prometheus 连接到 OpenSearch
2.16 版本引入
{: .label .label-purple }

您可以将 OpenSearch 连接到 Prometheus 服务器并在 OpenSearch Dashboards 中查询其指标。OpenSearch 不会复制指标。相反，SQL 插件在您运行查询时将每个查询发送到 Prometheus，因此 Prometheus URI 必须可从 OpenSearch 节点访问。

## 前提条件

在创建连接之前，请确保已完成以下前提条件:

- 在所有 OpenSearch 节点上设置 `plugins.query.datasources.encryption.masterkey` 设置。OpenSearch 使用此密钥加密存储的连接凭据，如果未设置密钥，则拒绝创建或更新连接的请求。有关更多信息，请参阅[前提条件]({{site.url}}{{site.baseurl}}/dashboards/management/data-sources/#prerequisites)。
- 确认您具有所需的[权限]({{site.url}}{{site.baseurl}}/dashboards/management/data-sources/#permissions)。

## 创建 Prometheus 连接

要创建 Prometheus 连接，请执行以下步骤:

1. 在主菜单中，转到**管理** > **Dashboards 管理** > **数据源**。
1. 选择**创建直接查询连接** > **Prometheus**。
1. 在**数据源详情**部分，输入**数据源名称**和可选的描述。您在查询中使用此名称引用连接，例如 `source = my_prometheus.prometheus_http_requests_total`。
1. 在 **Prometheus 数据位置**部分，输入 **Prometheus URI**，例如 `http://prometheus.example.com:9090`。
1. 在**身份验证详情**部分，选择**身份验证方法**:
    - **无身份验证**: OpenSearch 不使用凭据连接到 Prometheus。
    - **基本身份验证**: 输入**用户名**和**密码**。
    - **AWS 签名版本 4**: 输入**身份验证区域**、**访问密钥**和**密钥**。将此方法用于 Amazon Managed Service for Prometheus。
1. 在**查询权限**部分，选择**查询访问级别**:
    - **仅管理员**: 只有管理员用户可以查询连接。这是默认设置。
    - **受限**: 具有您选择的 OpenSearch 角色的用户可以查询连接。此选项仅在安装了安全插件时可用。
1. 选择**连接到 Prometheus**。

新连接显示在数据源列表中。

您也可以使用 `_plugins/_query/_datasources` API 创建连接。有关示例，请参阅[指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/#configuring-a-prometheus-connection-using-the-api)。

## 查询 Prometheus 指标

要查询指标，请在**数据源**页面上选择连接，然后选择**查询数据**。可观测性中的**指标**页面打开，您可以在其中可视化 Prometheus 指标。您也可以使用管道处理语言 (PPL) 查询它们。有关更多信息，请参阅[指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/)。

## 更改连接的访问权限

要更改哪些用户可以查询连接，请在**数据源**页面上选择连接。在**访问控制**选项卡上，选择**编辑**，更新**查询访问级别**，然后保存更改。

## 更新连接

OpenSearch Dashboards 不支持编辑现有连接的 Prometheus URI 或凭据。要更新它们，请向 `_plugins/_query/_datasources` API 发送请求。以下请求更改 `my_prometheus` 连接的 Prometheus URI:

```json
PATCH _plugins/_query/_datasources
{
  "name": "my_prometheus",
  "properties": {
    "prometheus.uri": "http://prometheus.example.com:9090"
  }
}
```
{% include copy-curl.html %}

## 删除连接

如果在 OpenSearch Dashboards 中启用了[多数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)，您可以在**数据源**页面上删除连接。在**直接查询连接**选项卡上，选择连接，选择**删除 1 个连接**，然后确认删除。此选项卡仅列出在 OpenSearch Dashboards 中创建的连接。

否则，使用 API 删除连接:

```json
DELETE _plugins/_query/_datasources/my_prometheus
```
{% include copy-curl.html %}

## 相关文档

- [指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/)
