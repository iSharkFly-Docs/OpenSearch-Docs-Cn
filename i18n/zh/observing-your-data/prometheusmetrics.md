---
layout: default
title: 指标分析
nav_order: 40
redirect_from:
  - /observing-your-data/prometheusmetrics/
---

# 指标分析
引入于 2.4 版本
{: .label .label-purple }

从 OpenSearch 2.4 开始，你可以从 OpenSearch 中聚合的日志数据摄取和可视化指标数据，使你能够跨日志、链路追踪和指标分析和关联数据。以前，你只能从监控环境中摄取和可视化日志和链路追踪。有了此功能，你可以以更细粒度观察你的数字资产，更深入地了解基础设施的健康状况，并更好地为根本原因分析提供信息。

下图显示了从 Prometheus 摄取指标并在仪表板中可视化的过程。

![Prometheus 和指标]({{site.url}}{{site.baseurl}}/images/metrics/metricsgif.gif)

## 配置从 Prometheus 到 OpenSearch 的数据源连接

你可以通过首先使用 SQL 插件创建从 [Prometheus](https://prometheus.io/) 到 OpenSearch 的连接，在 OpenSearch Dashboards 中查看从 Prometheus 收集的指标。

要配置到 Prometheus 的连接，你可以使用 `_datasources` 配置 API 端点。

以下示例请求配置无身份验证的 Prometheus 数据源：

```json
POST _plugins/_query/_datasources 
{
    "name" : "my_prometheus",
    "connector": "prometheus",
    "properties" : {
        "prometheus.uri" : "http://localhost:9090"
    }
}
```

以下示例请求配置使用 AWS SigV4 身份验证的 Prometheus 数据源：

```json
POST _plugins/_query/_datasources
{
    "name" : "my_prometheus",
    "connector": "prometheus",
    "properties" : {
        "prometheus.uri" : "http://localhost:8080",
        "prometheus.auth.type" : "awssigv4",
        "prometheus.auth.region" : "us-east-1",
        "prometheus.auth.access_key" : "{{accessKey}}"
        "prometheus.auth.secret_key" : "{{secretKey}}"
    }
}
```

配置从 Prometheus 到 OpenSearch 的连接后，Prometheus 指标会显示在 Dashboards 的 **可观测性** > **指标分析** 窗口中，如下图所示。

![指标 UI 示例 1]({{site.url}}{{site.baseurl}}/images/metrics/metrics1.png)

* 有关数据源 API 的身份验证和授权的更多信息，请参阅 [GitHub 上的数据源文档](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/datasources.rst)。
* 有关 Prometheus 连接器的更多信息，请参阅 [Prometheus 连接器](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/connectors/prometheus_connector.rst) GitHub 页面。

## 基于指标创建可视化

你可以基于 Prometheus 指标和 OpenSearch 集群收集的其他指标创建可视化。

要创建可视化，请执行以下操作：

1. 在 **可观测性** > **指标分析** > **可用指标** 中，选择要包含在可视化中的指标。
1. 这些可视化现在可以保存了。
1. 从 **指标分析** 窗口，选择 **保存**。
1. 当提示 **自定义操作仪表板/应用程序** 时，选择一个可用选项。
1. 可选地，你可以编辑 **指标名称** 字段下的预定义名称值以满足你的需求。
1. 选择 **保存**。

下图显示了在 **可观测性** > **指标分析** 窗口中显示的可视化示例。

![指标 UI 示例 2]({{site.url}}{{site.baseurl}}/images/metrics/metrics2.png)

## 定义用于 Prometheus 的 PPL 查询

你可以针对 Prometheus 收集的指标定义[管道处理语言]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index) (PPL) 查询。以下示例显示了具有特定维度的指标选择查询：

```
source = my_prometheus.prometheus_http_requests_total | stats avg(@value) by span(@timestamp,15s), handler, code
```

此外，你可以通过执行以下步骤创建自定义可视化：

1. 从 **事件分析** 窗口，输入你的 PPL 查询并选择 **刷新**。现在显示 **Explorer 页面**。
1. 从 **Explorer 页面**，选择 **保存**。
1. 当提示 **自定义操作仪表板/应用程序** 时，选择一个可用选项。
1. 可选地，你可以编辑 **指标名称** 字段下的预定义名称值以满足你的需求。
1. 可选地，你可以选择将可视化保存为指标。
1. 选择 **保存**。

注意：只有包含时间序列可视化和 stats/span 的查询才能保存为指标，如下图所示。

![指标 UI 示例 3]({{site.url}}{{site.baseurl}}/images/metrics/metrics3.png)
