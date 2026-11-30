---
layout: default
title: 通知访问控制
nav_order: 30
parent: 通知
has_children: false
---

# 通知访问控制

通知与安全插件的资源共享和访问控制框架集成，为通知配置提供文档级授权。通知配置是通道的底层文档，因此共享配置可控制对相应通道的访问。资源共享替换了旧的 `opensearch.notifications.general.filter_by_backend_roles` 设置，并允许资源所有者向用户、角色或后端角色授予特定的访问级别。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

下表描述了通知配置资源。

| 字段 | 值 |
| :--- | :--- |
| 资源类型 | `notification_config` |
| 系统索引 | `.opensearch-notifications-config` |
| 加入版本 | 3.9 版本引入 |

当启用资源级授权时，每个通知配置的可见性由中央共享记录控制。资源所有者和具有共享功能的用户可以为特定用户、角色或后端角色授予或撤销访问权限。当用户列出通知配置或通道时，响应仅包含用户拥有或与用户共享的配置。

## 启用通知资源共享

要为通知启用资源共享，请将通知配置资源类型添加到受保护类型列表中，并在集群范围内启用资源共享。

仅限管理员：这些设置只能由具有更新集群设置权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 `opensearch.yml` 配置文件以启用通知的资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "notification_config"
```
{% include copy.html %}

添加到 `opensearch.yml` 的设置在集群重启后生效。

### 使用集群设置 API 配置

要在不重启集群的情况下启用资源共享，请使用集群设置 API：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["notification_config"]
  }
}
```
{% include copy-curl.html %}

`plugins.security.system_indices.enabled` 设置无法使用集群设置 API 更新，因此请在 `opensearch.yml` 中设置它。

将通知配置资源类型添加到现有配置时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## 通知访问级别

通知为通知配置文档提供三个预定义的访问级别。每个访问级别确定用户可以对与其共享的通知配置执行的操作。

### notifications_read_only

`notifications_read_only` 只读访问级别授予用户查看共享通知配置和通道的能力，但不能修改它们。此访问级别包括以下权限：

```yaml
- 'cluster:admin/opensearch/notifications/configs/get'
- 'cluster:admin/opensearch/notifications/channels/get'
- 'cluster:admin/opensearch/notifications/features'
```
{% include copy.html %}

### notifications_read_write

`notifications_read_write` 读写访问级别授予用户对通知配置操作的完全访问权限，但共享功能除外。此访问级别包括所有读取权限以及写入和发送操作：

```yaml
- 'cluster:admin/opensearch/notifications/configs/*'
- 'cluster:admin/opensearch/notifications/channels/get'
- 'cluster:admin/opensearch/notifications/features'
- 'cluster:admin/opensearch/notifications/feature/send'
- 'cluster:admin/opensearch/notifications/test_notification'
```
{% include copy.html %}

### notifications_full_access

`notifications_full_access` 完全访问级别授予用户对通知配置的完全控制，包括类似所有者的权限，如与其他用户共享资源。此访问级别包括所有通知操作以及资源共享权限：

```yaml
- 'cluster:admin/opensearch/notifications/configs/*'
- 'cluster:admin/opensearch/notifications/channels/get'
- 'cluster:admin/opensearch/notifications/features'
- 'cluster:admin/opensearch/notifications/feature/send'
- 'cluster:admin/opensearch/notifications/test_notification'
- 'cluster:admin/security/resource/share'
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在 [Notifications GitHub 仓库](https://github.com/opensearch-project/notifications/)中创建问题。
{: .note}

## 从旧框架迁移

在启用资源共享并将通知配置资源类型标记为受保护后，集群管理员必须运行迁移 API，将现有通知共享信息从旧框架传输到新的资源共享系统。在运行迁移之前，现有通知配置没有共享记录，因此所有用户（包括创建它们的用户）都无法访问它们。

仅限管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

通知配置文档在 `metadata.access` 下跟踪其授权的后端角色，并且不存储每个用户的所有者。将 `backend_roles_path` 设置为 `/metadata/access`。`username_path` 参数是必需的且不能为空，因此将其指向通知文档不包含的字段，如 `/metadata/owner`。路径解析为无值，因此所有权回退到 `default_owner`。

使用以下 API 调用将旧通知共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opensearch-notifications-config",
  "username_path": "/metadata/owner",
  "backend_roles_path": "/metadata/access",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "notification_config": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 `<replace-with-existing-user>` 替换为应该拥有通知配置的现有用户的用户名。由于通知文档不携带所有者名称，因此每个迁移的配置都归属于此用户。将 `<select-appropriate-access-level>` 替换为可用的通知访问级别之一：`notifications_read_only`、`notifications_read_write` 或 `notifications_full_access`。迁移以此访问级别与存储在其 `metadata.access` 字段中的后端角色共享每个配置。如果省略 `default_access_level`，迁移将使用 `notifications_read_only`。没有后端角色的配置在没有共享的情况下迁移，因此只有默认所有者可以访问它们。

## 相关文档

以下页面提供有关资源共享的更多信息：

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/)
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/)
