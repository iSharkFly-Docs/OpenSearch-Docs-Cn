---
layout: default
title: 从快照恢复监控器和告警
parent: 告警
nav_order: 55
---

# 从快照恢复监控器和告警
**3.10 版本引入**
{: .label .label-purple }

OpenSearch 将告警监控器和工作流存储在 `.opendistro-alerting-config` 系统索引中，将告警、发现和评论存储在单独的系统索引中。当您使用 [Restore Snapshot API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/restore-snapshot/) 从快照恢复这些索引时，例如恢复到另一个集群，如果您首先准备好集群并按照[恢复告警索引](#恢复告警索引)中的描述恢复索引，监控器将在该集群中继续运行。

本页使用_原始集群_表示拍摄快照的集群，使用_新集群_表示您恢复到的集群。

## 要恢复的索引

下表列出了告警索引以及是否恢复它们。

| 索引 | 内容 | 是否恢复 |
| :--- | :--- | :--- |
| `.opendistro-alerting-config` | 监控器和工作流 | 是。 |
| `.opendistro-alerting-config-sharing` | 每个监控器和工作流共享给的用户、角色和后端角色 | 是，如果原始集群使用了[资源共享]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。请参阅[恢复监控器共享](#恢复监控器共享)。 |
| `.opendistro-alerting-alerts` | 活动告警 | 是，以保留活动告警。 |
| `.opendistro-alerting-alert-history-*` | 已完成的告警 | 是，以保留告警历史。 |
| `.opensearch-alerting-finding-history-*` | 发现 | 是，以保留发现。 |
| `.opensearch-alerting-comments-history-*` | 告警评论，如果启用了评论 | 是，以保留评论。 |
| `.opensearch-alerting-queries*` | 文档级监控器运行的查询 | 否。OpenSearch 从监控器重建它。 |
| `.opensearch-alerting-config-lock` | 监控器运行时持有的临时锁 | 否。 |

监控器操作通过通知渠道发送消息，OpenSearch 将其存储在 `.opensearch-notifications-config` 系统索引中。如果您的监控器有操作，也恢复该索引，以便渠道存在于新集群中。

## 准备新集群

恢复告警索引会恢复您的监控器，但不会恢复控制谁可以访问它们的设置和角色。在恢复索引之前，在新集群中完成以下步骤。

当您需要恢复监控器和告警时，原始集群可能不可用。作为恢复计划的一部分，记录其设置并备份其安全配置。
{: .tip }

### 从原始集群复制设置

下表列出了控制监控器访问和告警历史保留的设置。使用原始集群的值在新集群中配置这些设置。

| 设置 | 控制内容 |
| :--- | :--- |
| `plugins.alerting.filter_by_backend_roles` | 用户是否只能查看由共享后端角色的用户创建的监控器。有关更多信息，请参阅[按后端角色限制访问]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/security/#advanced-limit-access-by-backend-role)。 |
| `plugins.alerting.filter_by_backend_roles_access_strategy` | 当 `plugins.alerting.filter_by_backend_roles` 为 `true` 时如何比较后端角色。 |
| `plugins.security.resource_sharing.enabled` | 是否启用[资源共享]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。 |
| `plugins.security.resource_sharing.protected_types` | 使用资源共享的资源类型。对于告警，这些是 `monitor` 和 `alerting-workflow`。 |
| `plugins.alerting.alert_history_retention_period`<br>`plugins.alerting.finding_history_retention_period`<br>`plugins.alerting.comments_history_retention_period` | 历史索引保留的时间量。 |

恢复的历史索引如果早于保留期，将被删除。

要查看原始集群中的这些值，包括在 `opensearch.yml` 中设置的值，请发送以下请求：

```json
GET /_cluster/settings?include_defaults=true&filter_path=*.plugins.alerting.filter_by_backend_roles*,*.plugins.alerting.*_retention_period,*.plugins.security.resource_sharing
```
{% include copy-curl.html %}

如果新集群中的设置与原始集群中的值不匹配，用户对新集群中监控器和告警的访问将与他们在原始集群中的访问不同，并且不会报告错误。例如，如果 `plugins.alerting.filter_by_backend_roles` 在原始集群中为 `true` 但在新集群中为 `false`，则每个具有告警权限的用户都可以查看每个监控器及其告警。

### 从原始集群复制角色和角色映射

监控器存储创建它们的用户的角色和后端角色，并以这些角色在新集群中拥有的权限运行。将角色和角色映射以及相同的权限从原始集群复制到新集群。要执行此操作，请使用 `securityadmin.sh` 从安全配置备份上传 `roles.yml` 和 `roles_mapping.yml`，或使用 [Security API]({{site.url}}{{site.baseurl}}/security/api/)。有关备份安全配置的更多信息，请参阅[注意事项]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/#a-word-of-caution)。如果角色在新集群中授予更多权限，监控器可以读取其创建者在原始集群中无法读取的数据。

如果原始集群使用了资源共享，则恢复的监控器仅在新集群中存在同名用户、角色或后端角色时才与用户、角色或后端角色共享。由身份验证后端（如 LDAP 或 SAML）提供的后端角色要求新集群使用相同的后端。

## 恢复告警索引

将告警索引恢复到尚未创建监控器的集群。如果新集群包含监控器，它已经包含一个 `.opendistro-alerting-config` 索引。当存在同名的开放索引时，OpenSearch 无法恢复索引，因此恢复操作失败。要恢复监控器和告警，请按照以下步骤操作：

1. 确保您有权限恢复系统索引。默认情况下，REST 管理员（映射到 `plugins.security.restapi.roles_enabled` 中角色的用户）可以恢复您需要恢复的每个告警索引，如[要恢复的索引](#要恢复的索引)中所列。要恢复通知渠道，REST 管理员必须将 `.opensearch-notifications-config` 添加到 `plugins.security.system_indices.restore.indices` 设置。有关更多信息，请参阅[谁可以恢复系统索引]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/#who-can-restore-system-indexes)。
1. 在快照中查找历史索引的名称。历史索引名称包括日期和数字，例如 `.opendistro-alerting-alert-history-2026.10.27-1`。要恢复所有这些索引，请使用模式，例如 `.opendistro-alerting-alert-history-*`。REST 管理员只有在模式不超过 `plugins.security.system_indices.restore.indices` 设置中的条目时才能使用模式。否则，请命名每个索引。要列出快照中的索引，请使用 [Get Snapshot API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot/)：

   ```json
   GET /_snapshot/my-repository/snapshot-1
   ```
   {% include copy-curl.html %}

1. 使用一个请求恢复告警索引和监控器查询的数据索引。命名每个告警系统索引或使用模式匹配它，如上一步所述：

   ```json
   POST /_snapshot/my-repository/snapshot-1/_restore
   {
     "indices": "my-logs,.opendistro-alerting-config,.opendistro-alerting-alerts,.opendistro-alerting-alert-history-*,.opensearch-alerting-finding-history-*",
     "include_global_state": false
   }
   ```
   {% include copy-curl.html %}

   将以下适用于您集群的任何索引添加到同一请求：

   - `.opendistro-alerting-config-sharing`，如果原始集群使用了资源共享
   - `.opensearch-alerting-comments-history-*`，以保留告警评论
   - `.opensearch-notifications-config`，如果您的监控器有操作

   一旦恢复 `.opendistro-alerting-config`，监控器就会开始运行。如果您在稍后的请求中恢复其他告警索引，恢复可能会失败或告警可能会丢失。监控器无法查询新集群中不存在的数据索引。从与 `.opendistro-alerting-config` 相同的快照恢复数据索引，以便每个文档级监控器从它在原始集群中评估的最后一个文档恢复，如[文档级监控器](#文档级监控器)中所述。

1. 通过使用 [Search Monitors API]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/api/#search-monitors) 验证监控器是否已恢复：

   ```json
   GET /_plugins/_alerting/monitors/_search
   {
     "query": {
       "match_all": {}
     }
   }
   ```
   {% include copy-curl.html %}

   响应列出恢复的监控器。

## 恢复监控器共享

如果您恢复 `.opendistro-alerting-config` 但不恢复 `.opendistro-alerting-config-sharing`，除超级管理员外的用户将失去对恢复的监控器的访问权限，包括创建它们的用户。要恢复他们的访问权限，请从同一快照恢复 `.opendistro-alerting-config-sharing`。其记录通过 ID 引用监控器和工作流，恢复会保留 ID。不要使用 [Migrate API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/#migrate-legacy-sharing-metadata)，因为它将每个监控器与其创建者的后端角色共享，而不会恢复原始共享。

## 文档级监控器

文档级监控器记录它在其数据索引的每个分片中评估的最后一个文档，并在恢复后从该文档恢复。在新集群中的第一次运行中，监控器可能不会评估在该运行之前写入其数据索引的文档。第一次运行后，监控器会评估每个新文档。为确保评估每个文档，请在向其数据索引写入新文档之前，等待每个文档级监控器在新集群中运行一次。
