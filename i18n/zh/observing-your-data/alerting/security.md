---
layout: default
title: 告警安全
nav_order: 10
parent: 告警
has_children: false
redirect_from:
  - /monitoring-plugins/alerting/security/
---

# 告警安全

如果你将安全插件与告警一起使用，你可能希望限制某些用户执行某些操作。例如，你可能希望某些用户只能查看和确认告警，而其他用户可以修改监控器和目的地。


## 基本权限

安全插件有三个内置角色，涵盖大多数告警用例：`alerting_read_access`、`alerting_ack_alerts` 和 `alerting_full_access`。有关每个角色的描述，请参阅[预定义角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。

如果这些角色不能满足你的需求，可以混合搭配单个告警[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)以满足你的用例。每个操作对应 REST API 中的一个操作。例如，`cluster:admin/opensearch/alerting/destination/delete` 权限允许你删除目的地。


## 监控器如何访问数据

监控器以创建或最后修改它们的用户的权限运行。例如，考虑用户 `jdoe`，他在一家零售连锁店工作。`jdoe` 有两个角色。这两个角色加在一起允许读取三个索引的访问权限：`store1-returns`、`store2-returns` 和 `store3-returns`。

`jdoe` 创建了一个监控器，当所有三个索引中的退货数量超过每小时 40 次时，向管理层发送电子邮件。

后来，用户 `psantos` 想要编辑监控器以每两小时运行一次，但 `psantos` 只能访问 `store1-returns`。要进行更改，`psantos` 有两个选择：

- 更新监控器，使其仅检查 `store1-returns`。
- 请求管理员授予对其他两个索引的读取访问权限。

更改后，监控器现在以与 `psantos` 相同的权限运行，包括任何[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security/)查询、[排除的字段]({{site.url}}{{site.baseurl}}/security/access-control/field-level-security/)和[掩码字段]({{site.url}}{{site.baseurl}}/security/access-control/field-masking/)。如果你使用提取查询来定义监控器，请使用 **运行** 按钮确保响应包含你需要的字段。

创建监控器后，告警插件将继续执行监控器，即使创建监控器的用户被删除权限。只有具有正确集群权限的用户才能手动禁用或删除监控器以停止其执行：

- 禁用监控器：`cluster:admin/opendistro/alerting/monitor/write`
- 删除监控器：`cluster:admin/opendistro/alerting/monitor/delete`

如果你的监控器触发器配置了通知，无论目的地类型如何，告警插件都会继续发送通知。要停止通知，用户必须手动删除触发器操作中的通知。

### 关于告警和细粒度访问控制的说明

当触发器生成告警时，监控器配置、告警本身以及发送到渠道的任何通知都可能包含描述被查询索引的元数据。按设计，插件必须提取数据并将其存储为索引外的元数据。[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security) (DLS) 和[字段级安全]({{site.url}}{{site.baseurl}}/security/access-control/field-level-security) (FLS) 访问控制旨在保护索引中的数据。但是，一旦数据作为元数据存储在索引外，有权访问监控器配置、告警及其通知的用户将能够查看此元数据，并可能推断出索引中数据的内容和质量，而 DLS 和 FLS 访问控制本应隐藏这些数据。

为减少意外用户查看可能描述索引的元数据的机会，我们建议管理员启用基于角色的访问控制，并在向目标用户组分配权限时牢记这些设计元素。有关详细信息，请参阅[按后端角色限制访问](#高级按后端角色限制访问)。

## （高级）按后端角色限制访问

开箱即用，告警插件没有所有权概念。例如，如果你有 `cluster:admin/opensearch/alerting/monitor/write` 权限，你可以编辑*所有*监控器，无论你是否创建了它们。如果少数受信任的用户管理你的监控器和目的地，这种缺乏所有权通常不是问题。较大的组织可能需要按后端角色分段访问。

首先，确保你的用户具有适当的[后端角色]({{site.url}}{{site.baseurl}}/security/access-control/index/)。后端角色通常来自 [LDAP 服务器]({{site.url}}{{site.baseurl}}/security/configuration/ldap/)或 [SAML 提供商]({{site.url}}{{site.baseurl}}/security/configuration/saml/)。但是，如果你使用内部用户数据库，可以使用 REST API 通过创建用户操作手动添加它们。要向创建用户请求添加后端角色，请按照安全插件 API 文档中的[创建用户]({{site.url}}{{site.baseurl}}/security/access-control/api#create-user)说明操作。

接下来，启用以下设置：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.alerting.filter_by_backend_roles": "true"
  }
}
```

现在，当用户在 OpenSearch Dashboards 中查看告警资源（或进行 REST API 调用）时，他们只能看到由共享*至少一个*后端角色的用户创建的监控器和目的地。例如，考虑三个都拥有对告警完全访问权限的用户：`jdoe`、`jroe` 和 `psantos`。

`jdoe` 和 `jroe` 在同一个工作团队，都有 `analyst` 后端角色。`psantos` 有 `human-resources` 后端角色。

如果 `jdoe` 创建了一个监控器，`jroe` 可以看到并修改它，但 `psantos` 不能。如果该监控器生成告警，情况相同：`jroe` 可以看到并确认它，但 `psantos` 不能。如果 `psantos` 创建了一个目的地，`jdoe` 和 `jroe` 不能看到或修改它。

### 指定 RBAC 后端角色

你可以在使用告警 API 创建或更新监控器时指定基于角色的访问控制 (RBAC) 后端角色。

在创建监控器场景中，请遵循以下指南来指定角色：

用户类型 | 用户是否指定角色 (Y/N) | 如何使用 RBAC 角色
:--- | :--- | :---
管理员用户 | 是 | 使用所有指定的后端角色与监控器关联。
普通用户 | 是 | 使用用户有权使用的后端角色列表中的所有指定后端角色与监控器关联。
普通用户 | 否 | 复制用户的后端角色并与监控器关联。

在更新监控器场景中，请遵循以下指南来指定角色：

用户类型 | 用户是否指定角色 (Y/N) | 如何使用 RBAC 角色
:--- | :--- | :---
管理员用户 | 是 | 删除与监控器关联的所有后端角色，然后使用所有指定的后端角色与监控器关联。
普通用户 | 是 | 删除用户有权访问但未指定的与监控器关联的后端角色。然后将用户有权使用的后端角色列表中的所有其他指定后端角色添加到监控器。
普通用户 | 否 | 不更新监控器上的后端角色。

- 对于管理员用户，空列表被视为与删除用户拥有的所有权限相同。如果非管理员用户传入空列表，将抛出异常，因为这不允许非管理员用户执行。
- 如果用户尝试关联他们无权使用的角色，将抛出异常。
{: .note }

要创建 RBAC 角色，请按照安全插件 API 文档中的[创建角色]({{site.url}}{{site.baseurl}}/security/access-control/api#create-role)说明操作。

### 使用 RBAC 角色创建监控器

当你使用告警 API 创建监控器时，可以在请求正文底部指定 RBAC 角色。使用 `rbac_roles` 参数。

以下示例显示了由 RBAC 参数指定的 RBAC 角色：

```json
... 
  "rbac_roles": ["role1", "role2"]
}
```

要查看完整的请求示例，请参阅[创建查询级监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/api/#create-a-query-level-monitor)。
