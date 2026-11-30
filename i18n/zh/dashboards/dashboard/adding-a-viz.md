---
layout: default
title: 向仪表板添加可视化
parent: 创建仪表板
nav_order: 20
has_children: false
---

# 向仪表板添加可视化

您可以将现有面板添加到仪表板或直接在仪表板中创建新的可视化。

## 前提条件

只有在打开仪表板进行编辑时才能向仪表板添加可视化。请参阅[打开仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/opening-a-dashboard/)。


## 在仪表板中创建新可视化

您可以创建新的可视化，但不能在仪表板中创建新搜索。

要向仪表板添加搜索，您必须在发现应用程序中创建它，然后添加它。请参阅[使用发现探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。
{: .note}

要在仪表板中创建新可视化，请执行以下步骤:

1. 从应用程序工具栏中，选择**创建新**。

1. 从**新可视化**窗口中，选择可视化类型。

1. 在**新 _\<类型\>_/选择源**对话框中，选择索引模式。

   在此时，像 Maps 和 VisBuilder 这样的高级可视化工具不会显示源选择对话框，而是在工具中内置了源选择。
   {: .note}

1. Dashboards 应用程序打开可视化编辑器并显示默认(计数)可视化。

<!-- 按照[构建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/#building-visualizations)中的描述编辑可视化。 -->
   
1. 保存可视化。

<!-- 请参阅[保存新可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/saving-a-viz/#saving-a-new-visualization)。 -->

   确保在**保存可视化**对话框中选中**保存后添加到仪表板**切换按钮。
   
   当您通过在仪表板中创建可视化来添加可视化时，**保存可视化**对话框中的**保存**按钮显示为**保存并返回**。
   {: .note}

## 向仪表板添加面板

要向仪表板添加可视化或搜索，请执行以下步骤:

1. 在应用程序菜单中，选择**添加**。

   应用程序显示**添加面板**对话框。

1. (可选)在**搜索**框中，输入术语以过滤面板列表。

   搜索_不_区分大小写。不允许使用特殊字符，即使面板名称中允许它们。

1. (可选)在排序下拉菜单中，选择升序或降序以选择字母顺序或反向字母顺序排序。

   排序_是_区分大小写的。排序中包含特殊字符。例如，搜索 `ecommerce` 将在过滤列表中包含所有这些可视化:`[eCommerce] Markdown`、`[Ecommerce] Order Count` 和 `eCommerce Orders`。

1. (可选)在**类型**下拉菜单中，选择一个或多个面板类型。下拉菜单包括可视化、搜索和特殊可视化类型，如**Maps** 和 **VisBuilder** 面板。如果未选择任何项，默认情况下过滤器包括所有类型。

1. (可选)在每页行数下拉菜单中，选择每个对话框页面要列出的面板数。默认为 10。

1. (可选)从页码列表中选择要跳转到的页码，或使用 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/arrow-right-icon.png" class="inline-icon" alt="右箭头图标"/>{:/} (右)和 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/arrow-left-icon.png" class="inline-icon" alt="左箭头图标"/>{:/} (左)图标滚动浏览页面。

1. 从列表中选择一个或多个面板。

   对话框保持活动状态，以便您可以选择多个面板添加到仪表板。
   {: .note}

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="关闭图标"/>{:/} (关闭)图标以关闭对话框。
