---
layout: default
title: 资源访问管理
parent: Dashboards 管理
nav_order: 30
---

# 资源访问管理
**3.3 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的资源共享为插件定义的各个资源提供细粒度的文档级访问控制。此功能扩展了 OpenSearch 基于角色的访问控制，允许资源所有者指定谁可以访问资源以及他们拥有什么级别的访问权限，包括只读或读写权限。使用 OpenSearch Dashboards 进行日常访问管理，使用**开发工具**控制台进行自动化和批量操作。

如果资源共享功能在 OpenSearch Dashboards 中不可见，请联系您的 OpenSearch 管理员启用该功能并分配适当的权限。
{: .note}

**资源**是插件创建并存储在受保护系统索引中的文档，例如机器学习 (ML) 模型组、异常检测器、报告定义或 Flow Framework 工作流。

下表列出了默认资源访问权限，这由用户的角色和与资源的关系决定。

| 用户 | 访问权限 |
|---|---|
| 资源创建者 | 完全访问权限(查看、编辑、删除和共享) |
| 超级管理员 | 完全访问权限 |
| 其他用户 | 除非资源与他们共享，否则无访问权限 |

在您与特定用户、角色或后端角色共享资源后，该资源对这些用户在 OpenSearch Dashboards 中变得可见，OpenSearch Dashboards 根据每个用户的身份、权限和资源共享配置过滤资源列表。

## 前提条件

要在 OpenSearch Dashboards 中使用资源共享，您必须满足以下前提条件:

* 管理员已授予您资源插件的集群权限。您需要这些权限来创建资源。
* 您拥有资源、您是超级管理员，或者所有者已与您共享资源。
* 管理员已启用以下设置:
    ```yaml
    plugins.security.resource_sharing.enabled: true
    plugins.security.resource_sharing.protected_types: ["<resource-type>"]
    plugins.security.system_indices.enabled: true
    ```
    {% include copy.html %}

    有关这些设置的更多信息，请参阅[配置资源共享]({{site.url}}{{site.baseurl}}/security/access-control/resources/#configuring-resource-sharing)。

## 管理所有资源类型的访问

**资源访问管理**页面列出了您可以访问的任何受保护类型的资源，并允许您在一个地方管理它们的共享。按照以下步骤查看和管理资源的访问:

1. 在顶部菜单中，转到**管理** > **资源访问管理**。

1. 在**资源**面板的右上角，从下拉列表中选择资源类型。表格列出了该类型中您可以访问的资源，并在**所有者**列中显示每个资源的所有者。**共享对象**列列出了资源共享的用户、角色和后端角色及其访问级别，如果资源是私有的则显示**未共享**。如果没有资源显示，请创建资源或请管理员或资源所有者与您共享一个。

   下图显示了异常检测器资源类型的**资源**面板。

   ![资源面板列出异常检测器及其资源 ID、所有者以及每个检测器共享的用户和角色]({{site.url}}{{site.baseurl}}/images/resource-sharing/4-after-selecting-resource.png)

1. 在**操作**列中，为私有资源选择**共享**，或为已共享的资源选择**更新访问**。这些选项仅对您拥有的资源或所有者授予您共享权限的资源显示。超级管理员可以共享任何资源。

1. 在**共享资源**或**更新访问**对话框中，从**访问级别**下拉列表中选择访问级别。在**共享资源**对话框中，首先选择**添加访问级别**以显示字段。

1. 在**用户**、**角色**和**后端角色**字段中输入您要授予此级别访问权限的用户、角色和后端角色。要向所有用户授予访问权限，请在**用户**字段中输入星号 (`*`)。

1. 要向另一组用户授予不同级别的访问权限，请选择**添加访问级别**并重复前面两个步骤。要删除访问级别，请选择**移除**。

1. 选择**共享**或**更新访问**以应用更改。移除访问权限会立即对受影响的用户隐藏资源。

## 从插件页面管理访问
**3.9 版本引入**
{: .label .label-purple }

当为资源类型启用资源共享时，您可以直接从插件的资源列表管理对资源的访问。

下表列出了支持从其插件资源列表进行访问管理的资源，并链接到每个资源可用的访问级别。

| 插件 | 资源 |
|---|---|
| 告警 | [监控器和工作流]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/alerting-access-control/) |
| 异常检测 | [检测器]({{site.url}}{{site.baseurl}}/observing-your-data/ad/detector-access-control/)和[预测器]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/forecaster-access-control/) |
| Flow Framework | [工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/workflow-access-control/) |
| ML Commons | [模型组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-sharing-access-control/) |
| 通知 | [通道]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/notification-access-control/) |
| 报告 | [报告定义]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-definition-access-control/)和[报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/report-instance-access-control/) |
| 安全分析 | [检测器和关联规则]({{site.url}}{{site.baseurl}}/security-analytics/resource-access-control/) |

只有当您是资源的所有者、超级管理员或所有者授予您共享权限的用户时，您才能共享资源。
{: .note}

### 共享资源

要从插件页面共享资源，请执行以下步骤:

1. 打开支持的插件的资源列表。例如，在顶部菜单中，转到 **OpenSearch 插件** > **异常检测**，然后选择**检测器**。

1. 在**访问**列中，查看每个资源的共享状态。每个资源显示**私有**或**共享**状态。您有权共享的资源还会显示共享图标，如下图所示。

   ![检测器列表显示访问列，包含私有和共享状态以及共享图标]({{site.url}}{{site.baseurl}}/images/resource-sharing/share-button-access-column.png)

1. 选择要管理的资源的共享图标。

1. 在**管理访问**对话框中，配置以下值:

   1. 从**访问级别**下拉列表中选择访问级别。可用级别因资源类型而异。

   1. 在**用户**字段中，输入用户名并按 Enter。要在选定的访问级别与所有用户共享资源，请输入星号 (`*`)。

   1. 要与角色或后端角色共享资源，请展开**高级访问选项**并在**角色**或**后端角色**字段中输入角色名称。

   1. 要在多个访问级别共享资源，请选择**添加访问级别**并重复前面的步骤。每个级别维护自己的用户、角色和后端角色。要删除级别，请选择**移除级别**。

   1. 选择**保存更改**。

### 将资源设为私有

要停止共享资源，请执行以下步骤:

1. 在**访问**列中，选择资源的共享图标。

1. 在**管理访问**对话框的**移除所有共享**部分中，选择**移除访问**。

资源状态返回**私有**，之前共享的用户、角色和后端角色将无法再访问它。

## 列出与您共享的资源

OpenSearch Dashboards 仅显示您可以访问的资源，因此不需要额外操作。在以下任何情况下，资源都会出现在您的资源列表中:

* 您拥有该资源。
* 所有者已明确与您共享该资源。
* 所有者已与您的角色或后端角色之一共享该资源。
* 该资源与所有用户共享。

在所有情况下，列出资源还需要资源插件的集群权限。

## 使用 API 管理资源共享

您可以使用 REST API 以编程方式管理资源共享。这些操作只能在您是所有者、超级管理员或拥有资源共享访问权限时执行。您可以使用命令行或**开发工具**控制台发送 API 请求。

有关完整的 API 文档，包括端点、参数和示例，请参阅[资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/)。

## 故障排除

使用下表排除常见问题。

| 问题 | 可能原因 | 解决方案 |
|---|---|---|
| **资源访问管理**页面不可见。| 该功能已禁用。| 请管理员启用 `plugins.security.resource_sharing.enabled`。|
| 您无法创建资源。| 您没有资源插件的集群权限。| 请管理员将您映射到授予这些权限的角色。|
| 您无法访问资源。| 该资源未与您共享。| 请所有者以适当的访问级别与您共享该资源。|
| API 请求返回 `403` 错误。| 该资源未与您共享。| 请所有者以适当的访问级别与您共享该资源。|
| 资源未在 OpenSearch Dashboards 中列出。| 该资源类型未标记为受保护。| 请管理员将该资源类型添加到 `plugins.security.resource_sharing.protected_types`。|
| 更新访问无效。| 该访问级别对资源类型无效。| 根据资源插件的文档验证访问级别。|

## 相关文档

- [资源共享和访问控制]({{site.url}}{{site.baseurl}}/security/access-control/resources/) -- 后端概念、配置和设置
- [资源共享 API]({{site.url}}{{site.baseurl}}/security/access-control/resource-sharing-api/) -- 用于编程管理的 REST API 参考
