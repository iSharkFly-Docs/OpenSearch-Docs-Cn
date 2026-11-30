---
layout: default
title: 管理工作区
parent: 工作区
nav_order: 2
---

# 管理工作区
**2.18 版本引入**
{: .label .label-purple }

您可以在**工作区详情**页面上访问和修改工作区详情，包括名称、描述、用例和图标颜色。

要访问和修改工作区详情，请执行以下步骤: 

1. 打开 OpenSearch Dashboards 并导航到**我的工作区**。
2. 选择所需的工作区，然后选择**编辑**按钮进行更改。
3. 选择**保存**按钮确认更改或选择**放弃更改**按钮取消修改。

## 工作区更新权限

更改工作区时适用以下权限:

1. **没有安全插件:** 所有用户都可以编辑和更新工作区。
2. **安装了安全插件且 `config/opensearch_dashboards.yml` 文件中 `savedObjects.permission.enabled: false`:** 所有用户都可以编辑和更新工作区。
3. **安装了安全插件且 `config/opensearch_dashboards.yml` 中 `savedObjects.permission.enabled: true`:** 只有[工作区所有者]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#defining-workspace-collaborators)和[工作区管理员]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#configuring-dashboard-administrators)可以编辑和更新工作区。

## 工作区更新限制

更新工作区用例时，适用以下规则。

原始用例 | 目标用例 |
:---: | :---:
分析  | 无法更改为任何其他用例
搜索  | 分析
安全分析  | 分析
可观测性  | 分析
基础  |    分析 搜索<br> 安全分析<br> 可观测性

## 工作区控制面板

**工作区详情**页面在右上角提供以下按钮:

1. **删除** ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/} 图标)
    - **没有安装安全插件:** 所有用户都可以删除工作区。
    - **安装了安全插件且 `config/opensearch_dashboards.yml` 文件中 `savedObjects.permission.enabled: false`:** 所有用户都可以删除工作区。
    - **安装了安全插件且 `config/opensearch_dashboards.yml` 文件中 `savedObjects.permission.enabled: true`:** 只有管理员可以删除工作区。
2. **设为默认工作区:** 将当前工作区设置为默认登录目的地。
3. **工作区概述:** 在新选项卡中打开**概述**页面。

## 向工作区添加资产

在左侧导航菜单中访问**示例数据**。选择适当的数据集以将其安装到您的集群和 OpenSearch Dashboards 中。

## 将未分配的资产迁移到工作区

在启用工作区之前创建的保存对象不属于任何工作区。工作区仅显示分配给它的资产，因此这些资产在任何工作区中都不可见，尽管它们仍然存在于集群中。[仪表板管理员]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#configuring-dashboard-administrators)可以使用迁移向导将所有未分配的资产移动到新工作区。

当存在未分配的资产时，工作区登录页面会向仪表板管理员显示**迁移现有资产 (N)**按钮，其中 N 是未分配资产的数量。

要将未分配的资产迁移到新工作区，请执行以下步骤:

1. 在工作区登录页面上，选择**迁移现有资产 (N)**。
1. 在**工作区名称**字段中，输入新工作区的名称。
1. 查看未分配资产的列表。您可以搜索列表并按资产类型过滤。向导会迁移所有未分配的资产，无论搜索词或过滤器如何。
1. 选择**创建工作区并迁移**。OpenSearch Dashboards 创建工作区，将所有数据源和数据连接连接到它以便迁移的仪表板继续显示数据，然后迁移资产。迁移运行时您无法关闭向导。
1. 查看摘要，其中显示迁移的资产数量、失败的资产和连接的数据源。
1. 选择**转到 \<工作区名称\>**以打开新工作区。

迁移失败的资产保持未分配状态，摘要列出每个资产及其失败原因。要将它们迁移到同一工作区，请选择**重试失败的资产**。如果迁移在完成之前停止，请选择**继续迁移**以将剩余资产迁移到同一工作区。

## 在工作区之间复制资产

不支持数据源和配置复制。
{: .warning}

资产页面提供以下跨工作区复制资产的方法:

1. **将所有资产复制到...:** 复制表中的所有资产。
2. **复制到...:** 从表中移动选定的资产。
3. **复制到...:** 从表中复制单个资产。

选择复制选项后，从下拉菜单中选择目标工作区。**复制相关资产**复选框允许您传输关联的资产。

选择**复制**按钮后，会出现一个侧边面板，显示成功和失败的资产传输。资产复制目的地取决于以下安全配置:
 
1. **没有安全插件:** 所有工作区都可访问。
2. **安装了安全插件且 `config/opensearch_dashboards.yml` 文件中 `savedObjects.permission.enabled: false`:** 所有工作区都可访问。
3. **安装了安全插件且 `config/opensearch_dashboards.yml` 文件中 `savedObjects.permission.enabled: true`:** 只有用户具有读写或管理员权限的工作区才可访问。

## 关联数据源

在数据源管理页面上，您可以访问关联的 OpenSearch 连接的完整列表，监控与当前工作区相关的直接查询连接，并根据需要建立新的数据源关联。

### 管理 OpenSearch 连接

OpenSearch 连接选项卡显示当前工作区的所有关联连接。按照以下步骤管理您的连接:

1. 在连接选项卡上访问关联的 OpenSearch 连接的完整列表。
2. 使用**移除关联**按钮根据需要取消链接连接。
3. 通过选择 **OpenSearch 数据源**按钮和后续模态框添加新数据源。
4. 从未关联的 OpenSearch 连接中选择以扩展工作区的功能。

### 添加直接查询连接

**直接查询连接**选项卡显示与当前工作区关联的所有直接查询连接的列表。要向工作区添加更多直接查询连接，请选择**直接查询数据源**按钮。将打开一个模态窗口。

关联模态框显示包含直接查询连接且尚未与当前工作区关联的 OpenSearch 连接列表。当您将 OpenSearch 连接与当前工作区关联时，该 OpenSearch 连接中的所有直接查询连接也会自动关联。

## 删除工作区

工作区删除仅限于管理员。如果您没有看到 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/} 图标，请检查您的权限。有关更多信息，请参阅[配置仪表板管理员]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#configuring-dashboard-administrators)。
{: .warning}

删除工作区会永久删除其所有资产 (数据源除外) 和工作区本身。此操作无法撤销。

要删除工作区，请执行以下步骤:

1. 从**工作区详情**页面，选择右上角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/} (垃圾桶) 图标以删除当前工作区。
2. 或者，从工作区列表页面，选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/} (省略号) 图标并选择**删除**。可选地，选择多个工作区进行批量删除。

## 导航工作区列表

工作区列表页面作为您工作区管理的中心枢纽，显示您具有访问权限的所有工作区。主要功能包括: 

- 搜索: 按名称快速查找工作区。
- 过滤: 按用例排序工作区。
- 一目了然: 查看每个工作区的名称、用例、描述、上次更新时间和关联的数据源。

每个工作区条目都包含一个带有以下功能按钮的**操作**列。这些工具简化了您的工作区管理，允许高效组织和自定义您的 OpenSearch Dashboards 环境:

1. 复制 ID: 一键复制工作区 ID。
2. 编辑: 直接访问工作区的详细配置页面。
3. 设为默认: 轻松将任何工作区设置为默认工作区。
4. 删除: 根据需要移除工作区 (可能需要管理员权限)。
