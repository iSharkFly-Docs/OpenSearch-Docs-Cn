---
layout: default
title: 探索可观测性数据
nav_order: 30
---

# 探索可观测性数据

OpenSearch Dashboards 提供了两套可观测性应用程序。您使用哪一套取决于 OpenSearch Dashboards 的配置方式：

- [经典可观测性应用程序]({{site.url}}{{site.baseurl}}/observing-your-data/classic-observability-apps/) 在经典导航的 **Observability** 菜单中可用，无需额外设置。
- [可观测性工作区应用程序]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/) 在可观测性工作区中可用。要使用它们，请在 `opensearch_dashboards.yml` 中启用工作区和可观测性设置，然后创建一个可观测性工作区。有关所需设置，请参阅[先决条件]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/index/#prerequisites)。应用程序性能监控（APM）、服务级别目标（SLO）和代理监控仅在工作区中可用。

下表列出了您在每套应用程序中用于执行各项任务的应用程序。

| 任务 | 经典可观测性应用程序 | 可观测性工作区应用程序 |
|:---|:---|:---|
| 探索日志 | [事件分析]({{site.url}}{{site.baseurl}}/observing-your-data/event-analytics/) | [日志]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-logs/) |
| 探索追踪 | [追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/) | [追踪]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-traces/)、[代理监控]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/) |
| 探索指标 | [指标分析]({{site.url}}{{site.baseurl}}/observing-your-data/prometheusmetrics/) | [指标]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-metrics/) |
| 监控应用程序 | [应用程序分析]({{site.url}}{{site.baseurl}}/observing-your-data/app-analytics/) | [应用程序性能监控]({{site.url}}{{site.baseurl}}/observing-your-data/apm/)，包括[服务]({{site.url}}{{site.baseurl}}/observing-your-data/apm/services/)、[拓扑图]({{site.url}}{{site.baseurl}}/observing-your-data/apm/application-map/)和[SLO]({{site.url}}{{site.baseurl}}/observing-your-data/slo/) |
| 构建仪表板 | [运维面板]({{site.url}}{{site.baseurl}}/observing-your-data/operational-panels/) | [仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/) |

## 选择追踪工具

多个应用程序可以显示追踪数据。下表描述了每个应用程序及其可用位置。

| 应用程序 | 用于 | 可用位置 |
|:---|:---|:---|
| [追踪分析]({{site.url}}{{site.baseurl}}/observing-your-data/trace/index/) | 查看预构建的追踪和服务仪表板，包括使用 Data Prepper 或 Jaeger 采集的数据的延迟、错误率和吞吐量。 | 经典导航和可观测性工作区 |
| [追踪]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-traces/) | 搜索和过滤跨度，并将单个追踪显示为其跨度的时间线。 | 可观测性工作区 |
| [应用程序性能监控]({{site.url}}{{site.baseurl}}/observing-your-data/apm/) | 查看每个服务的速率、错误和持续时间（RED）指标以及服务依赖关系的拓扑图。 | 可观测性工作区 |
| [代理监控]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/) | 查看生成式 AI 代理的步骤、工具调用和令牌使用情况。 | 可观测性工作区 |

在可观测性工作区中，当 APM 和 Discover Traces 都启用时，APM 会替换追踪分析。有关启用每个应用程序的设置，请参阅[可观测性工作区应用程序]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/)。

有关 OpenSearch 为其处理的请求生成的追踪，请参阅[分布式追踪]({{site.url}}{{site.baseurl}}/tuning-your-cluster/monitoring/telemetry/distributed-tracing/)。

## 可视化您的数据

要与您的团队共享可视化，请将它们添加到仪表板。在经典导航中，使用[运维面板]({{site.url}}{{site.baseurl}}/observing-your-data/operational-panels/)；在可观测性工作区中，从日志页面将它们添加到[仪表板]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-logs/#adding-visualizations-to-dashboards)。要将可视化、查询和文本组合成报告和运行手册，请使用[笔记本]({{site.url}}{{site.baseurl}}/dashboards/notebooks/)，它在经典导航和可观测性工作区中都可用。
