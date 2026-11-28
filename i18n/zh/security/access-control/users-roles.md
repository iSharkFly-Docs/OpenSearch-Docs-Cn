---
layout: default
title: 用户和角色
parent: 访问控制
nav_order: 85
redirect_from:
 - /security/access-control/users-roles/
 - /security-plugin/access-control/users-roles/
---

# 用户和角色

Security 插件包含一个内部用户数据库。可以使用此数据库替代或补充外部身份验证系统，如 LDAP 或 Active Directory。

角色是控制集群访问的核心方式。角色包含集群范围权限、索引特定权限、文档和字段级安全性以及租户的任意组合。然后，你将用户映射到这些角色，使用户获得这些权限。

除非你需要创建新的[保留或隐藏用户]({{site.url}}{{site.baseurl}}/security/access-control/api/#reserved-and-hidden-resources)，我们**强烈**建议使用 OpenSearch Dashboards 或 REST API 创建新用户、角色和角色映射。`.yml` 文件用于初始设置，而非持续使用。
{: .warning }

---

#### 目录
1. TOC
{:toc}


---

## 创建用户

你可以使用 OpenSearch Dashboards、`internal_users.yml` 或 REST API 创建用户。创建用户时，你可以使用 `internal_users.yml` 或 REST API 将用户映射到角色，但该功能目前在 OpenSearch Dashboards 中不可用。

### OpenSearch Dashboards

1. 选择 **Security**、**Internal Users** 和 **Create internal user**。
1. 提供用户名和密码。Security 插件会自动对密码进行哈希处理并将其存储在 `.opendistro_security` 索引中。
1. 如果需要，指定用户属性。

   属性是可选的用户属性，可用于索引权限或文档级安全性中的变量替换。

1. 选择 **Submit**。

### internal_users.yml

请参阅 [YAML 文件]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#internal_usersyml)。


### REST API

请参阅[创建用户]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-user)。


## 创建角色

与用户一样，你可以使用 OpenSearch Dashboards、`roles.yml` 或 REST API 创建角色。


### OpenSearch Dashboards

1. 选择 **Security**、**Roles** 和 **Create role**。
1. 为角色提供名称。
1. 根据需要添加权限。

   例如，你可以给角色不设集群权限，对两个索引具有 `read` 权限，对第三个索引具有 `unlimited` 权限，并对 `analysts` 租户具有读取权限。

1. 选择 **Submit**。


### roles.yml

请参阅 [YAML 文件]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#rolesyml)。


### REST API

请参阅[创建角色]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role)。


## 将用户映射到角色

如果你在创建用户时没有指定角色，可以在之后将角色映射到它。

与用户和角色一样，你可以使用 OpenSearch Dashboards、`roles_mapping.yml` 或 REST API 创建角色映射。

### OpenSearch Dashboards

1. 选择 **Security**、**Roles** 和一个角色。
1. 选择 **Mapped users** 选项卡和 **Manage mapping**。
1. 指定用户或外部身份（也称为后端角色）。
1. 选择 **Map**。


### roles_mapping.yml

请参阅 [YAML 文件]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#roles_mappingyml)。


### REST API

请参阅[创建角色映射]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role-mapping)。


## 预定义角色

Security 插件包含多个预定义角色，可作为有用的默认值。

| **角色** | **描述** |
| :--- | :--- |
| `alerting_ack_alerts` | 授予查看和确认告警的权限，但不能修改目标或监视器。 |
| `alerting_full_access` | 授予所有告警操作的完全权限。 |
| `alerting_read_access` | 授予查看告警、目标和监视器的权限，但不能确认告警或修改目标或监视器。 |
| `anomaly_full_access` | 授予所有异常检测操作的完全权限。 |
| `anomaly_read_access` | 授予查看检测器的权限，但不能创建、修改或删除检测器。 |
| `all_access` | 授予对集群的完全访问权限，包括所有集群范围的操作、写入所有集群索引的权限以及写入所有租户的权限。有关使用 REST API 进行访问的更多信息，请参阅 [API 的访问控制]({{site.url}}{{site.baseurl}}/security/access-control/api/#access-control-for-the-api)。 |
| `cross_cluster_replication_follower_full_access` | 授予在跟随者集群上执行跨集群复制操作的完全访问权限。 |
| `cross_cluster_replication_leader_full_access` | 授予在领导者集群上执行跨集群复制操作的完全访问权限。 |
| `observability_full_access` | 授予对可观测性对象（如可视化、笔记本和操作面板）执行操作的完全访问权限。 |
| `observability_read_access` | 授予查看可观测性对象（如可视化、笔记本和操作面板）的权限，但不能创建、修改或删除它们。 |
| `kibana_read_only` | 一个特殊角色，防止用户对可视化、仪表板和其他 OpenSearch Dashboards 对象进行更改。要在 Dashboards 中启用只读模式，请将 `opensearch_security.readonly_mode.roles` 设置添加到 `opensearch_dashboards.yml` 文件中，并将角色作为设置值包含在内。请参阅 Dashboards 文档中的[示例配置]({{site.url}}{{site.baseurl}}/dashboards/branding/#sample-configuration)。 |
| `kibana_user` | 授予使用 OpenSearch Dashboards 的权限：集群范围搜索、索引监控以及写入各种 OpenSearch Dashboards 索引。 |
| `logstash` | 授予 Logstash 与集群交互的权限：集群范围搜索、集群监控以及写入各种 Logstash 索引。 |
| `manage_snapshots` | 授予管理快照存储库、拍摄快照和恢复快照的权限。 |
| `readall` | 授予集群范围搜索（如 `msearch`）的权限以及所有索引的搜索权限。 |
| `readall_and_monitor` | 与 `readall` 相同，但增加了集群监控权限。 |
| `security_rest_api_access` | 一个特殊角色，允许访问 REST API。请参阅 `opensearch.yml` 中的 `plugins.security.restapi.roles_enabled` 以及 [API 的访问控制]({{site.url}}{{site.baseurl}}/security/access-control/api/#access-control-for-the-api)。 |
| `reports_read_access` | 授予生成按需报告、下载现有报告和查看报告定义的权限，但不能创建报告定义。 |
| `reports_instances_read_access` | 授予生成按需报告和下载现有报告的权限，但不能查看或创建报告定义。 |
| `reports_full_access` | 授予报告的完全权限。 |
| `asynchronous_search_full_access` | 授予所有异步搜索操作的完全权限。 |
| `asynchronous_search_read_access` | 授予查看异步搜索的权限，但不能提交、修改或删除它们。 |
| `index_management_full_access` | 授予所有索引管理操作的完全权限，包括索引状态管理（ISM）、转换和汇总。 |
| `snapshot_management_full_access` | 授予所有快照管理操作的完全权限。 |
| `snapshot_management_read_access` | 授予查看策略的权限，但不能创建、修改、启动、停止或删除它们。 |
| `point_in_time_full_access` | 授予所有时间点操作的完全权限。 |
| `security_analytics_full_access` | 授予所有安全分析功能的完全权限。 |
| `security_analytics_read_access` | 授予查看安全分析中各种组件（如检测器、告警和发现）的权限。它还包括允许用户搜索检测器和规则的权限。此角色不允许用户执行修改或删除检测器等操作。 |
| `security_analytics_ack_alerts` | 授予查看和确认告警的权限。 |

有关每个角色权限的更详细摘要，请参阅[默认操作组]({{site.url}}{{site.baseurl}}/security/access-control/default-action-groups/)中操作组的描述。


## 示例角色

以下示例演示了如何设置只读角色和批量访问角色。

### 在 OpenSearch Dashboards 中设置只读用户

创建新的 `read_only_index` 角色：

1. 打开 OpenSearch Dashboards。
1. 选择 **Security**、**Roles**。
1. 创建一个名为 `read_only_index` 的新角色。
1. 对于 **Cluster permissions**，添加 `cluster_composite_ops_ro` 操作组。
1. 对于 **Index Permissions**，添加索引模式。例如，你可以指定 `my-index-*`。
1. 对于索引权限，添加 `read` 操作组。
1. 选择 **Create**。

将三个角色映射到只读用户：

1. 选择 **Mapped users** 选项卡和 **Manage mapping**。
1. 对于 **Internal users**，添加你的只读用户。
1. 选择 **Map**。
1. 对 `opensearch_dashboards_user` 和 `opensearch_dashboards_read_only` 角色重复这些步骤。


### 在 OpenSearch Dashboards 中设置批量访问角色

创建新的 `bulk_access` 角色：

1. 打开 OpenSearch Dashboards。
1. 选择 **Security**、**Roles**。
1. 创建一个名为 `bulk_access` 的新角色。
1. 对于 **Cluster permissions**，添加 `cluster_composite_ops` 操作组。
1. 对于 **Index Permissions**，添加索引模式。例如，你可以指定 `my-index-*`。
1. 对于索引权限，添加 `write` 操作组。
1. 选择 **Create**。

将角色映射到你的用户：

1. 选择 **Mapped users** 选项卡和 **Manage mapping**。
1. 对于 **Internal users**，添加你的批量访问用户。
1. 选择 **Map**。
