---
layout: default
title: 过滤工具
parent: 使用发现探索数据
grand_parent: 探索数据
nav_order: 30
---

# 使用过滤工具

过滤工具位于[发现]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)、[仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/)和[可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)应用程序的顶部，直接在**[搜索]({{site.url}}{{site.baseurl}}/dashboards/discover/search-bar/)**栏下方。使用它来添加和删除这些应用程序中显示的数据的离散过滤器。

您可以创建任意数量的过滤器。过滤器列在 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标和 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/add-filter-icon.png" class="inline-icon" alt="添加过滤器图标"/>{:/} (圆圈加号) **添加过滤器**控件之间的过滤器显示区域中。


## 导航过滤工具

![过滤工具]({{site.url}}{{site.baseurl}}/images/dashboards/filter-tool-callouts.png){: width="75%" }

以下组件组成过滤工具。

- {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标 (A) 提供过滤器选项的下拉菜单。
- 过滤器列表 (B) 显示当前定义的过滤器。
- {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/add-filter-icon.png" class="inline-icon" alt="添加过滤器图标"/>{:/} (圆圈加号) **添加过滤器** (C) 提供添加数据过滤器的弹出菜单。

## 添加过滤器

要使用**添加过滤器**工具添加过滤器，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/add-filter-icon.png" class="inline-icon" alt="添加过滤器图标"/>{:/} (添加) **添加过滤器**。

1. 在**编辑过滤器**弹出窗口中，选择一个数据字段。

![编辑过滤器弹出窗口]({{site.url}}{{site.baseurl}}/images/dashboards/edit-filter-popover-filled.png){: width="79%" }

1. 在**运算符**字段中，选择一个运算符。

   **运算符**下拉选项由所选数据字段的类型决定。
   {: .note}

   如果需要，会出现值字段。

1. 如果需要，在**值**字段中，输入或选择一个值。

   **值**输入模式和选项由所选运算符和数据字段类型决定。
   {: .note}

1. (可选) 选择**创建自定义标签?**。

   自定义标签替换由数据字段名称和运算符组成的默认标签。

1. 选择**保存**。

## 编辑过滤器

要更改现有过滤器，请执行以下步骤:

1. 在过滤器列表中选择过滤器。

1. 在过滤器下拉列表中，选择**编辑过滤器>**。

1. 在**编辑过滤器**弹出窗口中，根据需要更改**字段**、**运算符**或**值**。

1. (可选) 添加或更改**自定义标签**。

1. 选择**保存**。


## 删除过滤器

要删除过滤器，选择过滤器名称右侧的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="叉号图标"/>{:/} (叉号) 图标。

## 禁用过滤器

您可以暂时禁用过滤器而不将其从过滤器列表中删除。要禁用过滤器，请执行以下步骤:

1. 在过滤器列表中选择过滤器。

1. 在过滤器下拉列表中，选择**暂时禁用**。

   禁用的过滤器名称以~~删除线~~文本显示。
   {: .note}

## 重新启用过滤器

要启用已禁用的过滤器，请执行以下步骤:

1. 在过滤器列表中选择~~已禁用~~过滤器。

1. 在过滤器下拉列表中，选择**重新启用**。


## 固定过滤器

您可以固定过滤器，使其应用于 OpenSearch Dashboards 中的所有应用程序(发现、仪表板和可视化)。要固定过滤器，请执行以下步骤:

1. 在过滤器列表中选择过滤器。

1. 在过滤器下拉列表中，选择**在所有应用中固定**。


## 取消固定过滤器

要取消固定已固定到所有应用程序的过滤器，请执行以下步骤:

1. 在过滤器列表中选择过滤器。

1. 在过滤器下拉列表中，选择**取消固定**。


## 作为一组修改所有过滤器

您可以使用 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) **过滤器**下拉列表以多种方式一次更改所有过滤器。

使用 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) **过滤器**下拉列表所做的修改仅适用于过滤器列表中的过滤器，不适用于**搜索**栏中的查询或时间过滤器。
{: .note}

### 启用或禁用所有过滤器

要启用或禁用所有过滤器，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标。

1. 在**过滤器**下拉列表中，选择**启用所有**或**禁用所有**。


### 反转启用的过滤器

要排除所有包含的过滤器并包含所有排除的过滤器，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标。

1. 在**过滤器**下拉列表中，选择**反转启用/禁用**。


### 反转所有过滤器的包含意义

要否定所有过滤器表达式，使所有包含的文档被排除，所有排除的文档被包含，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标。

1. 在**过滤器**下拉列表中，选择**反转包含**。

   排除过滤器的标题附加了 **NOT**，如下所示。第二次反转包含会删除 **NOT** 修饰符。
   
   ![排除过滤器]({{site.url}}{{site.baseurl}}/images/dashboards/excluded-filter.png){: width="36%" }

   禁用的过滤器会被反转，但保持禁用状态。
   {: .note}

### 固定或取消固定所有过滤器

要在所有 OpenSearch Dashboards 应用程序(发现、仪表板和可视化)中固定或取消固定所有过滤器，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标。

1. 在**过滤器**下拉列表中，选择**固定所有**或**取消固定所有**。


### 删除所有过滤器

要从过滤器列表中删除所有过滤器，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="过滤器菜单图标"/>{:/} (漏斗) 图标。

1. 在**过滤器**下拉列表中，选择**删除所有**。
