---
layout: default
title: 在 OpenSearch Dashboards 中配置 APM
nav_order: 20
parent: 应用性能监控
grand_parent: 可观测性工作区应用
---

# 在 OpenSearch Dashboards 中配置 APM
**3.6 版本引入**
{: .label .label-purple }

在使用 OpenTelemetry Collector 和 Data Prepper 采集遥测数据后，您需要在 OpenSearch Dashboards 中配置应用性能监控（APM）。您将创建数据集、配置索引模式、附加 Prometheus 数据源并在工作区中配置 APM 设置。

## 步骤 1：为日志和追踪创建数据集

在您的可观测性工作区中创建数据集以定义 APM 如何访问您的追踪和日志数据：

1. 导航到您的可观测性工作区。
2. 选择 **数据集**，然后选择 **创建数据集**。
3. 创建一个**追踪数据集**，指向您的追踪数据索引（例如 `otel-v1-apm-span-*`）。
4. 创建一个**日志数据集**，指向您的应用程序日志索引（例如 `logs-otel-v1-*`）。

有关创建和配置数据集的详细说明，请参阅[数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/)。

## 步骤 2：在追踪和日志数据集之间创建关联

链接追踪和日志数据集，以便 APM 可以在您调查追踪时显示相关日志：

1. 导航到 **数据集** > **关联**。
2. 选择您在[步骤 1](#步骤-1为日志和追踪创建数据集)中创建的追踪数据集。
3. 添加日志数据集作为关联数据集。
4. 保存关联。

这使得整个 APM 界面（包括**服务**和**拓扑图**页面）都能进行上下文日志关联。有关详细说明，请参阅[关联]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/correlations/)。

## 步骤 3：为服务映射创建索引模式

APM 需要一个索引模式用于由 Data Prepper 中的 `otel_apm_service_map` 处理器生成的服务映射数据。要创建索引模式，请按照以下步骤操作：

1. 导航到 **Dashboards 管理** > **索引模式**。
2. 选择 **创建索引模式**。
3. 输入 `otel-v2-apm-service-map*` 作为索引模式名称。
4. 选择适当的时间字段并保存。

此索引模式由 APM 用于显示服务拓扑数据和依赖关系信息。

## 步骤 4：将 Prometheus 数据源附加到您的工作区

APM 使用 Prometheus 存储和查询速率、错误和持续时间（RED）指标。要将 Prometheus 数据源添加到您的工作区，请按照以下步骤操作：

1. 导航到 **Dashboards 管理** > **数据源**。
2. 选择 **创建数据源**并选择 **Prometheus**。
3. 输入您的 Prometheus 实例的连接详细信息（例如 `http://prometheus:9090`）。
4. 保存数据源并将其附加到您的可观测性工作区。

有关配置 Prometheus 数据源的详细说明，请参阅[配置 Prometheus 数据源]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-metrics/#configuring-a-prometheus-data-source)。

## 步骤 5：配置 APM 设置



要配置 APM 设置，请按照以下步骤操作：

1. 在左侧导航栏中，选择 **应用性能** > **服务**或**拓扑图**。
2. 选择右上角的 **APM 设置**按钮。将出现 **应用监控设置**对话框，如下图所示。
   ![APM 设置模态框]({{site.url}}{{site.baseurl}}/images/apm/apm-settings-modal.png)
3. 在 **应用监控设置**对话框中，配置以下设置：

   - **追踪**：选择您在[步骤 1](#步骤-1为日志和追踪创建数据集)中创建的追踪数据集（例如 `Trace Dataset - Local Cluster`）。关联日志的数量将显示在选择下方。
   - **服务**：选择您在[步骤 3](#步骤-3为服务映射创建索引模式)中创建的服务映射索引模式（例如 `otel-v2-apm-service-map*`）。
   - **RED 指标**：选择您在[步骤 4](#步骤-4将-prometheus-数据源附加到您的工作区)中配置的 Prometheus 数据源（例如 `ObservabilityStack_Prometheus`）。

4. 选择 **更新**以保存您的配置。

完成此设置后，APM 将在服务和拓扑图页面上显示服务拓扑、RED 指标和上下文关联。

## 下一步

- [服务]({{site.url}}{{site.baseurl}}/observing-your-data/apm/services/)：查看服务性能指标和依赖关系。
- [拓扑图]({{site.url}}{{site.baseurl}}/observing-your-data/apm/application-map/)：探索服务拓扑可视化。
