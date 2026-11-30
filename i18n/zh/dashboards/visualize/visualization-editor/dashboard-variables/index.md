---
layout: default
title: 仪表板变量
has_children: true
has_toc: false
nav_order: 100
parent: 使用查询创建可视化
grand_parent: 构建数据可视化
redirect_from:
  - /dashboards/visualize/visualization-editor/dashboard-variables/
---

# 仪表板变量
**3.7 版本引入**
{: .label .label-purple }

仪表板变量是可重用的值，您可以在[可视化编辑器]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/)查询中引用它们。使用变量进行过滤、指标、维度、间隔、字段、聚合以及任何其他查询参数，无需在数据视图之间切换时手动编辑 PPL 或 PromQL 查询。

仪表板变量仅在**可观测性**工作区中可用。要使用仪表板变量，如果您还没有可观测性工作区，请创建一个。有关更多信息，请参阅 [OpenSearch Dashboards 工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)。
{: .note}

使用仪表板变量可以：

- 无需编辑可视化即可更改查询参数。
- 一次定义值并在多个可视化中引用它们。
- 当变量值更改时自动更新可视化。
- 使用依赖变量创建级联过滤器。
- 动态控制分组、聚合和时间间隔。

## 变量类型

OpenSearch Dashboards 支持以下变量类型：

- **查询变量**：选项使用管道处理语言（PPL）或 Prometheus 查询语言（PromQL）查询从数据源动态获取。当值随时间变化或依赖于底层数据时使用查询变量，例如日志中的服务名称或指标中的可用区域。对于 Prometheus 数据连接，您可以从 PromQL 查询类型（标签名称、标签值、指标或系列）构建查询，而不是编写原始查询。有关更多信息，请参阅[使用 PromQL 查询变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/managing-variables/#using-a-promql-query-variable)。

- **自定义变量**：选项作为静态列表手动定义。对于预定义的类别（如环境类型 `dev`、`staging`、`prod`）或固定状态码，使用自定义变量。

- **文本变量**：您在变量栏中输入的单个值。对于无法提前列出的值（如搜索词或阈值），使用文本变量。

## 变量语法

您可以使用 `$variableName` 或 `${variableName}` 语法在查询中引用变量：

```sql
source=logs | where service='${service}' | stats count() by region
```
{% include copy.html %}

当您在仪表板中更改变量的值时，引用该变量的所有可视化会自动使用新值刷新。

## 启用仪表板变量

除了[启用工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace/#enabling-workspaces)外，还要将以下设置添加到您的 `opensearch_dashboards.yml` 文件中：

```yaml
explore.enabled: true
```
{% include copy.html %}

重新启动 OpenSearch Dashboards 以使更改生效。

## 创建和使用仪表板变量

以下教程使用 OpenSearch Dashboards 示例 Web 日志数据集创建变量并在可视化中使用它。

### 步骤 1：创建工作区

1. 导航到 OpenSearch Dashboards 主页。
1. 选择**创建工作区**。
1. 输入工作区名称（例如 `My Observability`）。
1. 在**用例和功能**部分，保持选中**可观测性**。
1. 选择**创建工作区**。

有关更多信息，请参阅[创建工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/create-workspace/)。

### 步骤 2：设置示例数据

在工作区中，导航到**管理工作区** > **示例数据**，并为 Web 日志数据集选择**添加数据**。添加示例数据还会创建 `opensearch_dashboards_sample_data_logs` 索引模式。

### 步骤 3：创建变量

1. 在左侧导航中选择**仪表板**。
1. 选择**创建仪表板**。
1. 通过输入标题（例如 `Log Analysis`）并选择**保存**来保存仪表板。保存会将仪表板切换到查看模式。
1. 打开**编辑**切换。
1. 在仪表板顶部，选择**添加变量**。
1. 在**名称**字段中，输入 `extension`。
1. 在**类型**下拉列表中，保持选中**查询**。
1. 在**查询选项**部分，选择**打开变量编辑器**。
1. 保持查询语言设置为 **PPL**。验证所选数据集是 `opensearch_dashboards_sample_data_logs`。要选择不同的数据集，请选择数据集名称。
1. 输入以下查询：

   ```sql
   source=opensearch_dashboards_sample_data_logs | stats count() by extension | fields extension
   ```
   {% include copy.html %}

1. 要验证结果，请选择**预览**。预览显示 `css`、`deb`、`gz`、`rpm`、`zip` 以及没有文件扩展名的文档的空值。
1. 在**值字段**下拉列表中，验证已选择 `extension`。预览会自动填写此字段。
1. 选择**应用**以保存查询并关闭编辑器。
1. 选择**添加变量**以保存。

`extension` 变量现在出现在仪表板顶部，带有一个下拉列表。

有关更多信息，请参阅[管理仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/managing-variables/)。

### 步骤 4：在可视化中使用变量

1. 在仪表板中，选择**新建**。
1. 选择**添加可视化**以打开可视化编辑器。
1. 在查询编辑器中，输入以下引用 `$extension` 变量的 PPL 查询：

   ```sql
   | where extension='$extension' | stats count() by response
   ```
   {% include copy.html %}

1. 在编辑器顶部的 `extension` 下拉列表中，选择一个值（例如 `css`）。
1. 选择**更新**以运行查询。

可视化显示按所选扩展名过滤的响应码分布，如下图所示。

![显示按所选扩展名值过滤的响应码条形图的可视化编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/variable-visualization-result.png)

当您在下拉列表中更改 `extension` 值时，可视化会自动更新以反映新选择。

如果没有显示结果，请使用右上角的[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)扩展时间范围（例如**最近 90 天**）。
{: .tip}

有关更多信息，请参阅[使用仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/using-variables/)。

## 变量存储

变量作为 OpenSearch 中仪表板保存对象的一部分存储。每个仪表板独立维护自己的变量集。

仪表板保存对象中的 `variablesJSON` 属性包含变量配置：

```typescript
{
  type: "dashboard",
  id: "dashboard-id",
  attributes: {
    title: "My Dashboard",
    variablesJSON: "{\"variables\":[...]}"
  }
}
```
{% include copy.html %}

变量配置包括以下组件：

- 元数据（名称、标签、描述、类型）。
- 选项（查询类型的查询定义或自定义类型的自定义值）。
- 设置（多选、"全部"选项、排序顺序、可见性）。
- 当前值（每个变量的选定值）。

当前变量值也同步到仪表板 URL，因此您可以：

- 共享预选特定过滤值的仪表板。
- 收藏具有所需变量状态的仪表板。
- 在页面刷新后保持变量选择。

## 相关文档

- [管理仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/managing-variables/)
- [使用仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/using-variables/)
- [使用查询创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/)
- [OpenSearch Dashboards 工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/)
