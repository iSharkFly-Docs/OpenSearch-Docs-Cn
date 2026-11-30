---
layout: default
title: 仪表板分区
parent: 创建仪表板
nav_order: 35
has_children: false
---

# 仪表板分区
**3.9 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

仪表板分区是可折叠的容器，用于将可视化面板分组到仪表板中的命名类别中。使用分区来组织包含许多面板的仪表板，并通过将其保存为折叠很少使用的分区来减少其初始加载时间。

下图显示了包含可视化分区的仪表板。

![包含四个可视化面板的分区的仪表板]({{site.url}}{{site.baseurl}}/images/dashboard-sections/dashboard-with-sections.png)

## 启用仪表板分区

要启用仪表板分区，请将以下设置添加到您的 `opensearch_dashboards.yml` 文件中:

```yaml
uiSettings.overrides.home:useNewHomePage: true
dashboard.allowDashboardSections: true
```
{% include copy.html %}

然后重新启动 OpenSearch Dashboards 以使更改生效。

## 创建和管理分区

除了折叠和展开外，所有分区操作都需要[编辑模式]({{site.url}}{{site.baseurl}}/dashboards/dashboard/opening-a-dashboard/)。在编辑模式下，选择分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标以打开分区上下文菜单，或选择面板上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="齿轮图标"/>{:/} (齿轮)图标以打开面板上下文菜单。

在分区内，面板有自己的网格布局，因此您可以像在没有分区的仪表板上一样拖动和调整它们的大小。分区会调整其高度以适应其内容。

### 创建分区

当您在仪表板上创建第一个分区时，所有现有面板都会分组到该分区中，以便保留当前布局。以后的分区从空开始。

要创建分区，请执行以下步骤:

1. 在编辑模式下打开仪表板。
2. 在工具栏中，选择**添加**。
3. 选择**分区**。

分区被添加到仪表板。

### 重命名分区

要重命名分区，请执行以下步骤:

1. 选择分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标。
2. 选择**重命名**。
3. 在**重命名分区**对话框中，输入分区的名称。
4. 选择**保存**。

分区名称不需要是唯一的，但不同的名称使在分区之间移动面板更容易。
{: .tip}

### 折叠和展开分区

要折叠分区，选择分区标题左侧的箭头。分区标题保持可见，面板被隐藏。要展开折叠的分区，再次选择箭头。

### 重新排序分区

要重新排序分区，请执行以下步骤:

1. 选择并按住分区标题，它充当拖动手柄。
2. 将分区拖动到新位置。
3. 释放分区以将其放置到位。

### 将面板移动到另一个分区

您可以将面板从一个分区移动到另一个分区，或从**未分组**区域移动到分区中。

要移动面板，请执行以下步骤:

1. 选择面板右上角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="齿轮图标"/>{:/} (齿轮)图标。
2. 选择**移动到分区**。
3. 在**移动到分区**对话框中，选择目标分区。
4. 选择**移动**。

面板从其当前分区中删除并添加到目标分区。

### 向分区添加新可视化

要创建可视化并将其添加到分区，请执行以下步骤:

1. 选择分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标。
2. 选择**创建新可视化**。
3. 在可视化编辑器中构建可视化。
4. 选择**保存并返回**。

可视化作为面板添加到分区。

### 向分区添加保存的可视化

要从库中添加现有可视化，请执行以下步骤:

1. 选择分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标。
2. 选择**从库添加**。
3. 搜索并选择保存的可视化。

可视化被添加到分区。

### 删除分区

要删除分区，请执行以下步骤:

1. 选择分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标。
2. 选择**删除分区**。
3. 在确认对话框中，确认删除。

删除分区会永久删除其中的所有面板。在保存仪表板后，您无法撤消此操作。要保留面板，请先将它们移动到另一个分区。
{: .warning}

### 删除所有分区

您可以将所有面板返回到单个网格并从仪表板中删除分区结构。

要删除所有分区，请执行以下步骤:

1. 选择任何分区标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标。
2. 选择**取消所有分区分组**。
3. 在确认对话框中，确认操作。

所有面板返回到单个网格，分区被删除。

## 未分组面板

未分配给分区的面板出现在仪表板底部的**未分组**区域中。要将未分组的面板移动到分区中，请在面板上下文菜单中使用**移动到分区**。您不能将面板移回**未分组**区域。

## 折叠的分区和数据加载

折叠分区会隐藏其面板但不会删除它们。尚未显示的面板在其分区折叠时不请求数据；它在您展开分区并将面板滚动到视图中时获取数据。已经显示的面板即使在分区折叠时也会继续与仪表板的其余部分一起刷新。

在具有许多可视化的仪表板上，保存已折叠很少使用的分区的仪表板可以减少初始页面加载时间和对 OpenSearch 集群的负载。
{: .tip}

## 示例: 将仪表板组织成分区

要继续操作，请转到 OpenSearch Dashboards 主页，选择**添加示例数据**，然后为**示例电商订单**选择**添加数据**。

以下步骤将示例电商仪表板组织成两个分区:

1. 在顶部菜单上，选择**仪表板**，然后选择 **[eCommerce] Revenue Dashboard**。
2. 选择工具栏中的**编辑**切换以进入编辑模式。
3. 在工具栏中，选择**添加** > **分区**。所有现有面板都分组到名为**分区 1** 的分区中。
4. 选择**分区 1** 标题上的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/kebab-icon.png" class="inline-icon" alt="垂直省略号图标"/>{:/} (垂直省略号)图标，选择**重命名**，输入 `Revenue and trends`，然后选择**保存**。
5. 在工具栏中，再次选择**添加** > **分区**。在第一个分区下方出现一个空分区，也名为**分区 1**，因为第一个分区已重命名。将此分区重命名为 `Customer breakdown`。
6. 在 **[eCommerce] Sales by Gender** 面板上，选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="齿轮图标"/>{:/} (齿轮)图标，然后选择**移动到分区**，如下图所示。
    ![面板选项菜单，突出显示移动到分区操作]({{site.url}}{{site.baseurl}}/images/dashboard-sections/panel-context-menu.png)
7. 在**移动到分区**对话框中，选择 **Customer breakdown**，然后选择**移动**。
8. 对 **[eCommerce] Sales Count Map** 和 **[eCommerce] Top Selling Products** 面板重复前两个步骤。
9. 选择 **Customer breakdown** 标题左侧的箭头以折叠分区。
10. 选择**保存**。

仪表板现在包含两个可以独立折叠、展开和重新排序的分区，折叠的 **Customer breakdown** 分区在您展开它之前不会加载数据。

## 限制

仪表板分区具有以下限制:

- 不支持将面板从一个分区拖动到另一个分区。要移动面板，请在面板上下文菜单中使用**移动到分区**。
- 不支持分区范围的过滤器和变量。所有过滤器都适用于整个仪表板。
- 添加、重命名、重新排序和删除分区需要编辑模式。在查看模式下，您只能折叠和展开分区。

## 相关文档

- [创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)
- [自定义仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/customizing-a-dash/)
- [向仪表板添加可视化]({{site.url}}{{site.baseurl}}/dashboards/dashboard/adding-a-viz/)
