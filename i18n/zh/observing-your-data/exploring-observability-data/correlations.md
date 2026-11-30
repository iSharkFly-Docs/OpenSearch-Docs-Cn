---
layout: default
title: 关联
nav_order: 40
parent: 可观测性工作区应用程序
redirect_from:
  - /observability-plugin/correlations/
---

# 关联
**3.5 版本引入**
{: .label .label-purple }

关联允许您将追踪数据集与日志数据集链接，使您能够在分析分布式追踪时查看相关的日志条目。关联数据集可以帮助您通过将追踪跨度与其相应的应用程序日志连接起来，快速识别问题的根本原因。

在对分布式系统进行故障排除时，您通常需要关联多个来源的数据。追踪可能显示请求失败，但详细的错误信息在您的应用程序日志中。使用关联，您可以：

- 将单个追踪数据集链接到最多五个日志数据集。
- 直接从跨度详情面板查看相关日志。
- 在追踪分析和日志探索之间无缝导航。

## 前提条件

在使用关联之前，请确保您已满足以下前提条件：

1. **启用功能标志**：将以下设置添加到您的 `opensearch_dashboards.yml` 文件：

   ```yaml
   workspace.enabled: true
   explore.enabled: true
   explore.discoverTraces.enabled: true
   datasetManagement.enabled: true
   ```
   {% include copy.html %}

   更新配置文件后，重启 OpenSearch Dashboards 以使更改生效。

1. **创建数据集**：您必须至少配置一个追踪数据集和一个日志数据集。有关详细说明，请参阅[数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/)。

1. **配置架构映射**：您的日志数据集必须配置架构映射。至少，您需要映射 **Trace ID** 字段，以便日志可以与追踪匹配。

## 关联要求

为了使关联正常工作，您的日志数据必须包含以下可以映射到追踪上下文的字段。

| 字段 | 目的 |
|:------|:--------|
| **Trace ID** | 将日志条目链接到特定追踪 |
| **Span ID** | 将日志条目链接到特定跨度 |
| **Service name** | 按服务过滤日志 |
| **Timestamp** | 按时间顺序排列日志条目 |

如果您的日志不遵循 OpenTelemetry 约定，请在日志数据集中配置架构映射，以将您的自定义字段名称映射到这些标准字段。

## 创建追踪到日志的关联

要在追踪数据集和日志数据集之间创建关联，请按照以下步骤操作：

1. 在左侧导航栏中导航到**数据集**。

2. 选择要与日志关联的追踪数据集。

3. 在数据集详情页面中，选择**关联的数据集**选项卡，如下图所示。

   ![追踪数据集关联的数据集选项卡]({{site.url}}{{site.baseurl}}/images/datasets/correlations-trace-dataset-tab.png)

4. 选择**配置关联**。

5. 在**配置关联**对话框中，选择最多五个日志数据集与此追踪数据集关联，如下图所示。

   ![配置关联对话框]({{site.url}}{{site.baseurl}}/images/datasets/correlations-configure-dialog.png)

6. 选择**保存**以创建关联。

7. 关联的日志数据集现在出现在**关联的数据集**表中，如下图所示。

   ![表中创建的关联]({{site.url}}{{site.baseurl}}/images/datasets/correlations-created-table.png)

## 在日志数据集中查看关联

您可以从日志数据集详情中查看与日志数据集关联的追踪数据集：

1. 在左侧导航栏中导航到**数据集**。

2. 选择已与追踪数据集关联的日志数据集。

3. 选择**关联的追踪**选项卡以查看与此日志数据集链接的追踪数据集，如下图所示。

   ![日志数据集关联的追踪选项卡]({{site.url}}{{site.baseurl}}/images/datasets/correlations-logs-dataset-tab.png)

此视图是只读的。要修改关联，您必须从追踪数据集中编辑它们。
{: .note}

## 在追踪页面中使用关联

创建关联后，您可以在分析追踪时访问相关日志。

### 在跨度详情中查看相关日志

1. 在左侧导航栏中，选择**应用程序性能** > **追踪**。 

2. 选择一个追踪以查看其详情。

3. 在追踪中选择一个跨度以打开**跨度详情**。

4. 在**跨度详情**中，选择**日志**选项卡以打开**相关日志**，如下图所示。相关日志是通过将跨度的追踪 ID 与关联的日志数据集中的日志条目匹配来检索的。

   ![带有相关日志的跨度详情]({{site.url}}{{site.baseurl}}/images/datasets/correlations-span-details-logs.png)

6. 选择日志条目以查看其完整详情或导航到**日志**页面进行进一步探索。

## 管理关联

您可以从追踪数据集详情页面编辑或删除关联。

### 编辑关联

要修改现有关联，请按照以下步骤操作：

1. 在左侧导航栏中导航到**数据集**并选择要修改的追踪数据集。
2. 选择**关联的数据集**选项卡。
3. 选择**配置关联**以修改关联的日志数据集列表。
4. 根据需要添加或删除数据集。
5. 选择**保存**以应用更改。

### 删除关联

要删除关联：

1. 在左侧导航栏中导航到**数据集**并选择要修改的追踪数据集。
2. 选择**关联的数据集**选项卡。
3. 使用删除图标删除配置的关联。

## 相关文档

- [数据集]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/datasets/) -- 创建和管理数据集。
- [Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) -- 将 OpenTelemetry 数据摄取到 OpenSearch。