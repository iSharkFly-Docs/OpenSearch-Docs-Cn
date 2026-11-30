---
layout: default
title: 告警资源访问控制
nav_order: 50
parent: 告警
has_children: false
---

# 告警资源访问控制

告警与安全插件的资源共享和访问控制框架集成，为监控器和工作流提供文档级授权。这取代了旧版的 `plugins.alerting.filter_by_backend_roles` 设置，采用更灵活的共享系统，允许资源所有者向用户、角色或后端角色授予特定访问级别。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

告警注册两种资源类型，都存储在同一个配置索引中。下表描述了告警资源配置。

| 资源类型 | 系统索引 | 加入版本 |
| :--- | :--- | :--- |
| `monitor` | `.opendistro-alerting-config` | OpenSearch 3.8 |
| `alerting-workflow` | `.opendistro-alerting-config` | OpenSearch 3.8 |

工作流资源类型命名为 `alerting-workflow`，以避免与 Flow Framework 插件注册的 `workflow` 资源类型名称冲突。由于两种告警类型共享 `.opendistro-alerting-config` 索引，框架通过每个文档中的字段来区分它们。

当启用资源级授权时，每个监控器和工作流的可见性由中央共享记录管理。资源所有者和具有共享能力的用户可以为特定用户、角色或后端角色授予或撤销访问权限。

告警和评论从属于它们的监控器。它们不是注册的资源类型，因此对它们的访问派生自对产生它们的监控器的访问。可以访问监控器的用户可以读取其告警。添加评论需要具有读写或完全访问级别的监控器访问权限。

## 启用告警资源共享

要为告警启用资源共享，请将告警资源类型添加到受保护类型列表中，并在集群范围内启用资源共享。

仅限管理员：这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 `opensearch.yml` 配置文件以启用告警的资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "monitor"
  - "alerting-workflow"
```
{% include copy.html %}

### 使用集群设置 API 配置

或者，您可以使用集群设置 API 动态启用资源共享：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["monitor", "alerting-workflow"]
  }
}
```
{% include copy-curl.html %}

在向现有配置添加告警资源类型时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## 告警访问级别

告警提供三个预定义的访问级别，适用于 `monitor` 和 `alerting-workflow` 资源类型。这些访问级别决定了被授予监控器或工作流资源访问权限的用户可获得的特定权限。

### alerting_read_only

`alerting_read_only` 只读访问级别授予用户查看和搜索共享监控器、工作流及其告警的能力，但不能修改它们。此访问级别包括以下权限：

```yaml
- 'cluster:admin/opendistro/alerting/monitor/get'
- 'cluster:admin/opendistro/alerting/monitor/search'
- 'cluster:admin/opendistro/alerting/alerts/get'
- 'cluster:admin/opensearch/alerting/workflow/get'
- 'cluster:admin/opensearch/alerting/workflow_alerts/get'
- 'cluster:admin/opensearch/alerting/findings/get'
- 'cluster:admin/opendistro/alerting/destination/get'
```
{% include copy.html %}

### alerting_read_write

`alerting_read_write` 读写访问级别授予用户对监控器和工作流操作（包括告警和评论）的完全访问权限，但共享能力除外。此访问级别包括所有读取权限以及写入操作：

```yaml
- 'cluster:admin/opendistro/alerting/monitor/*'
- 'cluster:admin/opensearch/alerting/workflow/*'
- 'cluster:admin/opendistro/alerting/alerts/*'
- 'cluster:admin/opensearch/alerting/workflow_alerts/*'
- 'cluster:admin/opensearch/alerting/findings/*'
- 'cluster:admin/opendistro/alerting/destination/*'
- 'cluster:admin/opensearch/alerting/comments/*'
```
{% include copy.html %}

### alerting_full_access

`alerting_full_access` 完全访问级别授予用户对监控器或工作流的完全控制权，包括类似所有者的权限，如与其他用户共享资源。此访问级别包括所有读写权限以及远程索引和资源共享权限：

```yaml
- 'cluster:admin/opendistro/alerting/monitor/*'
- 'cluster:admin/opensearch/alerting/workflow/*'
- 'cluster:admin/opendistro/alerting/alerts/*'
- 'cluster:admin/opensearch/alerting/workflow_alerts/*'
- 'cluster:admin/opensearch/alerting/findings/*'
- 'cluster:admin/opendistro/alerting/destination/*'
- 'cluster:admin/opensearch/alerting/comments/*'
- 'cluster:admin/opensearch/alerting/remote/indexes/get'
- 'cluster:admin/security/resource/share'
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在[告警 GitHub 仓库](https://github.com/opensearch-project/alerting/)中创建问题。
{: .note}

## 从旧版框架迁移

启用资源共享并将告警资源类型标记为受保护后，集群管理员必须运行迁移 API，将现有监控器和工作流共享信息从旧版框架传输到新的资源共享系统。

仅限管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

两种告警资源类型存储在同一个索引中，但在不同路径下保留所有者信息（`monitor.user` 和 `workflow.user`）。告警在其资源提供程序上声明这些按类型的路径，因此框架为每个文档从正确的路径读取所有者。请求级别的 `username_path` 和 `backend_roles_path` 参数仍然是必需的，并用作回退。

使用以下 API 调用将旧版告警共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opendistro-alerting-config",
  "username_path": "/monitor/user/name",
  "backend_roles_path": "/monitor/user/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "monitor": "<select-appropriate-access-level>",
    "alerting-workflow": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 `<replace-with-existing-user>` 替换为应拥有没有明确所有权信息的监控器和工作流的现有用户的用户名。将 `<select-appropriate-access-level>` 替换为可用的告警访问级别之一：`alerting_read_only`、`alerting_read_write` 或 `alerting_full_access`。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于程序化管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流和用户指南
- [告警安全]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/security/) -- 内置告警角色和旧版后端角色过滤
