---
layout: default
title: 索引操作
nav_order: 5
redirect_from:
  - /dashboards/im-dashboards/index-management/
  - /dashboards/admin-ui-index/index-management/
---

# 索引操作

索引是 OpenSearch 中数据存储的基本单元。在索引的生命周期中，您创建它、检查其设置和统计信息、在更改静态设置时关闭它、重新打开它，并最终删除它。您可以使用[核心索引 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/core-index-apis/) 或从 OpenSearch Dashboards 中的**索引管理**页面执行这些操作中的每一个。

有关维护操作（例如刷新、刷写、强制合并、收缩和拆分）的信息，请参阅[索引维护]({{site.url}}{{site.baseurl}}/im-plugin/index-maintenance/)。

## 创建索引

您可以让 OpenSearch 在您将第一个文档索引到索引时隐式创建索引，或者您可以显式创建索引，以便从一开始就控制其映射和设置。当您需要特定数量的分片、自定义刷新间隔或与动态推断的字段映射不同的映射时，请显式创建索引。

以下请求创建一个具有两个主分片、一个副本以及 `timestamp` 字段的 `date` 映射的索引：

```json
PUT /logs-2026
{
  "settings": {
    "index": {
      "number_of_shards": 2,
      "number_of_replicas": 1
    }
  },
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "message": { "type": "text" }
    }
  }
}
```
{% include copy-curl.html %}

有关所有可用的设置和映射，请参阅[创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/)。要将相同的设置和映射应用于名称与模式匹配的每个索引，请使用[索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/)。

### 索引命名限制

OpenSearch 索引具有以下命名限制：

- 所有字母必须小写。
- 索引名称不能以下划线（`_`）或连字符（`-`）开头。
- 索引名称不能包含空格、逗号或以下字符：

  `:`、`"`、`*`、`+`、`/`、`\`、`|`、`?`、`#`、`>`或`<`

以句点（`.`）开头的名称保留给 OpenSearch 系统索引。

## 查看索引信息

要检索索引的设置、映射和别名，请使用 [Get Index API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-index/)：

```json
GET /logs-2026
```
{% include copy-curl.html %}

要检查索引是否存在而不检索它，请使用 [Index Exists]({{site.url}}{{site.baseurl}}/api-reference/index-apis/exists/)。要将别名、数据流或通配符表达式解析为它所涵盖的具体索引，请使用 [Resolve Index]({{site.url}}{{site.baseurl}}/api-reference/index-apis/resolve-index/)。有关文档计数、存储大小和每个操作指标，请使用 [Index Stats]({{site.url}}{{site.baseurl}}/api-reference/index-apis/stats/)。

## 关闭和打开索引

关闭的索引拒绝读写请求并释放其分片正在使用的内存，但其数据仍保留在磁盘上。当您需要更改只能在关闭的索引上更新的静态设置时，或者当您想保留不再查询的索引而不支付其内存成本时，请关闭索引。

要关闭索引，请使用 [Close Index API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/close-index/)：

```json
POST /logs-2026/_close
```
{% include copy-curl.html %}

要使索引再次可用，请使用 [Open Index API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/open-index/)：

```json
POST /logs-2026/_open
```
{% include copy-curl.html %}

有关需要关闭索引的设置列表，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

## 删除索引

删除索引会删除其文档、分片和元数据。使用 [Delete Index API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index/)：

```json
DELETE /logs-2026
```
{% include copy-curl.html %}

除非您从[快照]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/index/)恢复，否则无法恢复已删除的索引。
{: .warning}

要按计划而不是手动删除索引，请定义一个带有 `delete` 操作的 [Index State Management 策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)。

## OpenSearch Dashboards 中的索引操作

要导航到**索引管理**页面，请在顶部菜单上转到**管理 > 索引管理**。**索引**页面列出了集群中的索引，并提供有关每个索引的以下信息。

| 列 | 描述 |
| :--- | :--- |
| **索引** | 索引的名称。 |
| **健康** | 索引的复制状态：绿色（所有主分片和副本分片都已分配）、黄色（至少一个副本分片未分配）或红色（至少一个主分片未分配）。 |
| **由策略管理** | 索引状态管理策略是否直接或通过别名应用于索引。 |
| **状态** | 索引是打开还是关闭。 |
| **总大小** | 索引在所有主分片和副本分片上使用的存储。 |
| **主分片大小** | 索引在所有主分片上使用的存储。 |
| **总文档数** | 索引中的文档数量。 |
| **已删除文档** | 从索引中删除的文档数量。 |
| **主分片数** | 主分片的数量。 |
| **副本数** | 每个主分片的副本分片数量。 |

由于列表可以跨越多个页面，请使用搜索框按名称查找索引。

以下图像显示了**索引**页面。

![索引页面]({{site.url}}{{site.baseurl}}/images/admin-ui-index/indexes-list.png)

### 查看索引详细信息

1. 在**索引管理**中，选择**索引**。
1. 在**索引**列中选择索引名称。

索引页面显示一个**概述**面板，其中包含索引的指标，以及您可以编辑的**设置**、**映射**和**别名**选项卡。要返回列表，请在面包屑导航中选择**索引**。

### 创建索引

1. 在**索引管理**中，选择**索引**，然后选择**创建索引**。
1. 在**定义索引**中，输入索引名称。可选地，为索引选择现有别名或输入新别名的名称以创建。
1. 在**索引设置**中，输入主分片数、副本数和刷新间隔。默认刷新间隔为 `1s`。要将其他设置作为平面 JSON 对象提供，请展开**高级设置**。有关可用选项，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。
1. 在**索引映射**中，定义文档中的字段。选择**可视化编辑器**以逐个添加字段，或选择 **JSON 编辑器**以粘贴现有映射。在可视化编辑器中，选择**添加新字段**或**添加新对象**，输入字段名称，然后选择字段类型。对于对象字段，选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/plus-icon.png" class="inline-icon" alt="plus icon"/>{:/}（加号）图标以添加嵌套字段。此面板是可选的；如果将其留空，OpenSearch 会从您索引的第一个文档推断映射。
1. 选择**创建**。您指定的任何新别名都会与索引一起创建。

要创建[仅追加索引]({{site.url}}{{site.baseurl}}/im-plugin/append-only-index/)，请在创建索引之前在**高级设置**中添加以下设置：

```json
"index.append_only.enabled": "true"
```
{% include copy.html %}

索引创建后无法转换为或从仅追加索引转换。
{: .warning}

### 编辑索引

1. 在**索引管理**中，选择**索引**。
1. 在**索引**列中选择索引名称。
1. 选择要更改的选项卡：

   - 要更改副本数或刷新间隔，请选择**设置**。要将其他设置作为平面 JSON 对象提供，请展开**高级设置**。您不能更改现有索引的主分片数；要更改它，请改为[收缩]({{site.url}}{{site.baseurl}}/im-plugin/index-maintenance/#shrinking-an-index-1)或[拆分]({{site.url}}{{site.baseurl}}/im-plugin/index-maintenance/#splitting-an-index-1)索引。
   - 要添加字段或对象，请选择**映射**。您不能更改现有字段的名称或类型。
   - 要添加别名、选择现有别名或删除别名，请选择**别名**。要删除别名，请选择其名称旁边的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="cross icon"/>{:/}（叉号）图标。

1. 选择**保存**。

### 关闭索引

1. 在**索引管理**中，选择**索引**。
1. 选择要关闭的每个索引旁边的复选框。
1. 选择**操作**，然后选择**关闭**。
1. 在确认对话框中输入 `close`，然后选择**关闭**。

### 打开索引

1. 在**索引管理**中，选择**索引**。
1. 选择要打开的每个关闭索引旁边的复选框。
1. 选择**操作**，然后选择**打开**。
1. 在确认对话框中选择**打开**。

### 删除索引

1. 在**索引管理**中，选择**索引**。
1. 选择要删除的每个索引旁边的复选框。
1. 选择**操作**，然后选择**删除**。
1. 在确认对话框中输入 `delete`，然后选择**删除**。

### 应用策略

要从索引列表将索引状态管理策略附加到索引：

1. 在**索引管理**中，选择**索引**。
1. 选择您希望策略管理的每个索引旁边的复选框。
1. 选择**操作**，然后选择**应用策略**。
1. 从**策略 ID** 中选择一个策略。将显示策略的预览。
1. 如果策略包含 `rollover` 操作，请在**滚动别名**中输入现有别名。
1. 选择**应用**。

有关更多信息，请参阅[托管索引]({{site.url}}{{site.baseurl}}/im-plugin/ism/managedindexes/)。

### 权限和错误报告

权限通过[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)和操作组在 API 级别强制执行。OpenSearch Dashboards 不添加单独的权限控制层：如果您有权访问**索引管理**页面，则可以查看它们，如果您有权调用相应的 API，则可以完成操作。

立即失败的操作会在界面中报告错误。对于运行时间较长的操作，当发生故障时会报告故障。您还可以在索引列表的**状态**列中检查操作的状态。有关更多信息，请参阅[检查长时间运行操作的状态]({{site.url}}{{site.baseurl}}/im-plugin/index-maintenance/#checking-the-status-of-long-running-operations)。

## 相关文档

- [添加和管理您的数据]({{site.url}}{{site.baseurl}}/getting-started/manage-data/)
- [核心索引 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/core-index-apis/)
- [索引维护]({{site.url}}{{site.baseurl}}/im-plugin/index-maintenance/)
- [索引状态管理]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)
