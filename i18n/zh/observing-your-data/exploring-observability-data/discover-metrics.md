---
layout: default
title: 指标
nav_order: 30
parent: 可观测性工作区应用程序
---

# 在 Discover 中分析指标
**3.5 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的**指标**页面提供了一个专用界面，用于发现、查询和可视化时间序列指标数据。此页面如下图所示，针对使用 PromQL 处理 Prometheus 指标进行了优化。

![指标页面界面]({{site.url}}{{site.baseurl}}/images/dashboards/prometheus.png){: width="700" }

**指标**页面在可观测性工作区中可用。要访问**指标**页面，请导航到**可观测性**工作区。然后，在左侧导航栏中，选择**指标**。

## 前提条件

在使用**指标**页面之前，请确保您已满足以下前提条件：

1. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   explore.discoverMetrics.enabled: true
   ```
   {% include copy.html %}

   更新配置文件后，重启 OpenSearch Dashboards 以使更改生效。

1. **创建可观测性工作区**：您必须在可观测性工作区中工作。**指标**页面仅在此工作区类型中可用。

1. **配置 Prometheus 数据源**：您必须配置 Prometheus 数据源。有关说明，请参阅[配置 Prometheus 数据源](#configuring-a-prometheus-data-source)。

## 配置 Prometheus 数据源

在开始之前，请使用以下方法之一配置 Prometheus 数据源。

### 在 OpenSearch Dashboards 中配置 Prometheus 数据源

要在 OpenSearch Dashboards 中配置 Prometheus 数据源，请按照以下步骤操作：

1. 在左侧导航栏中，转到**数据管理** > **数据源**。
1. 选择**创建数据源**。
1. 选择 **Prometheus**。
1. 输入**数据源名称**和可选的**描述**。
1. 输入 **Prometheus URI** 端点（例如，`http://prometheus-server:9090`）。
1. 配置**身份验证方法**：
   - **无身份验证**：如果您的 Prometheus 服务器不需要身份验证，请使用此选项。
   - **基本身份验证**：输入用户名和密码。
   - **AWS Signature Version 4**：用于 Amazon Managed Service for Prometheus。
1. 选择**连接**。

### 使用 API 配置 Prometheus 数据源

或者，您可以以编程方式配置 Prometheus 数据源。有关更多信息，请参阅[数据源]({{site.url}}{{site.baseurl}}/dashboards/management/data-sources/)。

## 查询面板

您可以在**指标**页面顶部的查询面板中编写和执行指标查询。查询编辑器为 PromQL 提供自动完成建议和语法高亮显示。

### 编写查询

使用 PromQL 语法编写查询。例如：

```json
up{job="prometheus"}
```
{% include copy.html %}

### 运行查询

要运行查询，请在查询编辑器中输入您的查询，然后选择**刷新**按钮。

您可以通过用分号（`;`）分隔多个 PromQL 查询来一起运行它们：

```json
up{job="prometheus"};
node_cpu_seconds_total{mode="idle"};
```
{% include copy.html %}

每个查询独立运行，结果在输出中组合。

## 时间过滤器

使用时间过滤器指定指标数据的时间范围。选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/calendar-icon.png" class="inline-icon" alt="calendar icon"/>{:/}（日历）图标以访问时间过滤器选项：

- **快速选择**：选择相对时间范围（例如，最近 15 分钟或最近 1 小时）。
- **常用**：从预定义的时间范围中选择。
- **自定义**：指定绝对开始和结束时间。
- **自动刷新**：设置自动刷新间隔。

有关更多信息，请参阅[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)。

## 查看结果

运行查询后，结果将显示在包含以下视图的选项卡式界面中：

- **指标**选项卡以表格格式显示每个系列的最新数据点。

- **原始**选项卡将每个系列的最新数据点显示为数据源返回的原始 JSON。

- **可视化**选项卡为您的指标数据提供交互式图表。

#### 配置可视化

选择**可视化**选项卡后，屏幕右侧会出现一个设置面板。使用此面板可以：

1. **选择图表类型**：从折线图、柱状图、饼图、仪表或表格可视化中进行选择。
2. **映射轴**：将字段分配给 X 和 Y 轴。
3. **自定义样式**：调整颜色、图例、网格线和其他视觉选项。

修改设置时，可视化会自动更新。