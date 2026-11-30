---
layout: default
title: SLO
parent: 应用程序性能监控
grand_parent: 可观测性工作区应用程序
nav_order: 60
has_children: false
redirect_from:
  - /observing-your-data/slo/
---

# 服务级别目标
**3.7 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

服务级别目标（SLO）让您定义服务的可用性和延迟目标，将支持的记录和告警规则部署到与 Prometheus 兼容的规则器，并从 OpenSearch Dashboards 中的专用视图跟踪应用程序健康状况、错误预算和预算消耗率（燃尽率）。

SLO 整合了来自 OpenSearch 监控器和 Prometheus 告警规则的告警，因此您可以跨数据源监控服务健康状况，而无需在工具之间切换。

当您创建 SLO 时，OpenSearch Dashboards 根据您的配置生成 Prometheus 记录和告警规则，并将它们部署到您的 Prometheus 兼容规则器。规则跟踪每个目标的健康状况、达成情况和剩余错误预算。

下表定义了 SLO 和 SLI 术语。

| 术语 | 定义 |
| :--- | :--- |
| 服务级别指标（SLI） | 服务性能的定量测量，例如可用性或延迟。支持的 SLI 类型有 `availability`、`latency_threshold` 和 `custom`。 |
| 服务级别目标（SLO） | 一个或多个 SLI 的目标达成级别，在单个时间窗口内评估。每个 SLO 包含一个或多个目标。 |
| 目标 | SLI 的目标值，表示为 `0.5` 到 `0.99999` 之间的小数（例如，`0.999`）。每个目标生成自己的记录和告警规则集。 |
| 时间窗口 | 评估 SLO 的滚动周期（例如，`7d`、`28d`、`30d`）。尚不支持日历窗口。 |
| 错误预算 | 时间窗口内允许的失败事件比例。当错误预算降至零以下时，目标被违反。 |
| 燃尽率 | 相对于时间窗口消耗错误预算的速率。用于在不同严重性级别触发告警。 |
| SLO 模式 | 控制告警是否活跃。在 `active` 模式下，记录和告警规则都会部署。在 `shadow` 模式下，仅部署记录规则，这对于在启用告警之前验证 SLO 很有用。 |
| 数据源 | SLO 使用的 `DirectQuery` Prometheus 连接。每个 SLO 绑定到单个数据源。 |
| 工作区 | SLO 所属的 OpenSearch Dashboards 工作区。每个工作区都有自己的 SLO 和规则器命名空间集。 |

## 先决条件

在使用 SLO 之前，请完成以下设置步骤。

### 启用功能

SLO 默认情况下是禁用的。要启用它们，请将以下设置添加到 `opensearch_dashboards.yml`：

```yaml
workspace.enabled: true
explore.enabled: true
explore.discoverTraces.enabled: true
observability.slo.enabled: true
```
{% include copy.html %}

然后重启 OpenSearch Dashboards。

### 可观测性工作区

SLO 功能在可观测性[工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)中可用。要创建工作区，请按照以下步骤操作：

1. 导航到 OpenSearch Dashboards 主页。
2. 选择 **Create workspace**。
3. 输入工作区名称。
4. 选择 **Observability** 用例。
5. 选择 **Create workspace**。

### Prometheus 兼容规则器

SLO 通过 `DirectQuery` 资源代理将记录和告警规则部署到与 Prometheus 兼容的规则器（Cortex 或 Grafana Mimir）。规则器必须支持以下 API 端点：

- `POST /api/v1/rules/{namespace}` -- 创建或更新规则组。
- `DELETE /api/v1/rules/{namespace}/{groupName}` -- 删除规则组。

给定工作区的规则组被写入命名空间 `slo-generated-<workspace-id>`。租户标识（例如，`X-Scope-OrgID`）在 [Prometheus 连接器]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)设置中配置。

### 数据源

每个 SLO 绑定到单个数据源，该数据源必须是已注册的 `DirectQuery` Prometheus 连接。有关配置 Prometheus 数据源的信息，请参阅[将 Prometheus 连接到 OpenSearch]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)。

### 数据先决条件

SLI 定义确定规则器必须能够查询的数据：

- **可用性和延迟阈值 SLI** 要求配置的后端中存在命名的 Prometheus 计数器或直方图指标。应用程序性能监控（APM）服务模板期望由 [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) 生成的基于跨度的速率、错误、持续时间（RED）指标。OpenTelemetry（OTel）语义约定模板期望相应的 HTTP、RPC、数据库客户端、消息传递或生成式 AI 指标。
- **自定义 SLI** 要求您的 PromQL 表达式能够成功针对后端进行评估。

## 访问 SLO

要访问 SLO，请从主页选择您的可观测性工作区，或者如果您没有工作区，请创建一个（请参阅[可观测性工作区](#可观测性工作区)）。然后，在左侧导航中，选择 **Application performance** > **SLOs**。


## 创建 SLO

要创建 SLO，请按照以下步骤操作：

1. 在 **SLOs** 视图中，选择 **Create SLO**。
2. 选择模板。模板分为以下类别：
   - **APM 服务 SLO**：基于来自 [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) 的 RED 指标的 SLI。模板包括 **APM 服务可用性**、**APM 服务延迟**、**APM 依赖可用性**和 **APM 依赖延迟**。
   - **OTel 语义约定指标**：基于标准 OTel 指标的 SLI。模板包括 **HTTP 可用性**、**HTTP 延迟**、**RPC/gRPC 可用性**、**RPC/gRPC 延迟**、**数据库客户端延迟**、**消息处理延迟**和 **GenAI 调用可用性**。
   - **自定义**：用于自定义 PromQL 表达式的空白 **自定义 PromQL** 模板。
3. 在向导中配置 SLO。向导包含以下部分：
   - **标识**：唯一名称、描述和数据源（已注册的 DirectQuery Prometheus 连接）。
   - **窗口和模式**：滚动窗口（例如，`28d`）和可选的影子模式，该模式部署记录规则而不告警。
   - **服务和所有者**：服务名称和所有者团队。
   - **SLI**：对于预构建模板，SLI 类型和指标是预配置的。您可以选择添加维度（标签过滤器）以缩小查询范围。对于 **自定义 PromQL** 模板，您提供自己的 PromQL 表达式——要么是单独的良好事件和总事件查询，要么是单个预计算的错误率查询。
   - **探测 SLI**：在可配置的回溯期（`1h`、`24h` 或 `7d`）内针对 Prometheus 后端测试建议的查询，以便您可以在创建 SLO 之前验证查询返回数据。
   - **目标**：一个或多个介于 `0.5` 和 `0.99999` 之间的目标值（例如，`99.9%`）。对于延迟 SLI，每个目标还设置延迟界限。
   - **高级**：燃尽率告警层级、预算警告和补充告警。
   - **排除窗口**：SLO 忽略测量的时间段（例如，维护窗口或部署冻结）。
   - **标签和注释**：传播到生成的规则的可选元数据。
   - **规则预览**：将部署到规则器的记录和告警规则的只读预览。
4. 选择 **Create SLO**。规则被验证并部署到规则器。如果规则器拒绝规则，则显示错误，并且不保存 SLO。

## 监控 SLO

**SLOs** 列表显示每个 SLO 的当前状态、达成百分比、剩余错误预算和迷你图。


下表描述了 SLO 状态。

| 状态 | 描述 |
| :--- | :--- |
| `ok` | 所有目标都高于目标值。 |
| `warning` | 至少有一个目标的预算消耗速度快于预期。 |
| `breached` | 至少有一个目标已耗尽其错误预算。 |
| `no_data` | SLI 查询在评估窗口中未返回数据。 |
| `stale` | 最新的数据样本比预期的要旧，这可能表明数据源连接存在问题。 |
| `disabled` | SLO 已被禁用。 |
| `rules_missing` | 规则器上不存在预期的记录规则。 |

要查看特定 SLO 的详细信息，请在列表中选择它。详细信息页面显示每个目标的达成情况、剩余错误预算、预算消耗率以及已部署的记录和告警规则。

## 编辑 SLO

要更新 SLO，请在列表中选择 SLO 并选择 **Edit**。仅更新您更改的字段。成功更新后，规则组将重新生成并重新部署到规则器。

您还可以在不编辑完整配置的情况下更改 SLO 模式：

- **禁用**：从规则器中删除规则组并停止告警。
- **启用**：重新部署规则组并恢复状态计算。
- **影子模式**：保留记录规则但停止告警。在启用告警之前，使用此模式验证新的 SLO。

## 删除 SLO

要删除 SLO，请从列表中选择它，然后从详细信息页面或行操作菜单中选择 **Delete**。关联的规则组将从规则器中删除，并且 SLO 配置将被删除。

如果 SLO 与其他 SLO 共享记录规则（当启用规则去重时），则仅释放引用。共享规则在宽限期（默认为 24 小时）后自动删除。

## 配置设置

下表列出了 SLO 配置设置。

| 设置 | 默认值 | 描述 |
| :--- | :--- | :--- |
| `observability.slo.enabled` | `false` | 启用 SLO。需要重启 OpenSearch Dashboards。 |
| `observability.slo.ruleDedup.enabled` | `true` | 允许使用相同查询的多个 SLO 在规则器上共享一组记录规则，从而减少重复评估。 |
| `observability.slo.reconciler.enabled` | `true` | 启用自动清理不再被任何 SLO 引用的共享记录规则。 |
| `observability.slo.reconciler.intervalMs` | `300000`（5 分钟） | 清理过程运行的频率，以毫秒为单位。 |
| `observability.slo.reconciler.graceMs` | `86400000`（24 小时） | 在从规则器中删除规则之前，从删除对共享规则的所有引用之后等待的时间量，以毫秒为单位。 |

## 故障排除

下表描述了常见问题及其解决方案。

| 问题 | 解决方案 |
| :--- | :--- |
| 创建或更新 SLO 时，规则器返回错误。 | 错误详细信息显示在向导中。纠正根本问题（例如，身份验证失败或格式错误的 PromQL）并重新提交。 |
| SLO 显示 `rules_missing` 或 `no_data`。 | 使用详细信息页面上的 **Rule health** 操作检查规则器和 SLI 查询。使用 **Repair** 重新部署缺失的规则组。 |

## 限制

SLO 具有以下限制：

- 仅支持 Prometheus 数据源进行 SLI 评估。
- 仅支持单个 SLI。尚不支持组合多个 SLO 的复合 SLO。
- 仅支持滚动时间窗口。尚不支持日历窗口（`week`、`month`、`quarter`）。
- 仅支持多窗口多燃尽率（MWMBR）告警策略。
- 可以配置排除窗口，但尚未评估。

## 相关文档

- [应用程序性能监控]({{site.url}}{{site.baseurl}}/observing-your-data/apm/)
- [告警]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/)
