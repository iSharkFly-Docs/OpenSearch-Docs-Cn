---
layout: default
title: 使用仪表板变量
parent: 仪表板变量
grand_parent: 使用查询创建可视化
great_grand_parent: 构建数据可视化
nav_order: 20
---

# 使用仪表板变量

您可以在可视化编辑器的查询中引用仪表板变量，以创建动态、交互式的仪表板。

## 变量语法

仪表板变量可以使用以下语法选项在查询中引用。

### 基本语法

大多数情况下使用 `$variableName`：

```sql
source=logs | where service='$service' | stats count() by region
```
{% include copy.html %}

### 大括号语法

当变量名后面跟着其他字符且没有空格时，使用 `${variableName}`：

```sql
source = logs | where ${env}_level = "error"
```
{% include copy.html %}

大括号语法确保变量名被正确分隔。没有大括号，`$env_level` 会被解释为名为 `env_level` 的变量，而不是 `env`。

## 在查询中使用变量

仪表板变量支持管道处理语言（PPL）和 Prometheus 查询语言（PromQL）。以下示例使用 PPL。

#### 用于过滤的单值变量

以下查询按单值变量过滤日志：

```sql
source=logs | where service='$service' | stats count() by status_code
```
{% include copy.html %}

当 `service` 设置为 `api` 时，查询解析为：

```sql
source=logs | where service='api' | stats count() by status_code
```

#### 用于过滤的多值变量

以下查询按多值变量过滤日志：

```sql
source=logs | where region IN $region | stats count() by service
```
{% include copy.html %}

当 `region` 选择了多个值（`us-east`、`us-west`）时，查询解析为：

```sql
source=logs | where region IN ('us-east', 'us-west') | stats count() by service
```

#### 带数字的多值变量

当查询变量的选项被检测为数值或布尔值时，多值格式化不带引号：

```sql
source=logs | where status_code IN $status | stats count()
```
{% include copy.html %}

当 `status` 选择了多个数值时，查询解析为：

```sql
source=logs | where status_code IN (200, 404, 500) | stats count()
```

#### 用于分组维度的变量

以下查询使用变量控制分组维度：

```sql
source=logs | stats count() by `$group_by`
```
{% include copy.html %}

当 `group_by` 设置为 `region` 时，查询解析为：

```sql
source=logs | stats count() by region
```

#### 用于时间间隔的变量

以下查询使用变量控制时间间隔：

```sql
source=logs | stats count() by span(timestamp, $interval)
```
{% include copy.html %}

当 `interval` 设置为 `5m` 时，查询解析为：

```sql
source=logs | stats count() by span(timestamp, 5m)
```

#### 用于指标计算的变量

以下查询使用变量控制计算哪个指标：

```sql
source=metrics | stats avg($metric) by service
```
{% include copy.html %}

当 `metric` 设置为 `response_time` 时，查询解析为：

```sql
source=metrics | stats avg(response_time) by service
```

### 多值变量格式化

当变量允许多选时，值会根据查询语言自动格式化。

<table>
  <thead>
    <tr>
      <th>查询语言</th>
      <th>字符串值</th>
      <th>数值或布尔值</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PPL</td>
      <td><code>('value1', 'value2')</code></td>
      <td><code>(123, 456)</code></td>
    </tr>
    <tr>
      <td>PromQL</td>
      <td><code>(value1|value2)</code></td>
      <td><code>(value1|value2)</code></td>
    </tr>
    <tr>
      <td>其他</td>
      <td><code>value1, value2</code></td>
      <td><code>value1, value2</code></td>
    </tr>
  </tbody>
</table>

### 自动完成建议

OpenSearch Dashboards 中的查询编辑器为仪表板变量提供自动完成建议。

1. 在查询编辑器中，输入 `$`。出现一个下拉列表，显示所有可用的仪表板变量。
1. 从列表中选择变量或继续输入以过滤，如下图所示。

   ![显示可用仪表板变量的自动完成下拉列表的查询编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/variable_autocomplete.png)
1. 按 Enter 或 Tab 插入变量。

## 在可视化中使用变量

仪表板变量与 OpenSearch Dashboards 可视化编辑器集成，当从仪表板编辑可视化时完全支持仪表板变量。

### 按变量值过滤

变量可以作为可视化中的过滤条件。与其将过滤器应用于整个仪表板，不如将变量直接嵌入 PPL 查询中，为特定面板创建目标过滤。

要按变量值过滤可视化，请按照以下步骤操作：

1. 创建 `machine_os` 变量：
   1. 在您的可观测性工作区中，在左侧导航中选择**仪表板**。
   1. 打开现有仪表板或选择**创建仪表板**创建新仪表板。如果创建新仪表板，请先通过输入标题并选择**保存**来保存它。
   1. 如果仪表板处于查看模式，请打开**编辑**切换。
   1. 在仪表板顶部，选择**添加变量**。
   1. 在**名称**字段中输入 `machine_os`，并保持**类型**设置为**查询**。在**查询选项**部分，选择**打开变量编辑器**。保持语言设置为 **PPL**，验证所选数据集是 `opensearch_dashboards_sample_data_logs`，并输入以下查询：
   
      ```sql
      | FIELDS `machine.os`
      ```
      {% include copy.html %}
   1. 选择**预览**，确保在**值预览**中看到 `win 8`、`ios` 和 `win xp` 等值。选择**应用**以保存查询，然后选择**添加变量**以保存。


1. 按变量值过滤：
   1. 通过在仪表板中选择**新建**然后选择**添加可视化**来打开新的可视化编辑器。
   1. 在时间过滤器中，选择**最近 30 天**。
   1. 在查询框中，输入以下查询：

   ```sql
   | WHERE `machine.os` = '${machine_os}' | STATS avg(memory) BY span(`@timestamp`, 1d) 
   ```
   {% include copy.html %}

   要按 `machine_os` 值过滤可视化，请在 `machine_os` 下拉列表中选择值（例如选择 `win 8`），如下图所示。

   ![显示按 machine_os 设置为 win 8 过滤的随时间变化的平均内存的可视化编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/filter_case_variable.png)
   
### 动态选择指标

使用变量控制聚合中使用的字段。这让您可以在指标（例如 `memory` 和 `bytes`）之间切换而无需编辑查询。

要动态选择指标，请按照以下步骤操作：

1. 创建 `log_metric` 变量：
   1. 在您的可观测性工作区中，在左侧导航中选择**仪表板**。
   1. 打开现有仪表板或选择**创建仪表板**创建新仪表板。如果创建新仪表板，请先通过输入标题并选择**保存**来保存它。
   1. 如果仪表板处于查看模式，请打开**编辑**切换。
   1. 在仪表板顶部，选择**添加变量**。
   1. 在**名称**中输入 `log_metric`。在**类型**中选择**自定义**。在**自定义选项**中，输入 `memory` 并按 **Enter** 添加。然后输入 `bytes` 并按 **Enter** 添加。
   1. 选择**添加变量**以保存。

1. 在可视化中使用变量：
   1. 通过在仪表板中选择**新建**然后选择**添加可视化**来打开新的可视化编辑器。
   1. 在时间过滤器中，选择**最近 30 天**。
   1. 在查询框中，输入以下查询：

      ```sql
      source=opensearch_dashboards_sample_data_logs
      | stats avg($log_metric) as avg_${log_metric} by span(`timestamp`, 1h) as timestamp, response
      ```
      {% include copy.html %}

   要在指标之间切换，请在 `log_metric` 下拉列表中选择值（例如选择 `memory` 或 `bytes`）。

   ![显示 log_metric 变量设置为 memory 的随时间变化的平均内存的可视化编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/metrics_case_variable.png)

### 动态更改时间间隔

使用变量让仪表板查看者在时间聚合间隔（例如 `1h`、`6h` 或 `1d`）之间切换而无需编辑查询。

要动态更改时间间隔，请按照以下步骤操作：

1. 创建 `interval` 变量：
   1. 在您的可观测性工作区中，在左侧导航中选择**仪表板**。
   1. 打开现有仪表板或选择**创建仪表板**创建新仪表板。如果创建新仪表板，请先通过输入标题并选择**保存**来保存它。
   1. 如果仪表板处于查看模式，请打开**编辑**切换。
   1. 在仪表板顶部，选择**添加变量**。
   1. 在**名称**中输入 `interval`。在**类型**中选择**自定义**。在**自定义选项**中，输入 `1d` 并按 **Enter** 添加。对 `12h`、`6h` 和 `1h` 重复。
   1. 选择**添加变量**以保存。

1. 在可视化中使用变量：
   1. 通过在仪表板中选择**新建**然后选择**添加可视化**来打开新的可视化编辑器。
   1. 在时间过滤器中，选择**最近 30 天**。
   1. 在查询框中，输入以下查询：

      ```sql
      source=opensearch_dashboards_sample_data_logs | stats AVG(`bytes`) as avg_bytes, MAX(`bytes`) as max_bytes by span(`timestamp`, $interval)
      ```
      {% include copy.html %}

   要在间隔之间切换，请在 `interval` 下拉列表中选择值（例如选择 `6h`）并选择**更新**。可视化反映所选的时间分桶，如下图所示。

   ![显示 interval 变量设置为 1d 的随时间变化的 avg_bytes 和 max_bytes 的可视化编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/interval_case_variable.png)

### 动态更改聚合函数

使用变量让仪表板查看者在聚合函数（例如 `avg`、`max` 或 `min`）之间切换而无需编辑查询。

要动态更改聚合函数，请按照以下步骤操作：

1. 创建 `function` 变量：
   1. 在您的可观测性工作区中，在左侧导航中选择**仪表板**。
   1. 打开现有仪表板或选择**创建仪表板**创建新仪表板。如果创建新仪表板，请先通过输入标题并选择**保存**来保存它。
   1. 如果仪表板处于查看模式，请打开**编辑**切换。
   1. 在仪表板顶部，选择**添加变量**。
   1. 在**名称**中输入 `function`。在**类型**中选择**自定义**。在**自定义选项**中，输入 `avg` 并按 **Enter** 添加。对 `max` 和 `min` 重复。
   1. 选择**添加变量**以保存。

1. 在可视化中使用变量：
   1. 通过在仪表板中选择**新建**然后选择**添加可视化**来打开新的可视化编辑器。
   1. 在时间过滤器中，选择**最近 30 天**。
   1. 在查询框中，输入以下查询：

      ```sql
      | STATS ${function}(memory) BY span(`@timestamp`, 1d)
      ```
      {% include copy.html %}

   要在函数之间切换，请在 `function` 下拉列表中选择值（例如选择 `max`）并选择**更新**。可视化反映所选的聚合函数，如下图所示。

   ![显示 function 变量设置为 avg 的随时间变化的平均内存的可视化编辑器]({{site.url}}{{site.baseurl}}/images/dashboard-variables/function_case_variable.png)

## 级联和跨面板变量

以下部分描述了高级变量用例。

### 级联变量

创建依赖变量，其中一个变量过滤另一个变量的选项。例如，首先选择区域，然后从该区域中可用的服务中选择。

创建 `region` 变量：

```sql
source=logs | dedup region | fields region
```
{% include copy.html %}

创建引用 `region` 的 `service` 变量：

```sql
source=logs | where region='$region' | dedup service | fields service
```
{% include copy.html %}

当 `region` 值更改时，`service` 变量会自动刷新其选项，仅显示所选区域中的服务。

### 跨面板过滤

使用单个变量同时过滤多个可视化。例如，创建 `service` 变量并在多个可视化编辑器中引用它。

可视化编辑器 1（按服务统计请求数）：

```sql
source=logs | where service='$service' | stats count() by status_code
```
{% include copy.html %}

可视化编辑器 2（按服务统计响应时间）：

```sql
source=metrics | where service='$service' | stats avg(response_time)
```
{% include copy.html %}

更改 `service` 变量值会同时更新两个可视化编辑器。

## 下一步

- [创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)
