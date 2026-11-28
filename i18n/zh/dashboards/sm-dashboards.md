---
layout: default
title: 快照管理
nav_order: 90
redirect_from:
  - /dashboards/admin-ui-index/sm-dashboards/
---

# 快照管理

[快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/index/)是集群索引和状态的备份。状态包括集群设置、节点信息、索引元数据（映射、设置、模板）和分片分配。OpenSearch Dashboards 中的快照管理 (SM) 界面提供了一个统一的解决方案，用于创建和恢复快照。

以下图像显示了界面示例。

![快照管理用户界面]({{site.url}}{{site.baseurl}}/images/dashboards/snapshots-UI.png)

## 快照用例

快照有两个主要用途：

1. 从故障中恢复

    例如，如果集群健康状态变为红色，你可能需要从快照恢复红色索引。

2. 从一个集群迁移到另一个集群

    例如，如果你要从概念验证集群迁移到生产集群，你可能需要创建前者的快照并在后者上恢复。

## 创建仓库

在创建 SM 策略之前，请为快照设置仓库。

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
2. 在左侧面板中，在 **快照管理** 下，选择 **仓库**。
3. 选择 **创建仓库** 按钮。
4. 输入仓库名称、类型和位置。
5. （可选）选择 **高级设置** 并以 JSON 对象形式输入此仓库的其他设置。
#### 示例
```json
    {
        "chunk_size": null,
        "compress": false,
        "max_restore_bytes_per_sec": "40m",
        "max_snapshot_bytes_per_sec": "40m",
        "readonly": false
    }
```
6. 选择 **添加** 按钮。

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/star-icon.png" class="inline-icon" alt="星标图标"/>{:/} **注意：** 如果你需要自动创建快照，可以使用快照策略。
{: .note purple}

## 删除仓库

要删除快照仓库配置，请从 **仓库** 列表中选择仓库，然后选择 **删除** 按钮。

## 创建 SM 策略

创建 SM 策略以设置自动快照。SM 策略定义自动快照创建计划和可选的自动删除计划。

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照策略**。
1. 选择 **创建策略** 按钮。
1. 在 **策略设置** 部分：
    1. 输入策略名称。
    1. （可选）输入策略描述。
1. 在 **源和目标** 部分：
    1. 以列表或索引模式形式选择或输入源索引。
    1. 为快照选择仓库。要[创建新仓库](#创建仓库)，请选择 **创建** 按钮。
1. 在 **快照计划** 部分：
    1. 选择所需的快照频率或输入自定义 cron 表达式作为快照频率。
    1. 选择开始时间和时区。
1. 在 **保留期** 部分：
    1. 选择保留所有快照或指定保留条件（保留快照的最长时间）。
    1. （可选）在 **其他设置** 中，选择保留快照的最小和最大数量、删除频率和删除开始时间。
1. 在 **通知** 部分，选择你希望收到通知的快照活动。
1. （可选）在 **高级设置** 部分，选择所需的选项：
    - **在快照中包含集群状态**
    - **忽略不可用的索引**
    - **允许部分快照**
1. 选择 **创建** 按钮。

## 查看、编辑或删除 SM 策略

你可以在策略详情页面查看、编辑或删除 SM 策略。

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照策略**。
1. 点击你要查看、编辑或删除的策略的 **策略名称**。<br>
策略详情页面显示策略设置、快照计划、快照保留期、通知以及上次创建和删除信息。<br> 如果快照创建或删除失败，你可以在 **上次创建/删除** 部分查看有关失败的信息。要查看失败消息，请点击 **信息** 列中的 **原因**。
1. 要编辑或删除 SM 策略，请选择 **编辑** 或 **删除** 按钮。

## 启用、禁用或删除 SM 策略

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照策略**。
1. 在列表中选择一个或多个策略。
1. 要启用或禁用选定的 SM 策略，请选择 **启用** 或 **禁用** 按钮。要删除选定的 SM 策略，请在 **操作** 列表中选择 **删除** 选项。

## 查看快照

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照**。
所有自动或手动创建的快照都会出现在列表中。
1. 要查看快照，请点击其 **名称**。

## 创建快照

按照以下步骤手动创建快照：

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照**。
1. 选择 **创建快照** 按钮。
1. 输入快照名称。
1. 以列表或索引模式形式选择或输入源索引。
1. 为快照选择仓库。
1. （可选）在 **高级选项** 部分，选择所需的选项：
    - **在快照中包含集群状态**
    - **忽略不可用的索引**
    - **允许部分快照**
1. 选择 **添加** 按钮。

## 删除快照

**删除** 按钮从仓库中[删除]({{site.url}}{{site.baseurl}}/api-reference/snapshots/delete-snapshot/)快照。

1. 要查看仓库列表，请在 **快照管理** 部分下选择 **仓库**。
2. 要查看快照列表，请在 **快照管理** 部分下选择 **快照**。

## 恢复快照

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **快照管理**。
1. 在左侧面板中，在 **快照管理** 下，选择 **快照**。默认选择 **快照** 选项卡。
1. 选中要恢复的快照旁边的复选框。示例如下图所示：
    <img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot-main.png" alt="快照">{: .img-fluid}

    {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/star-icon.png" class="inline-icon" alt="星标图标"/>{:/} **注意：** 你只能恢复状态为 `Success` 或 `Partial` 的快照。快照的状态显示在 **快照状态** 列中。
    {: .note purple}
1. 在 **恢复快照** 浮出层中，选择恢复快照的选项。

    **恢复快照** 浮出层列出快照名称和状态。要查看快照中的索引列表，请选择 **索引** 下的数字（例如，以下图像中的 `27`）。此数字表示快照中的索引数量。

    <img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot.png" alt="恢复快照" width="450">

    有关 **恢复快照** 浮出层中选项的更多信息，请参阅[恢复快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#restore-snapshots)。

    **忽略缺失的索引**

    如果你指定要从快照恢复哪些索引并选择 **忽略不可用的索引** 选项，恢复操作将忽略快照中缺失的索引。例如，如果你想恢复 `log1` 和 `log2` 索引，但 `log2` 不在快照中，则 `log1` 被恢复而 `log2` 被忽略。如果你不选择 **忽略不可用的索引**，当要恢复的索引在快照中缺失时，整个恢复操作将失败。

    **自定义索引设置**

    你可以选择为从快照恢复的索引自定义一些设置：<br>
        &emsp;&#x2022; 选中 **自定义索引设置** 复选框以为指定的索引设置提供新值。所有新恢复的索引将使用这些值而不是快照中的值。<br>
        &emsp;&#x2022; 选中 **忽略索引设置** 复选框以指定要忽略的快照中的设置。所有新恢复的索引将使用这些设置的集群默认值。

    以下图像中的示例将所有新恢复索引的 `index.number_of_replicas` 设置为 `0`，`index.auto_expand_replicas` 设置为 `true`，`index.refresh_interval` 和 `index.max_script_fields` 设置为集群默认值。

    <img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot-custom.png" alt="自定义设置" width="450">

    有关索引设置的更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)。

    有关无法更改或忽略的设置列表，请参阅[恢复快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#restore-snapshots)。

    选择选项后，选择 **恢复快照** 按钮。
1. （可选）要监控恢复进度，请在确认对话框中选择 **查看恢复活动**。你也可以随时通过选择 **正在进行的恢复活动** 选项卡来监控恢复进度，如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot-activities.png" alt="恢复活动">{: .img-fluid}

    你可以在 **状态** 列中查看已完成作业的百分比。快照恢复完成后，**状态** 更改为 `Completed (100%)`。

    {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/star-icon.png" class="inline-icon" alt="星标图标"/>{:/} **注意：** **正在进行的恢复活动** 面板不是持久的。它仅显示当前恢复操作的进度。如果正在运行多个恢复操作，面板将显示最近的一个。
    {: .note purple}
    要查看每个正在恢复的索引的状态，请选择 **正在恢复的索引** 列中的链接（在上图中为 `27 Indices` 链接）。**正在恢复的索引** 浮出层（如下图所示）显示每个索引及其恢复状态。

    <img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot-indices.png" alt="恢复索引">{: .img-fluid}

 恢复操作完成后，恢复的索引会列在 **索引** 面板中。要查看索引，请在左侧面板中，在 **索引管理** 下，选择 **索引**。

<img src="{{site.url}}{{site.baseurl}}/images/restore-snapshot/restore-snapshot-indices-panel.png" alt="查看索引">{: .img-fluid}
