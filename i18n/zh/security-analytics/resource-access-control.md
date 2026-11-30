---
layout: default
title: 安全分析资源访问控制
nav_order: 3
has_children: false
---

# 安全分析资源访问控制

安全分析与安全插件的资源共享和访问控制框架集成，为检测器和关联规则提供文档级授权。这取代了传统的 `plugins.security_analytics.filter_by_backend_roles` 设置，提供了一个更灵活的共享系统，允许资源所有者向用户、角色或后端角色授予特定的访问级别。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

安全分析注册了两种资源类型。下表描述了安全分析资源配置。

| 资源类型 | 系统索引 | 加入版本 |
| :--- | :--- | :--- |
| `detector` | `.opensearch-sap-detectors-config` | OpenSearch 3.8 |
| `correlation-rule` | `.opensearch-sap-correlation-rules-config` | OpenSearch 3.8 |

启用资源级授权后，每个检测器和关联规则的可见性都由一个中央共享记录管理。资源所有者和具有共享能力的用户可以为特定的用户、角色或后端角色授予或撤销访问权限。

## 启用安全分析资源共享

要为安全分析启用资源共享，需要将安全分析资源类型添加到受保护类型列表，并在集群范围内启用资源共享。

仅管理员：这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 `opensearch.yml` 配置文件以启用安全分析的资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "detector"
  - "correlation-rule"
```
{% include copy.html %}

### 使用集群设置 API 配置

或者，您可以使用集群设置 API 动态启用资源共享：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["detector", "correlation-rule"]
  }
}
```
{% include copy-curl.html %}

在向现有配置添加安全分析资源类型时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## 安全分析访问级别

安全分析提供了三个预定义的访问级别，适用于 `detector` 和 `correlation-rule` 资源类型。这些访问级别决定了被授予访问检测器或关联规则资源的用户所获得的特定权限。

### sa_read_only

`sa_read_only` 只读访问级别授予用户查看和搜索共享资源的能力，但不能修改它们。对于检测器，此访问级别包括以下权限：

```yaml
- 'cluster:admin/opensearch/securityanalytics/detector/get'
- 'cluster:admin/opensearch/securityanalytics/detector/search'
- 'cluster:admin/opensearch/securityanalytics/alerts/get'
- 'cluster:admin/opensearch/securityanalytics/findings/get'
- 'cluster:admin/opensearch/securityanalytics/mapping/get'
- 'cluster:admin/opensearch/securityanalytics/mapping/view/get'
```
{% include copy.html %}

对于关联规则，此访问级别包括以下权限：

```yaml
- 'cluster:admin/opensearch/securityanalytics/correlation/rule/search'
- 'cluster:admin/opensearch/securityanalytics/correlations/list'
- 'cluster:admin/opensearch/securityanalytics/correlations/findings'
- 'cluster:admin/opensearch/securityanalytics/correlationAlerts/get'
```
{% include copy.html %}

### sa_read_write

`sa_read_write` 读写访问级别授予用户对资源操作的完全访问权限，但不包括共享功能。对于检测器，此访问级别包括以下权限：

```yaml
- 'cluster:admin/opensearch/securityanalytics/detector/*'
- 'cluster:admin/opensearch/securityanalytics/alerts/*'
- 'cluster:admin/opensearch/securityanalytics/findings/*'
- 'cluster:admin/opensearch/securityanalytics/mapping/*'
- 'cluster:admin/opensearch/securityanalytics/rule/*'
```
{% include copy.html %}

对于关联规则，此访问级别包括以下权限：

```yaml
- 'cluster:admin/index/correlation/rules/*'
- 'cluster:admin/opensearch/securityanalytics/correlation/rule/search'
- 'cluster:admin/opensearch/securityanalytics/correlations/*'
- 'cluster:admin/opensearch/securityanalytics/correlationAlerts/*'
```
{% include copy.html %}

### sa_full_access

`sa_full_access` 完全访问级别授予用户对资源的完全控制权，包括类似所有者的权限，例如与其他用户共享资源。此访问级别包括该资源类型的所有读写权限以及资源共享权限：

```yaml
- 'cluster:admin/security/resource/share'
```
{% include copy.html %}

这些访问级别是预定义的，不能修改。要请求额外的访问级别，请在[安全分析 GitHub 存储库](https://github.com/opensearch-project/security-analytics/)中创建一个问题。
{: .note}

## 从旧框架迁移

在启用资源共享并将安全分析资源类型标记为受保护后，集群管理员必须运行迁移 API，将现有的检测器和关联规则共享信息从旧框架传输到新的资源共享系统。每个资源索引运行一次迁移。

仅管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

使用以下 API 调用将旧的检测器共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opensearch-sap-detectors-config",
  "username_path": "/user/name",
  "backend_roles_path": "/user/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "detector": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

再次运行迁移来处理关联规则索引，使用 `.opensearch-sap-correlation-rules-config` 作为 `source_index`，使用 `correlation-rule` 作为 `default_access_level` 键。

将 `<replace-with-existing-user>` 替换为应该拥有没有明确所有权信息的资源的现有用户的用户名。将 `<select-appropriate-access-level>` 替换为可用的安全分析访问级别之一：`sa_read_only`、`sa_read_write` 或 `sa_full_access`。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于程序化管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流程和用户指南
- [OpenSearch 安全分析的安全性]({{site.url}}{{site.baseurl}}/security-analytics/security/) -- 基本权限和旧的后端角色过滤
