---
layout: default
title: 安全分析的 OpenSearch 安全性
nav_order: 2
has_children: false
---

# 安全分析的 OpenSearch 安全性

你可以将 OpenSearch 安全性与安全分析结合使用，以分配用户权限并管理用户可以和不能执行的操作。例如，你可能希望一组用户能够创建、更新或删除检测器，而另一组用户只能查看检测器。你可能还希望另一组用户能够接收和确认告警，但不能执行其他任务。OpenSearch 安全框架允许你控制用户对安全分析功能的访问级别。

---
## 安全分析系统索引

安全分析索引作为系统索引受到保护，与集群中的其他索引处理方式不同。系统索引存储配置和其他系统设置，因此无法使用 REST API 或 OpenSearch Dashboards 界面进行修改。只有拥有 TLS [管理员证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#configuring-admin-certificates)的用户才能访问系统索引。有关使用此类索引的更多信息，请参阅[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)。

---
## 基本权限

作为管理员，你可以使用 OpenSearch Dashboards 或安全 REST API 根据用户需要访问的特定 API 为用户分配特定权限。有关支持的 API 列表，请参阅 [API 工具]({{site.url}}{{site.baseurl}}/security-analytics/api-tools/index/)。

OpenSearch 安全有三个内置角色涵盖大多数安全分析用例：`security_analytics_full_access`、`security_analytics_read_access` 和 `security_analytics_ack_alerts`。有关这些角色和其他角色的描述，请参阅[预定义角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。

如果这些角色不能满足你的需求，可以混合和匹配各个安全分析[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/#security-analytics-permissions)以适应你的用例。每个操作对应 REST API 中的一个操作。例如，`cluster:admin/opensearch/securityanalytics/detector/delete` 权限允许你删除检测器。

---
## （高级）按后端角色限制访问

你可以使用后端角色配置对各个检测器的细粒度访问。例如，可以将后端角色分配给在组织不同部门工作的用户，以便他们只能查看其所在部门拥有的检测器。

首先，确保你的用户具有适当的[后端角色]({{site.url}}{{site.baseurl}}/security/access-control/index/)。后端角色通常来自 [LDAP 服务器]({{site.url}}{{site.baseurl}}/security/configuration/ldap/)或 [SAML 提供程序]({{site.url}}{{site.baseurl}}/security/configuration/saml/)。但是，如果你使用内部用户数据库，可以使用 REST API [手动添加它们]({{site.url}}{{site.baseurl}}/security/access-control/api#create-user)。

接下来，启用以下设置：

```json
PUT /_cluster/settings
{
  "transient": {
    "plugins.security_analytics.filter_by_backend_roles": "true"
  }
}
```
{% include copy-curl.html %}

现在，当用户在 OpenSearch Dashboards 中查看安全分析资源（或进行 REST API 调用）时，他们只能看到由共享至少一个后端角色的用户创建的检测器。
例如，考虑两个用户：`alice` 和 `bob`。

以下示例为用户 `alice` 分配 `analyst` 后端角色：

```json
PUT /_plugins/_security/api/internalusers/alice
{
  "password": "alice",
  "backend_roles": [
    "analyst"
  ],
  "attributes": {}
}
```
{% include copy-curl.html %}

下一个示例为用户 `bob` 分配 `human-resources` 后端角色：

```json
PUT /_plugins/_security/api/internalusers/bob
{
  "password": "bob",
  "backend_roles": [
    "human-resources"
  ],
  "attributes": {}
}
```
{% include copy-curl.html %}

最后，这个示例为 `alice` 和 `bob` 都分配了授予他们对安全分析完全访问权限的角色：

```json
PUT /_plugins/_security/api/rolesmapping/security_analytics_full_access
{
  "backend_roles": [],
  "hosts": [],
  "users": [
    "alice",
    "bob"
  ]
}
```
{% include copy-curl.html %}

但是，由于他们拥有不同的后端角色，`alice` 和 `bob` 无法查看彼此的检测器或其结果。

---
## 关于将细粒度访问控制与插件一起使用的说明

当触发器生成告警时，检测器配置、告警本身以及发送到渠道的任何通知可能包含描述正在查询的索引的元数据。按设计，插件必须提取数据并将其作为元数据存储在索引之外。[文档级安全]({{site.url}}{{site.baseurl}}/security/access-control/document-level-security)（DLS）和[字段级安全]({{site.url}}{{site.baseurl}}/security/access-control/field-level-security)（FLS）访问控制旨在保护索引中的数据。但是，一旦数据作为元数据存储在索引之外，有权访问检测器和监视器配置、告警及其通知的用户将能够查看此元数据，并可能推断索引中数据的内容和质量，否则这些信息将被 DLS 和 FLS 访问控制隐藏。

为减少意外用户查看可能描述索引的元数据的机会，我们建议管理员启用基于角色的访问控制，并在向预期用户组分配权限时牢记这些设计元素。有关更多信息，请参阅[按后端角色限制访问](#高级按后端角色限制访问)。
