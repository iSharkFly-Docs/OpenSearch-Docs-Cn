---
layout: default
title: OpenSearch Dashboards 多租户
nav_order: 140
has_children: true
has_toc: false
redirect_from:
  - /security/multi-tenancy/
---

# OpenSearch Dashboards 多租户

OpenSearch Dashboards 中的*租户*是用于保存索引模式、可视化、仪表板和其他 OpenSearch Dashboards 对象的空间。OpenSearch 允许用户创建多个租户以满足多种用途。租户对于与其他 OpenSearch Dashboards 用户安全共享你的工作非常有用。你可以控制哪些角色可以访问租户，以及这些角色是具有读取还是写入访问权限。默认情况下，所有 OpenSearch Dashboards 用户都可以访问两个独立的租户：全局租户和私有租户。多租户还提供了创建自定义租户的选项。

- **全局** -- 此租户在每个 OpenSearch Dashboards 用户之间共享。它允许在有权访问它的用户之间共享对象。
- **私有** -- 此租户对每个用户是独占的，不能共享。它不允许你访问用户的全局租户创建的路由或索引模式。
- **自定义** -- 管理员可以创建自定义租户并将其分配给特定角色。创建后，这些租户可以为特定用户组提供空间。

OpenSearch Dashboards 中的全局租户不会将其内容与私有租户同步。当你在全局租户中进行修改时，这些更改仅限于全局租户。它们不会自动镜像或复制到私有租户中。对私有和全局租户的一些示例更改包括以下内容：

- 更改高级设置
- 创建可视化
- 创建索引模式

举一个实际的例子，你可能使用私有租户进行探索性工作，在 `analysts` 租户中与团队创建详细的可视化，并在 `executive` 租户中为公司领导层维护摘要仪表板。

如果你与某人共享可视化或仪表板，你可以看到 URL 中包含租户：

```
http://<opensearch_dashboards_host>:5601/app/opensearch-dashboards?security_tenant=analysts#/visualize/edit/c501fa50-7e52-11e9-ae4e-b5d69947d32e?_g=()
```

## 后续步骤

要开始使用租户，请参阅[多租户配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/multi-tenancy-config/)以获取有关启用多租户、添加租户和为租户分配角色的信息。

有关对多租户配置进行动态更改的信息，请参阅 [OpenSearch Dashboards 中的动态配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/dynamic-config/)。
