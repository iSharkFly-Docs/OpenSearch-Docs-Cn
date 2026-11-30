---
layout: default
title: 数据集
nav_order: 10
parent: 可观测性工作区应用程序
redirect_from:
  - /observability-plugin/datasets/
---

# 数据集
**3.5 版本引入**
{: .label .label-purple }

_数据集_表示您想要一起分析的索引集合。数据集提供了一种用户友好的方式来组织和访问 OpenSearch Dashboards 中的可观测性数据。数据集允许您为数据源和索引分配类型、名称和描述，使处理日志和追踪变得更容易。

与传统索引模式相比，数据集具有以下几个优势：

- **用户友好的名称**：分配描述性名称，而不是依赖索引模式语法。
- **描述**：添加有关数据集包含什么数据的上下文。
- **架构映射**：将非标准格式的字段映射到 OpenTelemetry 兼容字段以进行关联。
- **特定类型的行为**：日志和追踪数据集与各自的 Discover 页面集成。

## 数据集类型

OpenSearch 支持以下数据集类型。

| 类型 | 描述 | 用例 |
|:-----|:------------|:---------|
| **日志** | 用于分析和探索的通用日志数据 | 应用程序日志、系统日志、访问日志 |
| **追踪** | 通过 OpenSearch Data Prepper 摄取的 OpenTelemetry 跨度数据 | 分布式追踪、性能监控 |

## 前提条件

在使用数据集之前，请确保您已满足以下前提条件：

1. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   explore.discoverTraces.enabled: true
   datasetManagement.enabled: true
   # 从其他 OpenSearch 集群中的索引创建数据集所需
   data_source.enabled: true
   ```
   {% include copy.html %}

   `data_source.enabled` 设置启用多个数据源。有关更多信息，请参阅[配置和使用多个数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)。启用多个数据源时，某些经典可观测性应用程序不可用。有关更多信息，请参阅[经典可观测性应用程序]({{site.url}}{{site.baseurl}}/observing-your-data/classic-observability-apps/)。

   更新配置文件后，重启 OpenSearch Dashboards 以使更改生效。

1. **索引数据**：您的日志或追踪数据必须已经在 OpenSearch 中建立索引。

1. **确保适当的权限**：您需要在工作区中创建和管理数据集的权限。

## 创建日志数据集

要创建日志数据集，请按照以下步骤操作：

1. 在工作区左侧导航栏中，选择**数据集**。

2. 选择**创建数据集**并从下拉菜单中选择**日志**。

3. 在**步骤 1：选择数据**中，选择您的数据源，如下图所示。您可以使用通配符模式（例如，`logs-*`）来匹配多个索引。

   ![选择数据源]({{site.url}}{{site.baseurl}}/images/datasets/datasets-select-data-source.png)

4. 在**步骤 2：配置数据**中，配置数据集设置，如下图所示。

   ![配置日志数据集设置]({{site.url}}{{site.baseurl}}/images/datasets/datasets-configure-logs.png)

   您可以配置以下设置：

   - **名称** -- 为数据集输入描述性名称。
   - **描述**（可选）-- 添加数据描述。
   - **时间字段**：选择用于基于时间的查询的时间戳字段。
   - **架构映射**（可选）-- 将您的日志字段映射到标准 OpenTelemetry 字段以与追踪关联：
     - **Trace ID 字段**：包含追踪标识符的字段。
     - **Span ID 字段**：包含跨度标识符的字段。
     - **Service name 字段**：包含服务名称的字段。
     - **Timestamp 字段**：包含事件时间戳的字段。  

5. 选择**创建数据集**以保存您的配置。

## 创建追踪数据集

要创建追踪数据集，请按照以下步骤操作：

1. 在工作区左侧导航栏中，选择**数据集**。

2. 选择**创建数据集**并从下拉菜单中选择**追踪**。

3. 在**步骤 1：选择数据**中，选择您的追踪数据源。数据源必须引用包含使用 Data Prepper 摄取的 OpenTelemetry 跨度数据的索引。

4. 在**步骤 2：配置数据**中，配置数据集设置，如下图所示。

   ![配置追踪数据集设置]({{site.url}}{{site.baseurl}}/images/datasets/datasets-configure-traces.png)

   您可以配置以下设置：

   - **名称** -- 为数据集输入描述性名称。
   - **描述**（可选）-- 添加数据描述。
   - **时间字段** -- 选择时间戳字段（通常为 `startTime` 或 `@timestamp`）。

5. 选择**创建数据集**以保存您的配置。

## 查看数据集

创建数据集后，您可以使用以下步骤从**数据集**页面查看和管理它们：

1. 在工作区左侧导航栏中，选择**数据集**。

2. 列表视图显示所有数据集及其名称、类型和数据源，如下图所示。

   ![数据集列表视图]({{site.url}}{{site.baseurl}}/images/datasets/datasets-list.png)

3. 选择数据集以查看其详情，包括配置设置和任何关联。

## 在 Discover 页面中分析数据集

数据集与 Discover 界面集成，用于探索您的数据。

### 日志数据集

要分析日志数据集，请按照以下步骤操作：

1. 在左侧导航栏中，选择**日志**。
2. 从数据集选择器中，选择您的日志数据集。
3. 使用管道处理语言（PPL）查询来探索和分析您的日志数据。

### 追踪数据集

要分析追踪数据集，请按照以下步骤操作：

1. 在左侧导航栏中，选择**应用程序性能** > **追踪**。
2. 从数据集选择器中选择您的追踪数据集。
3. 探索跨度数据和追踪流。

## 相关文档

- [索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/) -- 将数据集与传统索引模式进行比较。
- [Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) -- 将 OpenTelemetry 数据摄取到 OpenSearch。
- [关联]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/correlations/) -- 链接追踪和日志数据集。