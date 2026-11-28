---
layout: default
title: Top N 查询
parent: 查询洞察
nav_order: 65
---

# Top N 查询

监控查询洞察功能中的 Top N 查询可以帮助你实时了解某个时间范围内（例如，过去一小时）延迟最高的查询。

## 入门

要启用 Top N 查询监控，请配置以下[动态设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/#dynamic-settings)：

- `search.insights.top_queries.latency.enabled`：设置为 `true` 以[启用 Top N 查询监控](#启用-top-n-查询功能)。
- `search.insights.top_queries.latency.window_size`：[配置窗口大小](#配置窗口大小)。
- `search.insights.top_queries.latency.top_n_size`：[指定 N 的值](#配置-n-的值)。

启用此功能时务必谨慎，因为它可能会消耗系统资源。
{: .important}


有关启用和配置此功能的详细信息，请参阅以下部分。

## 启用 Top N 查询功能

安装 `query-insights` 插件后，你可以使用以下动态设置启用 Top N 查询功能（默认禁用）。此设置在运行的集群中启用相应的收集器和聚合器：

```json
PUT _cluster/settings
{
  "persistent" : {
    "search.insights.top_queries.latency.enabled" : true
  }
}
```
{% include copy-curl.html %}

## 配置窗口大小

你可以使用 `search.insights.top_queries.latency.window_size` 配置按延迟的 Top N 查询的窗口大小。例如，使用以下配置的集群将在 60 分钟窗口内收集 Top N 查询：

```json
PUT _cluster/settings
{
  "persistent" : {
    "search.insights.top_queries.latency.window_size" : "60m"
  }
}
```
{% include copy-curl.html %}

## 配置 N 的值

你可以在 `search.insights.top_queries.latency.top_n_size` 参数中配置 N 的值。例如，使用以下配置的集群将在指定的窗口大小内收集前 10 个查询：

```
PUT _cluster/settings
{
  "persistent" : {
    "search.insights.top_queries.latency.top_n_size" : 10
  }
}
```
{% include copy-curl.html %}

## 监控 Top N 查询

你可以使用 Insights API 端点获取按延迟的 Top N 查询：

```json
GET /_insights/top_queries
```
{% include copy-curl.html %}

指定指标类型以按指标类型过滤响应（截至 2.12，延迟是唯一支持的类型）：

```json
GET /_insights/top_queries?type=latency
```
{% include copy-curl.html %}
