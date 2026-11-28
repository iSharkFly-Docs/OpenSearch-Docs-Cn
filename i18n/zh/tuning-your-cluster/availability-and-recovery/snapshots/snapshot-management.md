---
layout: default
title: 快照管理
parent: 快照
nav_order: 20
has_children: false
grand_parent: 可用性和恢复
redirect_from: 
  - /opensearch/snapshots/snapshot-management/
---

# 快照管理

快照管理 (SM) 允许你自动[创建快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#take-snapshots)。要使用此功能，你需要安装[索引管理 (IM) 插件]({{site.url}}{{site.baseurl}}/im-plugin)。快照仅存储自上次快照以来的增量更改。因此，虽然创建初始快照可能是一个繁重的操作，但后续快照的开销很小。要设置自动快照，你需要创建一个具有所需 SM 计划和配置的 SM 策略。

创建 SM 策略时，其文档 ID 被命名为 `<policy_name>-sm-policy`。因此，SM 策略必须遵守以下规则：

- SM 策略必须具有唯一的名称。

- 创建后无法更新策略名称。

SM 创建的快照名称格式为 `<policy_name>-<date>-<random number>`。由不同策略在同一时间创建的两个快照始终具有不同的名称，因为有 `<policy_name>` 前缀。为避免同一策略内的名称冲突，每个快照的名称包含一个随机字符串后缀。

每个策略都有关联的元数据，用于存储策略状态。快照管理将 SM 策略和元数据保存在系统索引中，并从系统索引读取它们。因此，快照管理依赖于 OpenSearch 集群的索引和搜索功能。策略的元数据仅保留最新创建和删除的信息。元数据在每个计划作业运行之前读取，以便 SM 可以从上一个作业的状态继续执行。你可以使用[解释 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#explain) 查看元数据。

SM 计划是自定义 [cron]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/cron) 表达式。它由两部分组成：创建计划和删除计划。你必须设置一个创建计划，指定快照创建的频率和时间。可选地，你可以设置一个单独的删除快照的计划。

SM 配置包括快照的索引和仓库，并支持使用 API [创建快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#take-snapshots)时可以定义的所有参数。此外，你可以指定快照名称中使用的日期的格式和时区。


## 性能

一个快照可以包含集群中的所有索引。我们预计一个集群中最多有几十个 SM 策略，但快照仓库可以安全地扩展到数千个快照。但是，要管理其元数据，大型仓库需要在集群管理器节点上使用更多内存。

快照管理依赖 Job Scheduler 插件来调度定期运行的作业。每个 SM 策略对应一个 SM 计划作业。计划作业是轻量级的，因此 SM 的负担取决于快照创建频率和运行快照操作本身的负担。

## 并发性

SM 策略不支持并发快照操作，因为太多此类操作可能会降低集群性能。快照操作（创建或删除）是异步执行的。SM 不会在上一个异步操作完成之前启动新操作。

我们不建议在一个集群中创建多个具有相同计划和重叠索引的 SM 策略，因为这会导致对相同索引的并发快照创建并影响性能。
{: .warning }


我们不建议为不同集群中具有相同计划的多个 SM 策略设置相同的仓库，因为这可能会导致该仓库的负担突然飙升。
{: .warning }

## 故障管理

如果快照操作失败，它将最多重试三次。失败消息保存在 `metadata.latest_execution` 中，并在后续快照操作开始时被覆盖。你可以使用[解释 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#explain) 查看失败消息。使用 OpenSearch Dashboards 时，你可以在[策略详细信息页面]({{site.url}}{{site.baseurl}}/dashboards/admin-ui-index/sm-dashboards#view-edit-or-delete-an-sm-policy)上查看失败消息。失败的可能原因包括红色索引状态和分片重新分配。

## 安全性

安全插件为快照管理操作提供了两个内置角色：`snapshot_management_full_access` 和 `snapshot_management_read_access`。有关每个角色的描述，请参阅[预定义角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。

下表列出了每个快照管理 API 所需的权限。

功能 | API | 权限
:--- | :--- | :---
获取策略 | GET _plugins/_sm/policies<br>GET _plugins/_sm/policies/`policy_name` | cluster:admin/opensearch/snapshot_management/policy/get<br>cluster:admin/opensearch/snapshot_management/policy/search 
创建/更新策略 | POST _plugins/_sm/policies/`policy_name`<br> PUT _plugins/_sm/policies/`policy_name`?if_seq_no=1&if_primary_term=1 | cluster:admin/opensearch/snapshot_management/policy/write
删除策略 | DELETE  _plugins/_sm/policies/`policy_name` | cluster:admin/opensearch/snapshot_management/policy/delete
解释 | GET _plugins/_sm/policies/`policy_names`/_explain | cluster:admin/opensearch/snapshot_management/policy/explain
启动 | POST  _plugins/_sm/policies/`policy_name`/_start | cluster:admin/opensearch/snapshot_management/policy/start
停止 | POST  _plugins/_sm/policies/`policy_name`/_stop | cluster:admin/opensearch/snapshot_management/policy/stop


## API

下表列出了所有[快照管理 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api) 功能。

功能 | API | 描述
:--- | :--- | :---
[创建策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#create-or-update-a-policy) | POST _plugins/_sm/policies/`policy_name` | 创建 SM 策略。
[更新策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#create-or-update-a-policy) | PUT _plugins/_sm/policies/`policy_name`?if_seq_no=`sequence_number`&if_primary_term=`primary_term` | 修改 `policy_name` 策略。
[获取所有策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#get-policies) | GET _plugins/_sm/policies | 返回所有 SM 策略。
[获取策略 `policy_name`]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#get-policies) | GET _plugins/_sm/policies/`policy_name` | 返回 `policy_name` SM 策略。
[删除策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#delete-a-policy) | DELETE  _plugins/_sm/policies/`policy_name` | 删除 `policy_name` 策略。
[解释]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#explain) | GET _plugins/_sm/policies/`policy_names`/_explain | 提供 `policy_names` 指定的所有策略的启用/禁用状态和元数据。
[启动策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#start-a-policy) | POST  _plugins/_sm/policies/`policy_name`/_start | 启动 `policy_name` 策略。
[停止策略]({{site.url}}{{site.baseurl}}/opensearch/snapshots/sm-api#stop-a-policy) | POST  _plugins/_sm/policies/`policy_name`/_stop | 停止 `policy_name` 策略。
