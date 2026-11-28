---
layout: default
title: 搜索遥测
nav_order: 140
---


# 搜索遥测

你可以使用搜索遥测来分析 OpenSearch Dashboards 中按成功或失败的搜索请求性能。OpenSearch 将遥测数据存储在 `.kibana_1` 索引中。

由于 OpenSearch Dashboards 有数千个并发搜索请求，大量流量可能会导致 OpenSearch 集群承受显著负载。

关闭搜索遥测后，OpenSearch 集群的性能会更好。
{: .tip }

## 打开搜索遥测

搜索使用遥测默认是关闭的。要打开它，你需要在 `opensearch_dashboards.yml` 文件中将 `data.search.usageTelemetry.enabled` 设置为 `true`。

你可以在 GitHub 上的 opensearch-project 仓库中找到 [OpenSearch Dashboards YAML 文件](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)。

在 `opensearch_dashboards.yml` 文件中打开遥测会覆盖[数据插件配置文件](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/src/plugins/data/config.ts)中搜索遥测的默认设置 `false`。
{: .note }

### 打开或关闭搜索遥测

下表显示了你可以在 `opensearch_dashboards.yml` 中设置的 `data.search.usageTelemetry.enabled` 值，用于打开或关闭搜索遥测。

OpenSearch Dashboards YAML 值 | 搜索遥测状态：打开或关闭
:--- |  :---
 `true`  | 打开
 `false` | 关闭
 `none`  | 关闭

#### 启用遥测的示例 opensearch_dashboards.yml

此 OpenSearch Dashboards YAML 文件摘录显示了将遥测设置为 `true` 以打开搜索遥测：

 ```json
# Set the value of this setting to false to suppress 
# search usage telemetry to reduce the load of the OpenSearch cluster.
 data.search.usageTelemetry.enabled: true
```
