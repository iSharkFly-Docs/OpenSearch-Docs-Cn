---
layout: default
title: 异常检测安全
nav_order: 10
parent: 异常检测
has_children: false
redirect_from: 
  - /monitoring-plugins/ad/security/
---

# 异常检测安全

你可以在 OpenSearch 中将安全插件与异常检测一起使用，以限制非管理员用户的特定操作。例如，你可能希望某些用户只能创建、更新或删除检测器，而其他用户只能查看检测器。

所有异常检测索引都作为系统索引受到保护。只有超级管理员用户或具有 TLS 证书的管理员用户才能访问系统索引。有关更多信息，请参阅[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)。


异常检测的安全性与[告警的安全性]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/security/)工作方式相同。

## 基本权限

作为管理员用户，你可以使用安全插件根据用户需要访问的 API 为用户分配特定权限。有关支持的 API 列表，请参阅[异常检测 API]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/api/)。

安全插件有两个涵盖大多数异常检测用例的内置角色：`anomaly_full_access` 和 `anomaly_read_access`。有关每个角色的描述，请参阅[预定义角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。

如果这些角色不能满足你的需求，请混合和匹配单个异常检测[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)以适合你的用例。每个操作对应 REST API 中的一个操作。例如，`cluster:admin/opensearch/ad/detector/delete` 权限允许你删除检测器。

### 关于告警和细粒度访问控制的说明

当触发器生成告警时，检测器和监控器配置、告警本身以及发送到渠道的任何通知可能包括描述正在查询的索引的元数据。按设计，插件必须提取数据并将其作为元数据存储在索引外部。[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security)（DLS）和[字段级安全]({{site.url}}{{site.baseurl}}/security/access-control/field-level-security)（FLS）访问控制旨在保护索引中的数据。但一旦数据作为元数据存储在索引外部，有权访问检测器和监控器配置、告警及其通知的用户将能够查看此元数据，并可能推断出索引中数据的内容和质量，而这些内容和质量本来会被 DLS 和 FLS 访问控制隐藏。

为了减少意外用户查看可能描述索引的元数据的机会，我们建议管理员启用基于角色的访问控制，并在向预期用户组分配权限时牢记这些设计元素。有关详细信息，请参阅[按后端角色限制访问](#高级按后端角色限制访问)。

## （高级）按后端角色限制访问

使用后端角色配置对各个检测器的细粒度访问。例如，组织中不同部门的用户可以查看其自己部门拥有的检测器。

首先，确保你的用户拥有适当的[后端角色]({{site.url}}{{site.baseurl}}/security/access-control/index/)。后端角色通常来自 [LDAP 服务器]({{site.url}}{{site.baseurl}}/security/configuration/ldap/)或 [SAML 提供者]({{site.url}}{{site.baseurl}}/security/configuration/saml/)，但如果你使用内部用户数据库，你可以使用 REST API [手动添加它们]({{site.url}}{{site.baseurl}}/security/access-control/api#create-user)。

接下来，启用以下设置：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.anomaly_detection.filter_by_backend_roles": "true"
  }
}
```

现在，当用户在 OpenSearch Dashboards 中查看异常检测资源（或进行 REST API 调用）时，他们只能看到由共享至少一个后端角色的用户创建的检测器。
例如，考虑两个用户：`alice` 和 `bob`。

`alice` 有一个分析师后端角色：

```json
PUT _plugins/_security/api/internalusers/alice
{
  "password": "alice",
  "backend_roles": [
    "analyst"
  ],
  "attributes": {}
}
```

`bob` 有一个人力资源后端角色：

```json
PUT _plugins/_security/api/internalusers/bob
{
  "password": "bob",
  "backend_roles": [
    "human-resources"
  ],
  "attributes": {}
}
```

`alice` 和 `bob` 都对异常检测有完全访问权限：

```json
PUT _plugins/_security/api/rolesmapping/anomaly_full_access
{
  "backend_roles": [],
  "hosts": [],
  "users": [
    "alice",
    "bob"
  ]
}
```

因为他们有不同的后端角色，`alice` 和 `bob` 无法查看彼此的检测器或其结果。

如果用户没有后端角色，只要他们有 `anomaly_read_access`，他们仍然可以查看其他用户的异常检测结果。对于具有 `anomaly_full_access` 的用户也是如此，因为它包含 `anomaly_read_access` 的所有权限。管理员应告知用户，拥有 `anomaly_read_access` 允许查看集群中任何检测器的结果，包括他们无法直接访问的数据。要限制对检测器结果的访问，管理员应在创建检测器时使用后端角色过滤器。这确保只有具有匹配后端角色的用户才能访问那些特定检测器的结果。
