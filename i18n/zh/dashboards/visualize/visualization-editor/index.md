---
layout: default
title: 使用查询创建可视化
nav_order: 50
parent: 构建数据可视化
grand_parent: OpenSearch Dashboards
has_children: true
has_toc: false
redirect_from:
  - /dashboards/visualize/visualization-editor/
---

# 使用查询创建可视化

_可视化编辑器_允许您通过编写[管道处理语言（PPL）]({{site.url}}{{site.baseurl}}/sql-and-ppl/ppl/)或 Prometheus 查询语言（PromQL）查询来创建可视化。编辑器会自动将查询结果字段映射到图表坐标轴，并根据数据的形状建议图表类型。要从仪表板打开可视化编辑器，请选择**新建** > **添加可视化**。

## 先决条件

在使用可视化编辑器之前，OpenSearch Dashboards 管理员必须完成以下设置步骤。

### 步骤 1：启用必需的设置

除了[启用工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace/#enabling-workspaces)外，还要将以下设置添加到您的 `opensearch_dashboards.yml` 文件中：

```yaml
explore.enabled: true
```
{% include copy.html %}

更新配置文件后，重新启动 OpenSearch Dashboards 以使更改生效。

### 步骤 2：创建工作区

可视化编辑器需要工作区。如果启用了已保存对象权限，只有仪表板管理员可以创建工作区，其他用户必须由其所有者添加到现有工作区。有关更多信息，请参阅[配置仪表板管理员]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#configuring-dashboard-administrators)。

要创建工作区，请按照以下步骤操作：

1. 导航到 OpenSearch Dashboards 主页。
1. 选择**创建工作区**。
1. 输入工作区名称。
1. 选择**分析（所有功能）**用例。
1. 选择**创建工作区**。

有关更多信息，请参阅[创建工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/create-workspace/)。

### 步骤 3：配置数据源

可视化编辑器需要与您的工作区关联的数据集：

- 对于 PPL，配置索引模式：
    1. 在工作区内，转到**索引模式**（在**管理**中）。
    1. 选择**创建索引模式**。
    1. 输入索引名称（例如，`opensearch_dashboards_sample_data_logs`）。
    1. 选择**下一步**。
    1. 选择时间字段（例如，`@timestamp`）。
    1. 选择**创建索引模式**。

    有关更多信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

- 对于 PromQL（Prometheus 数据源），为您的工作区配置 Prometheus 数据源连接。有关更多信息，请参阅[将 Prometheus 连接到 OpenSearch]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)。

### 步骤 4（可选）：安装示例数据

本文档中的示例使用 OpenSearch Dashboards 示例数据集。要安装示例数据集，请按照以下步骤操作：

1. 在左侧导航中，展开**管理工作区**并选择**示例数据**。
1. 在**示例日志数据**图块中选择**添加数据**按钮以及您想要添加的任何其他数据。本节中的示例使用示例日志数据。

有关更多信息，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

## 导航可视化编辑器 UI

下图显示了可视化编辑器的主要组件。

![带有标注的可视化编辑器界面]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/visualization-editor-overview.png){: width="100%" }

- _时间过滤器_（A）选择查询结果的时间范围。
- _更新按钮_（B）运行或刷新查询。
- _查询编辑器_（C）包含查询文本或，对于 PromQL，查询构建器。
- _已保存查询_下拉列表（D）保存和加载可重用的查询。
- _配置面板_（E）包含图表类型选择器、字段映射和样式设置。

## 创建可视化

要打开可视化编辑器，请使用以下方法之一：

- 从左侧导航中，选择**资源管理器** > **日志**，然后选择**可视化**选项卡。
- 从仪表板中，选择添加面板图标，然后选择**添加可视化**。

要创建可视化，请按照以下步骤操作：

1. 从查询栏中的数据集选择器中选择数据集（例如，**opensearch_dashboards_sample_data_logs**）。
1. 在查询编辑器中编写 PPL 查询。如果您选择了数据集，请以管道字符（`|`）开始查询。否则，请使用 `source =` 显式指定源。例如，以下查询按小时计算日志事件数：

   ```sql
   source = opensearch_dashboards_sample_data_logs | stats count() by SPAN(@timestamp, 1h)
   ```
   {% include copy.html %}

   如果 `opensearch_dashboards_sample_data_logs` 已选择为数据集，您可以省略 `source`：

   ```sql
   | stats count() by SPAN(@timestamp, 1h)
   ```
   {% include copy.html %}

1. 选择**更新**或按 **Enter** 运行查询。
1. 编辑器会根据您的查询结果自动选择图表类型并将字段映射到坐标轴。要更改图表类型，请使用**可视化类型**下拉列表。
1. 要自定义字段映射，请使用**字段**面板。

## 使用仪表板变量

您可以使用仪表板变量创建动态、交互式可视化。变量允许您在过滤器值、指标、时间间隔和聚合函数之间切换，而无需编辑查询。使用 `$variableName` 或 `${variableName}` 语法在 PPL 或 PromQL 查询中引用变量。

有关更多信息，请参阅[仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/)。

## 保存可视化

要保存可视化，请选择**保存**（如果您从仪表板打开编辑器，则选择**保存并返回**）。输入可视化的名称并选择**保存**。

如果您从仪表板打开可视化编辑器，保存后可视化会自动添加到该仪表板。如果您从**资源管理器** > **日志**创建可视化，请先保存它，然后手动将其添加到仪表板。

## 保存和重用查询

要保存 PPL 查询以供重用，请选择**已保存查询** > **保存查询**。在对话框中，配置以下选项。

| 选项 | 描述 |
| --- | --- |
| **另存为新查询** | 选中后，将查询保存为新条目，而不是覆盖现有条目。 |
| **名称** | 已保存查询的名称。 |
| **描述** | 查询的可选描述。 |
| **包含过滤器** | 启用后，将当前应用的过滤器与查询一起保存。 |
| **包含时间过滤器** | 启用后，将当前时间范围与查询一起保存。 |

选择**保存更改**以保存查询。

要加载先前保存的查询，请选择**已保存查询** > **打开查询**，然后从列表中选择查询并选择**打开查询**按钮。保存的查询将加载到查询编辑器中。

## 可视化类型

有关支持的图表类型及其预期数据形状的列表，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/viz-types/)。

## 配置可视化

共享配置选项（字段、拆分、坐标轴、工具提示、图例、阈值等）适用于多种可视化类型。有关详细信息，请参阅[在可视化编辑器中配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/configuring-visualizations/)。

## 查询面板

使用查询面板选择查询语言和数据集、编写或构建查询并运行它以生成可视化。查询面板支持 PPL、PromQL 和（启用后）SQL。对于 PromQL，查询面板还提供**构建器**和**代码**模式、多个查询行以及每个查询和共享查询选项。

有关详细信息，请参阅[查询面板]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/query-panel/)。

## 数据转换

数据转换在渲染可视化之前修改查询结果。使用转换来重塑、过滤、排序、计算或汇总数据，而不更改原始查询。有关详细信息，请参阅[数据转换]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/data-transformation/)。

## 相关文档

- [PPL]({{site.url}}{{site.baseurl}}/sql-and-ppl/ppl/)
- [仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/)
- [创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)
- [索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)
- [将 Prometheus 连接到 OpenSearch]({{site.url}}{{site.baseurl}}/dashboards/management/connect-prometheus/)
