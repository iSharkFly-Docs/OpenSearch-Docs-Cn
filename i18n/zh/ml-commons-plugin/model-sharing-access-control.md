---
layout: default
title: 通过资源共享的模型访问控制
parent: 集成 ML 模型
has_children: false
nav_order: 30
---

# 通过资源共享的模型访问控制

在 ML Commons 中，对模型的访问通过[模型组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/#model-groups)进行控制——特定模型的版本集合，共享相同的访问权限。ML Commons 与安全插件的资源共享和访问控制框架集成，为这些模型组资源提供文档级别的授权。

这种资源共享方法是控制模型组访问的新方法，比[原始模型访问控制系统]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)提供更灵活的共享功能。资源所有者可以为单个模型组的用户、角色或后端角色授予特定的访问级别。

有关端到端框架概念和 API，请参见[资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/)。
{: .note}

## 资源配置

下表描述了机器学习（ML）模型组资源配置。

| 字段 | 值 |
| :--- | :--- |
| 资源类型 | `ml-model-group` |
| 系统索引 | `.plugins-ml-model-group` |
| 引入版本 | OpenSearch 3.3 |

当为 ML 模型组启用资源级别授权时，每个模型组的可见性由中央共享记录控制。资源所有者和具有共享能力的用户可以为特定用户、角色或后端角色授予或撤销访问权限。

## 启用 ML 模型组资源共享

要为 ML 模型组启用资源共享，您必须将 ml-model-group 资源类型添加到受保护类型列表中，并在集群范围内启用资源共享。

仅限管理员：这些设置只能由具有超级管理员权限的集群管理员配置。
{: .important }

### 使用 opensearch.yml 配置

将以下设置添加到您的 `opensearch.yml` 配置文件以为 ML 模型组启用资源共享：

```yaml
plugins.security.resource_sharing.enabled: true
plugins.security.system_indices.enabled: true
plugins.security.resource_sharing.protected_types:
  - "ml-model-group"
```
{% include copy.html %}

### 使用集群设置 API 配置

或者，您可以使用集群设置 API 动态启用资源共享：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.security.resource_sharing.enabled": true,
    "plugins.security.resource_sharing.protected_types": ["ml-model-group"]
  }
}
```
{% include copy-curl.html %}

在将 ml-model-group 资源类型添加到现有配置时，请在 `protected_types` 数组中包含所有先前配置的资源类型。
{: .note}

## ML 模型组访问级别

ML Commons 为 ML 模型组文档提供三个预定义的访问级别。这些访问级别确定授予已被授予模型组资源访问权限的用户的特定权限。

### ml_read_only

`ml_read_only` 只读访问级别授予用户查看和搜索共享的 ML 模型组但不能修改它们的能力。此访问级别包括以下权限：

```yaml
- "cluster:admin/opensearch/ml/model_groups/get"
- "cluster:admin/opensearch/ml/models/get"
```
{% include copy.html %}

### ml_read_write

`ml_read_write` 读写访问级别授予用户对 ML 模型组操作的完全访问权限，但共享功能除外。此访问级别包括所有读取权限以及写入操作：

```yaml
- "cluster:admin/opensearch/ml/*"
```
{% include copy.html %}

### ml_full_access

`ml_full_access` 完全访问级别授予用户对 ML 模型组的完全控制，包括类似所有者的权限，例如与其他用户共享资源。此访问级别包括所有 ML 模型组操作以及资源共享权限：

```yaml
- "cluster:admin/opensearch/ml/*"
- "cluster:admin/security/resource/share"
```
{% include copy.html %}

这些访问级别是预定义的，无法修改。要请求其他访问级别，请在 [ML Commons GitHub 仓库](https://github.com/opensearch-project/ml-commons/)中创建问题。
{: .note}

## 从旧框架迁移

在启用资源共享并将 ML 模型组标记为受保护的资源类型后，集群管理员必须运行迁移 API 将现有模型组共享信息从旧框架传输到新的资源共享系统。

仅限管理员：迁移 API 只能由具有超级管理员或 REST 管理员权限的集群管理员执行。
{: .important }

使用以下 API 调用将旧的 ML 模型组共享数据迁移到资源共享框架：

```json
POST _plugins/_security/api/resources/migrate
{
  "source_index": ".plugins-ml-model-group",
  "username_path": "/owner/name",
  "backend_roles_path": "/owner/backend_roles",
  "default_owner": "<replace-with-existing-user>",
  "default_access_level": {
    "ml-model-group": "<select-appropriate-access-level>"
  }
}
```
{% include copy-curl.html %}

将 `<replace-with-existing-user>` 替换为应拥有没有明确所有权信息的 ML 模型组的现有用户的用户名。将 `<select-appropriate-access-level>` 替换为可用的 ML 模型组访问级别之一：`ml_read_only`、`ml_read_write` 或 `ml_full_access`。

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于程序化管理的 REST API 参考
- [资源访问管理]({{site.url}}{{site.baseurl}}/dashboards/management/resource-sharing/) -- UI 工作流程和用户指南
