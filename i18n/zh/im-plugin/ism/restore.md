---
layout: default
title: 从快照恢复 ISM
parent: 索引状态管理
nav_order: 25
---

# 从快照恢复 ISM
**3.10 版本引入**
{: .label .label-purple }

索引状态管理 (ISM) 将策略和每个[托管索引]({{site.url}}{{site.baseurl}}/im-plugin/ism/managedindexes/)的策略进度存储在 `.opendistro-ism-config` 系统索引中。如果您从快照恢复 `.opendistro-ism-config`，例如在迁移到另一个集群时，每个托管索引都会从快照中记录的状态恢复其策略。要使托管索引恢复其策略，您必须在恢复 `.opendistro-ism-config` 之前恢复它们。

## 恢复顺序

ISM 只有在索引在恢复 `.opendistro-ism-config` 时已经存在的情况下，才能将索引与其保存的进度匹配。ISM 使用索引名称和创建日期将保存的进度与索引匹配。如果删除了一个索引，然后以相同的名称重新创建，它将具有新的创建日期。ISM 不会将重新创建的索引与其保存的进度匹配，因此索引从头开始其策略。

使用[恢复快照 API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/restore-snapshot/)，按以下顺序恢复索引：

1. 恢复托管索引并等待恢复操作完成：

   ```json
   POST /_snapshot/my-repository/snapshot-1/_restore?wait_for_completion=true
   {
     "indices": "my-index-*",
     "include_global_state": false
   }
   ```
   {% include copy-curl.html %}

1. 在单独的请求中恢复 `.opendistro-ism-config`：

   ```json
   POST /_snapshot/my-repository/snapshot-1/_restore
   {
     "indices": ".opendistro-ism-config",
     "include_global_state": false
   }
   ```
   {% include copy-curl.html %}

如果您首先恢复 `.opendistro-ism-config` 或在与托管索引相同的请求中恢复它，ISM 无法将托管索引与其保存的进度匹配。由 ISM 模板附加到策略的索引从头开始重新启动策略。ISM 停止管理使用[添加策略 API]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/#add-policy) 附加的索引。

## 权限

如果 Security 插件保护集群中的系统索引，则恢复 `.opendistro-ism-config` 需要恢复系统索引的权限。如果索引在 `plugins.security.system_indices.restore.indices` 设置中列出，则映射到 `plugins.security.restapi.roles_enabled` 中的角色的用户可以恢复系统索引。`.opendistro-ism-config` 默认列出。您还可以使用超级管理员或使用系统索引权限恢复系统索引。有关更多信息，请参阅[谁可以恢复系统索引]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/#who-can-restore-system-indexes)。
