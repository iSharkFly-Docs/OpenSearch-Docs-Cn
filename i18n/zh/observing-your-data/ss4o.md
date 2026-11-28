---
layout: default
title: 简单可观测性架构
nav_order: 120
redirect_from:
- /observing-your-data/ssfo/ 
---

# 简单可观测性架构
引入于 2.6 版本
{: .label .label-purple }

[可观测性]({{site.url}}{{site.baseurl}}/observing-your-data/index/)是一系列插件和应用程序的集合，让你能够使用管道处理语言 (PPL) 来探索和查询存储在 OpenSearch 中的数据，从而可视化数据驱动的事件。[简单可观测性架构](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability)使用架构约定 `ss4o`，是一种符合通用和统一可观测性架构的标准化方案。有了该架构，可观测性工具可以摄取、自动提取和聚合数据并创建自定义仪表板，使在更高层次上理解系统变得更加容易。

简单可观测性架构受到 [OpenTelemetry](https://opentelemetry.io/docs/) 和 Elastic Common Schema (ECS) 的启发，并使用 Amazon Elastic Container Service ([Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_cwe_events.html)) 事件日志和 OpenTelemetry (OTel) 元数据。

告警将在未来版本中支持。
{: .note }

## 用例

简单可观测性架构的用例包括：

* 从不同数据类型摄取可观测性数据。
* 从不可转移的专有配置转向整合的、可共享的可观测性解决方案，允许用户摄取和显示来自任何类型提供商的任何类型遥测数据的分析。
* 使仪表板符合架构以与数据结构保持一致，以便你可以以有效表示数据的方式设计和组织仪表板组件和可视化。

Data Prepper 符合指标架构，并将逐步支持链路追踪和日志。Data Prepper 的[链路追踪映射]({{site.url}}{{site.baseurl}}/data-prepper/common-use-cases/trace-analytics/)目前以不同于 `ss4o` 链路追踪的方式提供 `service-map` 数据。为了使链路追踪映射与可观测性兼容，它将与 `ss4o` 链路追踪架构集成，并将 `service-map` 作为丰富字段引入。
{: .note }

## 链路追踪和指标

链路追踪和指标的架构定义由可观测性插件定义和支持。这些架构定义包括：

- 索引结构（映射）。
- [索引命名约定](https://github.com/opensearch-project/observability/issues/1405)。
- 用于执行和验证结构的 JSON 架构。
- 用于添加预配置仪表板和资产的[集成](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/3412)功能。
