---
layout: default
title: 预测器访问控制
parent: 预测
nav_order: 50
has_children: false
---

# 预测器访问控制

预测器资源与安全插件的资源共享和访问控制框架集成，为预测器资源提供文档级授权。这用更灵活的共享系统取代了传统的 `plugins.forecast.filter_by_backend_roles` 设置，允许资源所有者向用户、角色或后端角色授予特定的访问级别。

有关预定义的预测角色和权限，请参阅[预测安全性]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/security/)。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

下表描述了预测器资源配置。

| 字段 | 值 |
| :--- | :--- |
| 资源类型 | `forecaster` |
| 系统索引 | `.opensearch-forecasters` |
| 加入版本 | OpenSearch 3.3 |

当为预测器启用资源级授权时，每个预测器的可见性由中央共享记录控制。资源所有者和具有共享功能的用户可以为特定用户、角色或后端角色授予或撤销访问权限。

## 启用预测器资源共享

要为预测器启用资源共享，您必须将预测器资源类型添加到受保护类型列表，并在集群范围内启用资源共享。

仅限管理员：这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 进行配置

将以下设置添加到您的 `opensearch.yml` 配置文件以为预测器启用资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "forecaster"
```
{% include copy.html %}

### 使用集群设置 API 进行配置

或者，您可以使用集群设置 API 动态启用资源共享：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["forecaster"]
  }
}
```
{% include copy-curl.html %}

在将预测器资源类型添加到现有配置时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## 预测器访问级别

预测提供了三个预定义的预测器文档访问级别。这些访问级别决定授予已获得预测器资源访问权限的用户的特定权限。

### forecast_read_only

`forecast_read_only` 只读访问级别授予用户查看和搜索共享预测器的能力，但不能修改它们。此访问级别包括以下权限：

```yaml
- 'cluster:admin/plugin/forecast/forecaster/info'
- 'cluster:admin/plugin/forecast/forecaster/stats'
- 'cluster:admin/plugin/forecast/forecaster/suggest'
- 'cluster:admin/plugin/forecast/forecaster/validate'
- 'cluster:admin/plugin/forecast/forecasters/get'
- 'cluster:admin/plugin/forecast/forecaster/info'
- 'cluster:admin/plugin/forecast/result/topForecasts'
```
{% include copy.html %}

### forecast_read_write

`forecast_read_write` 读写访问级别授予用户对预测器操作的完全访问权限，但不包括共享功能。此访问级别包括所有读取权限以及写入操作：

```yaml
- 'cluster:admin/plugin/forecast/*'
- 'cluster:monitor/*'
- 'cluster:admin/settings/update'
```
{% include copy.html %}

### forecast_full_access

`forecast_full_access` 完全访问级别授予用户对预测器的完全控制，包括类似所有者的权限，例如与其他用户共享资源。此访问级别包括所有预测器操作以及资源共享权限：

```yaml
- 'cluster:admin/plugin/forecast/*'
- 'cluster:monitor/*'
- 'cluster:admin/settings/update'
- "cluster:admin/security/resource/share"
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在[异常检测 GitHub 存储库](https://github.com/opensearch-project/anomaly-detection/)中创建问题。
{: .note}

## 从传统框架迁移

在启用资源共享并将预测器标记为受保护的资源类型后，集群管理员必须运行迁移 API 以将现有预测器共享信息从传统框架传输到新的资源共享系统。

仅限管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

使用以下 API 调用将传统预测器共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opensearch-forecasters",
  "username_path": "/user/name",
  "backend_roles_path": "/user/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "forecaster": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 `<replace-with-existing-user>` 替换为应拥有没有明确所有权信息的预测器的现有用户的用户名。将 `<select-appropriate-access-level>` 替换为可用的预测器访问级别之一：`forecast_read_only`、`forecast_read_write` 或 `forecast_full_access`。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于编程管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流程和用户指南
