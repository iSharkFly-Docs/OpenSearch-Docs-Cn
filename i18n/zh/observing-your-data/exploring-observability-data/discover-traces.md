---
layout: default
title: 追踪
nav_order: 30
parent: 应用程序性能监控
grand_parent: 可观测性工作区应用程序
---

# 在 Discover 中分析追踪
**3.5 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的 Discover **追踪**页面提供了一种增强的方式来探索和分析可观测性工作区中的追踪数据。此页面通过为处理追踪数据提供专门的功能，扩展了传统的 Discover 体验。

## 前提条件

在使用**追踪**页面之前，请确保您已满足以下前提条件：

1. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   explore.discoverTraces.enabled: true
   ```
   {% include copy.html %}

   更新配置文件后，重启 OpenSearch Dashboards 以使更改生效。

2. **创建可观测性工作区**：您必须在可观测性工作区中工作。**追踪**页面仅在此工作区类型中可用。

   注意：工作区不兼容多租户。要启用工作区，您必须首先通过设置 `opensearch_security.multitenancy.enabled: false` 来禁用多租户。
   {: .note}

3. **配置追踪数据集**：您必须至少配置一个追踪数据集。有关详细说明，请参阅[数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/)。

## 访问追踪页面

要访问**追踪**页面：

1. 在 OpenSearch Dashboards 中导航到**可观测性**工作区。
2. 在左侧导航栏中，选择**应用程序性能** > **追踪**。

![导航中的 Discover 追踪页面]({{site.url}}{{site.baseurl}}/images/discover-traces/trace-page.png)

## 配置追踪数据集

要配置追踪数据集，请使用以下选项之一。

### 自动创建数据集

如果您的数据源遵循 OpenTelemetry 命名约定，**追踪**页面可以通过搜索具有以下命名模式的索引从您的数据中自动创建追踪和日志数据集：

- **追踪**：`otel-v1-apm-span*`
- **关联的日志**：`logs-otel-v1*`

检测到这些索引后，选择**创建追踪数据集**按钮（如下图所示）以自动生成数据集并建立追踪和日志之间的关联关系。

![自动创建追踪数据集]({{site.url}}{{site.baseurl}}/images/discover-traces/trace-auto-create.png)

### 手动创建数据集

如果您的索引使用不同的命名约定，您必须手动创建数据集并配置追踪和日志之间的关联关系。导航到**数据集**选项卡，并创建一个具有**追踪**信号类型的数据集。

## 探索追踪数据

**追踪**页面提供了全面的工具来分析跨度数据和了解追踪性能，包括：

- **RED 指标**：在页面顶部查看速率、错误和持续时间（RED）指标，以快速评估追踪性能和健康状况。
- **分面字段**：使用分面字段过滤器来过滤和分析追踪的特定方面。
- **跨度表**：使用可排序的列浏览跨度，并快速访问详细信息。

### 查看特定跨度

要查看特定跨度的详细信息，请在跨度表中选择时间戳。这将打开**追踪详情**浮窗，如下图所示。

![追踪详情浮窗]({{site.url}}{{site.baseurl}}/images/discover-traces/trace-details-flyout.png)

**追踪详情**浮窗显示以下信息：

- 所选跨度在其父追踪中的关系。
- 显示跨度如何与同一追踪中的其他跨度相关的层次结构。
- 跨度属性和元数据。

### 追踪详情页面

要从**追踪详情**浮窗访问完整的追踪详情页面，请使用以下选项之一：

- 从**追踪**页面表中选择 **span ID**。
- 从浮窗中选择**打开完整页面**。

完整页面视图提供了一个扩展的界面，用于更深入的追踪分析，具有时间线可视化，显示层次跨度关系和持续时间，以及侧面板中的详细跨度信息，如下图所示。

![带有 RED 指标和分面字段的 Discover 追踪页面]({{site.url}}{{site.baseurl}}/images/discover-traces/trace-detail-page.png)

## 将追踪与日志关联

**追踪**页面提供与日志数据的无缝集成，使您能够在保留适当上下文的同时从追踪导航到相关日志。

### 查看相关日志

要查看相关日志，请按照以下步骤操作：

1. 在**追踪详情**浮窗中，找到**相关日志**部分。 
1. 选择**在 Discover 日志中查看**按钮以导航到所选追踪的关联日志条目，如下图所示。

![追踪详情中的相关日志按钮]({{site.url}}{{site.baseurl}}/images/discover-traces/related-logs.png)

### 带上下文的日志重定向

当您选择**在 Discover 日志中查看**时，OpenSearch Dashboards 会自动将您重定向到应用了追踪上下文的**日志**页面，如下图所示。 

![带有追踪上下文的 Discover 日志页面]({{site.url}}{{site.baseurl}}/images/discover-traces/logs-redirection.png)

日志被过滤以仅显示与所选追踪相关的条目，从而更容易排除问题并了解追踪事件的完整上下文。保留上下文通过提供遥测数据的统一视图来简化调试过程，帮助您识别根本原因并了解应用程序行为的完整情况。