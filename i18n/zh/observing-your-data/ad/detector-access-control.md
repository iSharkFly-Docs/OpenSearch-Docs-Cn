---
layout: default
title: 异常检测器访问控制
nav_order: 50
parent: 异常检测
has_children: false
redirect_from:
  - /monitoring-plugins/ad/detector-access-control/
---

# 异常检测器访问控制

异常检测与安全插件的资源共享和访问控制框架集成，为异常检测器资源提供文档级授权。这取代了旧版的 `plugins.anomaly_detection.filter_by_backend_roles` 设置，采用更灵活的共享系统，允许资源所有者向用户、角色或后端角色授予特定访问级别。

有关预定义的异常检测角色和权限，请参阅[异常检测安全]({{site.url}}{{site.baseurl}}/observing-your-data/ad/security/)。

有关端到端框架概念和 API，请参阅[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

下表描述了异常检测器资源配置。

| 字段 | 值 |
| :--- | :--- |
| 资源类型 | `anomaly-detector` |
| 系统索引 | `.opendistro-anomaly-detectors` |
| 加入版本 | OpenSearch 3.3 |

当为异常检测器启用资源级授权时，每个检测器的可见性由中央共享记录管理。资源所有者和具有共享能力的用户可以为特定用户、角色或后端角色授予或撤销访问权限。

## 启用异常检测器资源共享

要为异常检测器启用资源共享，您必须将 anomaly-detector 资源类型添加到受保护类型列表中，并在集群范围内启用资源共享。

仅限管理员：这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 `opensearch.yml` 配置文件以启用异常检测器的资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "anomaly-detector"
```
{% include copy.html %}

### 使用集群设置 API 配置

或者，您可以使用集群设置 API 动态启用资源共享：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["anomaly-detector"]
  }
}
```
{% include copy-curl.html %}

在向现有配置添加 anomaly-detector 资源类型时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## 异常检测器访问级别

异常检测为异常检测器文档提供三个预定义的访问级别。这些访问级别决定了被授予检测器资源访问权限的用户可获得的特定权限。

### ad_read_only

`ad_read_only` 只读访问级别授予用户查看和搜索共享异常检测器的能力，但不能修改它们。此访问级别包括以下权限：

```yaml
- 'cluster:admin/opendistro/ad/detector/info'
- 'cluster:admin/opendistro/ad/detector/validate'
- 'cluster:admin/opendistro/ad/detector/preview'
- 'cluster:admin/opendistro/ad/detectors/get'
- 'cluster:admin/opendistro/ad/result/topAnomalies'
```
{% include copy.html %}

### ad_read_write

`ad_read_write` 读写访问级别授予用户对异常检测器操作的完全访问权限，但共享能力除外。此访问级别包括所有读取权限以及写入操作：

```yaml
- "cluster:admin/opendistro/ad/*"
- 'cluster:monitor/*'
- "cluster:admin/ingest/pipeline/delete"
- "cluster:admin/ingest/pipeline/put"
```
{% include copy.html %}

### ad_full_access

`ad_full_access` 完全访问级别授予用户对异常检测器的完全控制权，包括类似所有者的权限，如与其他用户共享资源。此访问级别包括所有异常检测器操作以及资源共享权限：

```yaml
- "cluster:admin/ingest/pipeline/delete"
- "cluster:admin/ingest/pipeline/put"
- "cluster:admin/opendistro/ad/*"
- 'cluster:monitor/*'
- "cluster:admin/security/resource/share"
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在[异常检测 GitHub 仓库](https://github.com/opensearch-project/anomaly-detection/)中创建问题。
{: .note}

## 从旧版框架迁移

启用资源共享并将异常检测器标记为受保护的资源类型后，集群管理员必须运行迁移 API，将现有检测器共享信息从旧版框架传输到新的资源共享系统。

仅限管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

使用以下 API 调用将旧版异常检测器共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".opendistro-anomaly-detectors",
  "username_path": "/user/name",
  "backend_roles_path": "/user/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "anomaly-detector": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 `<replace-with-existing-user>` 替换为应拥有没有明确所有权信息的异常检测器的现有用户的用户名。将 `<select-appropriate-access-level>` 替换为可用的异常检测器访问级别之一：`ad_read_only`、`ad_read_write` 或 `ad_full_access`。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于程序化管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流和用户指南
