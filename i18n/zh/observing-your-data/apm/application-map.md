---
layout: default
title: 拓扑图
nav_order: 50
parent: 应用性能监控
grand_parent: 可观测性工作区应用
---

# 拓扑图
**3.6 版本引入**
{: .label .label-purple }

拓扑图提供了一个交互式拓扑可视化，该可视化由 Data Prepper 的 `otel_apm_service_map` 处理器从追踪数据自动生成。该图将您的服务显示为节点，并使用有向边显示通信模式，同时为每个服务覆盖速率、错误、持续时间（RED）指标。

## 访问拓扑图

要访问拓扑图，在您的可观测性工作区中，选择左侧导航栏中的 **拓扑图**。下图显示了拓扑图。

![拓扑图]({{site.url}}{{site.baseurl}}/images/apm/application-map.png)

## 图上的 RED 指标

拓扑图上的每个节点显示从追踪 span 数据计算得出的以下 RED 指标：

- **速率（Rate）**：服务每秒处理的请求数。
- **错误（Errors）**：导致错误的请求百分比，按 `4xx`（客户端错误）和 `5xx`（服务器故障）细分。
- **持续时间（Duration）**：服务的响应时间，通常显示为 P50 和 P99 延迟。

这些指标由 Data Prepper 中的 `otel_apm_service_map` 处理器生成，并通过远程写入存储到 Prometheus。有关更多信息，请参阅 [APM 服务映射处理器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/otel-apm-service-map/)。

## 拓扑可视化

拓扑图从您的追踪数据自动生成有向图：

- **节点**代表应用程序中的各个服务。
- **边**代表服务之间的通信，箭头指示调用方向。
- **颜色编码**根据每个服务的错误率和故障率指示其健康状态。

该图会在新追踪数据被采集时自动更新，近乎实时地反映应用程序拓扑的变化。

## 分组服务

您可以按属性对服务进行分组以组织图视图。下图显示了按属性分组的服务。

![按属性分组]({{site.url}}{{site.baseurl}}/images/apm/groupby-attributes.png)

- **按属性分组**：选择一个属性，如编程语言、团队或环境，将相关服务分组在一起。
- **卡片网格视图**：应用分组后，图会重新组织为卡片网格布局，其中每张卡片代表一组具有聚合指标的服务。

`otel_apm_service_map` 处理器配置中的 `group_by_attributes` 选项决定了哪些属性可用于分组。例如，设置 `group_by_attributes: [telemetry.sdk.language]` 可以按编程语言进行分组。
{: .note}

## 查看节点详细信息

在图上选择一个节点或选择 **查看洞察** 以在屏幕右侧打开详细信息面板。

![节点详细信息面板]({{site.url}}{{site.baseurl}}/images/apm/application-map-node-details.png)

详细信息面板包括以下部分：

- **健康状况**：

    - **总请求数**：在选定时间范围内处理的请求总数。
    - **总错误数（`4xx`）**：客户端错误响应的计数。
    - **总故障数（`5xx`）**：服务器故障响应的计数。

- **指标**：显示每个指标在选定时间范围内趋势的时间序列图表：

    - **请求**：随时间变化的请求量。
    - **延迟**：随时间变化的 P50、P90 和 P99 延迟。
    - **故障（`5xx`）**：随时间变化的服务器故障计数。
    - **错误（`4xx`）**：随时间变化的客户端错误计数。

从节点详细信息面板中，选择 **查看详情** 可直接导航到所选服务的[服务]({{site.url}}{{site.baseurl}}/observing-your-data/apm/services/)详细视图。

## 过滤图

下图显示了按错误率过滤的拓扑图。

![按错误率过滤]({{site.url}}{{site.baseurl}}/images/apm/filter-by-error-rate.png)

使用过滤器控件可以专注于应用程序拓扑的特定区域：

- **故障率**：仅显示故障率（`5xx` 错误）超过指定阈值的服务。
- **错误率**：仅显示错误率（`4xx` 错误）超过指定阈值的服务。
- **环境**：按部署环境（例如 `production` 或 `staging`）过滤服务。

## 上下文关联

拓扑图集成了 APM 关联，帮助您从拓扑视图导航到详细的遥测数据：

- **应用 span**：选择一个服务节点并选择 **查看追踪** 以查看与该服务相关的单个追踪 span。这对于调查图上可见的延迟或错误峰值的根本原因很有用。
- **应用日志**：选择一个服务节点并选择 **查看日志** 以查看该服务在选定时间范围内的日志条目。日志关联需要您在追踪和日志数据集之间配置[关联]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/correlations/)。

这些上下文导航路径使您能够从高层拓扑视图无缝移动到根本原因分析所需的详细追踪和日志。
