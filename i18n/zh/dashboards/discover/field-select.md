---
layout: default
title: 字段选择工具
parent: 使用发现探索数据
grand_parent: 探索数据
nav_order: 40
---

# 使用字段选择工具

默认情况下，发现应用程序的**结果**表显示表中每个文档的所有字段。在字段选择工具中，您可以选择哪些数据字段出现在**结果**表中。

字段选择工具位于[发现]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)应用程序窗格左侧的垂直面板中。它仅在**发现**应用程序中可用。


## 导航字段选择工具

![字段选择工具]({{site.url}}{{site.baseurl}}/images/dashboards/field-select-collapsed-callouts.png){: width="44%" }

以下组件组成字段选择工具。

- **索引模式**下拉列表 (A) 显示所有可用的索引模式。所选索引模式决定加载哪些数据，因此决定字段选择工具中可用的字段。
- **搜索字段名称** (B) 框通过将字段名称与您的搜索字符串匹配来缩小选择工具中可用的字段范围。
- **按类型过滤**下拉列表 (C) 根据数据类型和可搜索性等数据属性缩小可用字段范围。
- **已选字段**列表 (D) 是所有已选字段的可折叠列表。
- **常用字段**列表 (E) 是最近选择的字段的可折叠列表。
- **可用字段**列表 (F) 是所有未选择字段的可折叠列表。

**已选字段**、**常用字段**和**可用字段**列表是互斥的。一个字段只会出现在这些可折叠列表中的一个。
{: .important}


## 选择索引模式

在探索和可视化数据之前，您必须选择一个索引模式。

索引模式相当于传统关系数据库系统中的表视图。它定义了您有兴趣探索和可视化的数据集。有关创建索引模式的信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

要选择索引模式，请执行以下步骤:

1. 在字段选择工具中，从**索引模式**下拉列表中选择一个索引模式。


## 选择要显示的字段

要选择要在**结果**表中显示的字段，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/arrow-right-icon.png" class="inline-icon" alt="展开图标"/>{:/} (展开) **可用字段**以展开**可用字段**。

   如果该字段最近被使用过，它可能在**常用字段**列表而不是**可用字段**列表中。
   {: .note}

1. (可选) [使用 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="漏斗图标"/>{:/} **按类型过滤**](#filtering-fields-by-type) 弹出窗口按类型缩小可用字段范围。

1. (可选) 在**搜索字段名称**框中输入文本以缩小可用字段列表。

1. 在**可用字段**或**常用字段**列表中选择一个字段。

1. 选择所选字段的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/green-plus-icon.png" class="inline-icon" alt="绿色加号图标"/>{:/} (添加) 图标。

   该字段作为列添加到**发现**应用程序窗格的**结果**表中。

## 删除字段

要从**结果**表的显示中删除字段，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/arrow-right-icon.png" class="inline-icon" alt="展开图标"/>{:/} (展开) **已选字段**以展开**已选字段**。

1. 在**已选字段**列表中选择一个字段。

1. 选择所选字段的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/red-cross-icon.png" class="inline-icon" alt="红色叉号图标"/>{:/} (删除) 图标。

   该字段从**发现**应用程序窗格的**结果**表中删除。

   如果删除的字段是最后一个已选字段，**结果**表将默认回显示所有字段。
   {: .note}


## 按类型过滤字段

通常可用字段列表很长。为了避免滚动列表，请按数据类型以及它们是否可聚合或可搜索来过滤字段选择工具中的字段。

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="漏斗图标"/>{:/} **按类型过滤**右侧的数字表示活动类型过滤器的数量。
{: .tip}

### 按数据类型过滤字段

要按数据类型缩小字段选择工具中的字段，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="漏斗图标"/>{:/} **按类型过滤**。

1. 在**按类型过滤**弹出窗口中，从**类型**下拉列表中选择数据类型。

   字段被限制为所选类型。

   字段在所有列表中都受到限制:**已选字段**、**常用字段**和**可用字段**。
   {: .note}

### 按属性过滤字段

要按属性过滤字段，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="漏斗图标"/>{:/} **按类型过滤**。

1. 在**按类型过滤**弹出窗口中，选择**可聚合**选项。例如，选择**是**将过滤掉所有不可聚合的字段。

1. 在**按类型过滤**弹出窗口中，选择**可搜索**选项。例如，选择**是**将过滤掉所有不可搜索的字段。

   可搜索字段是包含在倒排索引中并可用于搜索的字段。有关更多信息，请参阅[索引]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/index-parameter/)。

### 过滤缺失字段

要过滤掉缺少数据的字段，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/funnel-icon.png" class="inline-icon" alt="漏斗图标"/>{:/} **按类型过滤**。

1. 在**按类型过滤**弹出窗口中，激活**隐藏缺失字段**切换。
