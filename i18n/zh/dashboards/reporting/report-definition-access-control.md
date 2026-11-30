---
layout: default
title: 报告定义访问控制
nav_order: 40
parent: 报告
redirect_from:
  - /reporting/report-definition-access-control/
---

# 报告定义访问控制

报告插件与安全插件的资源共享和访问控制框架集成，为报告定义记录提供文档级授权。这用更灵活的共享系统取代了旧版 plugins.alerting.filter_by_backend_roles 设置，允许资源所有者向用户、角色或后端角色授予特定访问级别。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

下表描述了报告定义资源配置。

| 字段 | 值                             |
| :--- |:----------------------------------|
| 资源类型 | report-definition               |
| 系统索引 | .opendistro-reports-definitions |
| 加入版本 | OpenSearch 3.5                    |

当为报告定义启用资源级授权时，每个报告定义的可见性由中央共享记录管理。资源所有者和具有共享功能的用户可以为特定用户、角色或后端角色授予或撤销访问权限。

## 启用报告定义资源共享

要启用报告定义的资源共享，您必须将报告定义资源类型添加到受保护类型列表中并在集群范围内启用资源共享。

仅限管理员: 这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 opensearch.yml 配置文件以启用报告定义的资源共享:

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "report-definition"
```
{% include copy.html %}

### 使用集群设置 API 配置

或者，您可以使用集群设置 API 动态启用资源共享:

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["report-definition"]
  }
}
```
{% include copy-curl.html %}

将报告定义资源类型添加到现有配置时，请在 protected_types 数组中包含所有先前配置的资源类型。
{: .note}

## 报告定义访问级别

报告提供以下预定义的报告定义文档访问级别。这些访问级别确定授予已被授予报告定义资源访问权限的用户的特定权限。

### rd_read_only

rd_read_only 只读访问级别授予用户查看和搜索共享报告定义的能力，但不能修改它们。此访问级别包括以下权限:

```yaml
- "cluster:admin/opendistro/reports/definition/get"
- "cluster:admin/opendistro/reports/definition/list"
- "cluster:admin/opendistro/reports/instance/get"
- "cluster:admin/opendistro/reports/instance/list"
- "cluster:admin/opendistro/reports/menu/download"
```
{% include copy.html %}

### rd_read_write

rd_read_write 读写访问级别授予用户对报告定义操作的完全访问权限，但不包括共享功能。此访问级别包括所有读取权限加上写入操作:

```yaml
- "cluster:admin/opendistro/reports/definition/*"
- "cluster:admin/opendistro/reports/instance/*"
- "cluster:admin/opendistro/reports/menu/download"
```
{% include copy.html %}

### rd_full_access

rd_full_access 完全访问级别授予用户对报告定义的完全控制，包括类似所有者的权限，如与其他用户共享资源。此访问级别包括所有报告定义操作加上资源共享权限:

```yaml
- "cluster:admin/opendistro/reports/definition/*"
- "cluster:admin/opendistro/reports/instance/get"
- "cluster:admin/opendistro/reports/instance/list"
- "cluster:admin/opendistro/reports/menu/download"
- "cluster:admin/security/resource/share"
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在[报告 GitHub 仓库](https://github.com/opensearch-project/reporting/)中创建问题。
{: .note}

## 从旧版框架迁移

启用资源共享并将报告定义标记为受保护资源类型后，集群管理员必须运行迁移 API 以将现有报告定义共享信息从旧版框架传输到新的资源共享系统。

仅限管理员: 迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

使用以下 API 调用将旧版报告定义共享数据迁移到资源共享框架:

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opendistro-reports-definitions",
  "username_path": "/user/name",
  "backend_roles_path": "/user/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "report-definition": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 <replace-with-existing-user> 替换为应拥有没有明确所有权信息的报告定义的现有用户的用户名。将 <select-appropriate-access-level> 替换为可用的报告定义访问级别之一: rd_read_only、rd_read_write 或 rd_full_access。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于编程管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流程和用户指南
- [报告实例访问控制]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-instance-access-control/) -- 报告实例的访问控制
