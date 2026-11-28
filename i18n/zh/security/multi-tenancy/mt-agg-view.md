---
layout: default
title: 保存对象的多租户聚合视图
parent: OpenSearch Dashboards 多租户
nav_order: 150
---

# OpenSearch Dashboards 多租户保存对象聚合视图

这是在 OpenSearch 2.4 中发布的实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅 [Dashboards 对象共享](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/2249) GitHub issue。有关多租户未来发展的更全面视图，请参阅 [Dashboards 对象共享](https://github.com/opensearch-project/security/issues/1869) issue。
{: .warning}

保存对象的聚合视图允许有权访问多个租户的用户在单个视图中查看与这些租户关联的所有保存对象，而无需在租户之间切换。这包括用户创建的租户和与用户共享的租户。聚合视图在保存对象表中引入了一个租户下拉菜单和列，使用户可以选择按租户筛选并显示其关联的保存对象。

一旦你识别出感兴趣的保存对象，就可以切换到该租户以使用该对象。

要访问保存对象，请展开顶部菜单并选择 **Management > Dashboards Management > Saved Objects**。保存对象窗口将打开。默认情况下，显示用户有权限的所有租户以及与这些租户关联的所有保存对象。

作为实验性功能，保存对象的聚合视图保留在功能标志后面，必须在 `opensearch_dashboards.yml` 文件中启用该功能才能使用。有关更多信息，请参阅[启用聚合视图](#启用保存对象的聚合视图)。
{: .note }

### 功能优势

- 在一个屏幕上实现所有保存对象的聚合视图，使你可以快速定位感兴趣的对象并确定与其关联的租户。一旦你定位到对象，就可以选择适当的租户并使用该对象。
- 此功能还向保存对象表添加了一个租户下拉菜单，允许你按租户及其关联的保存对象筛选视图。

### 未来发展计划

在后续版本中，我们计划扩展此功能的功能，包括能够直接从聚合视图执行操作以及在无需首先选择特定租户的情况下共享项目。从长远来看，OpenSearch 计划发展多租户，使其成为一个更加灵活的用户间对象共享工具，并采用更复杂的方式来分配促进共享的角色和权限。要了解有关未来版本中提议功能的更多信息，请参阅 GitHub issue [Dashboards 对象共享](https://github.com/opensearch-project/security/issues/1869)。

### 已知限制

在开发的第一个实验阶段，在启用该功能并在测试环境中使用之前，应注意一些限制：

* 该功能只能在新集群中使用。目前，该功能不支持已在使用的集群。
* 此外，该功能应仅在测试环境中使用，而不是在生产环境中使用。
* 最后，一旦在测试集群中启用并使用了该功能，就无法为该集群禁用该功能。在使用该功能处理租户和保存对象后禁用该功能可能导致保存对象丢失，并可能影响租户间功能。这可能在以下三种方式之一禁用该功能时发生：使用[功能标志](#启用保存对象的聚合视图)禁用聚合视图功能；使用传统的[多租户配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/multi-tenancy-config/)设置禁用多租户；或使用[动态配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/dynamic-config/)设置禁用多租户。

这些限制将在即将发布的版本中解决。

## 启用保存对象的聚合视图

默认情况下，保存对象表中的聚合视图是禁用的。要启用该功能，请将 `opensearch_security.multitenancy.enable_aggregation_view` 标志添加到 `opensearch_dashboards.yml` 文件中并将其设置为 `true`：

`opensearch_security.multitenancy.enable_aggregation_view: true`

启用该功能后，你可以启动新集群，然后启动 Dashboards。

## 在聚合视图中工作

选择 **Tenant** 下拉箭头以显示用户可用的租户列表。菜单打开时，你可以选择多个租户。每次在菜单中选择一个租户时，保存对象列表将按该租户和名称旁边带有复选标记的任何其他租户进行筛选。

<img src="{{site.url}}{{site.baseurl}}/images/Security/Tenant_column.png" alt="强调租户列的 Dashboards 保存对象视图" width="500">
   
指定完租户后，选择菜单外的任何位置以折叠它。
* 标题列显示可用保存对象的名称。
* 租户列显示与保存对象关联的租户。
* 此外，租户下拉菜单标签旁边的红色框中显示了用于筛选的租户数量。

<img src="{{site.url}}{{site.baseurl}}/images/Security/ten-filter-results.png" alt="Dashboards 保存对象租户筛选" width="700">

使用 **Type** 下拉菜单按类型筛选保存对象。**Type** 下拉菜单的行为与 **Tenant** 下拉菜单的行为相同。

### 选择和使用保存对象

识别要使用的保存对象后，请按照以下步骤访问该对象：

1. 注意租户列中与对象关联的租户。
1. 在窗口右上角，打开用户菜单并选择 **Switch tenants**。
<br><img src="{{site.url}}{{site.baseurl}}/images/Security/switch_tenant.png" alt="在用户菜单中切换租户" width="425">
1. 在 **Select your tenant** 窗口中，选择全局或私有选项，或其中一个自定义租户选项，以指定正确的租户。选择 **Confirm** 按钮。租户变为活动状态并显示在用户菜单中。
1. 租户活动后，你可以使用操作列中的控件来处理与该租户关联的保存对象。
<img src="{{site.url}}{{site.baseurl}}/images/Security/actions.png" alt="操作列控件" width="700">

当租户处于非活动状态时，你无法使用操作列控件来处理其关联的对象。要使用这些对象，请按照上述步骤使租户处于活动状态。
{: .note }
