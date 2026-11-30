---
layout: default
title: TSVB 可视化
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 170
redirect_from:
  - /dashboards/visualize/tsvb/
---

# TSVB 可视化

时间序列可视化构建器（TSVB）是 OpenSearch Dashboards 中的数据可视化工具，用于创建详细的时间序列可视化。TSVB 支持基于索引数据在特定时间点添加注释或标记、在多个索引之间建立连接，以及构建显示随时间变化数据的可视化。TSVB 支持以下可视化类型：面积图、折线图、指标、仪表图、Markdown 和数据表。

## 何时使用 TSVB 可视化

当时间序列分析超出基本图表功能时使用 TSVB 可视化，包括高级数学函数、多指标比较和复杂的时间分析。

## 从多个数据源创建 TSVB 可视化
2.14 版本引入
{: .label .label-purple }

在继续之前，请确保在 `config/opensearch_dashboards.yaml` 文件中启用了以下配置设置：

```yaml
data_source.enabled: true
vis_type_timeseries.enabled: true
```
{% include copy.html %}

在 OpenSearch Dashboards 中配置[多个数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)后，您可以使用 TSVB 查询这些数据源。以下 GIF 显示了在 OpenSearch Dashboards 中创建 TSVB 可视化的过程。

![在 OpenSearch Dashboards 中创建 TSVB 可视化的过程]({{site.url}}{{site.baseurl}}/images/dashboards/configure-tsvb.gif)

**步骤 1：设置和连接数据源**

打开 OpenSearch Dashboards 并按照以下步骤操作：

1. 从左侧主菜单中选择 **Dashboards 管理**。
2. 选择**数据源**，然后选择**创建数据源**按钮。
3. 在**创建数据源**页面上，输入连接详细信息和端点 URL。
4. 在主页上，选择**添加示例数据**，然后为**示例 Web 日志**数据集选择**添加数据**按钮。

以下 GIF 显示了设置和连接数据源所需的步骤。

![创建数据源]({{site.url}}{{site.baseurl}}/images/dashboards/create-datasource.gif)

**步骤 2：创建可视化**

按照以下步骤创建可视化：

1. 从左侧菜单中，选择**可视化**。
2. 在**可视化**页面上，选择**创建可视化**，然后在弹出窗口中选择 **TSVB**。

**步骤 3：指定数据源**

创建 TSVB 可视化后，可能会根据您的默认索引模式显示数据。要更改索引模式或配置其他设置，请按照以下步骤操作：

1. 在**创建**窗口中，选择**面板选项**。
2. 在**数据源**下，选择要从中提取数据的 OpenSearch 集群。在这种情况下，选择您新创建的数据源。
3. 在**索引名称**下，输入 `opensearch_dashboards_sample_data_logs`。
4. 在**时间字段**下，选择 `@timestamp`。此设置指定渲染可视化的时间范围。

**（可选）步骤 4：添加注释**

注释是可以添加到时间序列可视化的标记。按照以下步骤添加注释：

1. 在页面左上角，选择**时间序列**。
2. 选择**注释**选项卡，然后选择**添加数据源**。
3. 在**索引**名称字段中，指定适当的索引。在这种情况下，继续使用前面步骤中的相同索引，即 `opensearch_dashboards_sample_data_logs`。
4. 从**时间**字段中，选择 `@timestamp`。
5. 在**字段**字段中，输入 `timestamp`。
6. 在**行模板**字段中，输入 `timestamp`。

可视化会自动更新以显示您的注释，如下图所示。

  ![带有注释的 TSVB 可视化]({{site.url}}{{site.baseurl}}/images/dashboards/tsvb-with-annotations.png){: width="700" }

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
