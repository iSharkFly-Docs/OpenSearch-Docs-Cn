---
layout: default
title: 打开仪表板
parent: 创建仪表板
nav_order: 10
has_children: false
---

# 打开仪表板

要打开仪表板进行编辑，您可以执行以下操作之一:

- [创建新的空仪表板](#creating-a-new-dashboard)。
- [复制现有仪表板](#copying-a-dashboard)。
- [编辑现有仪表板](#editing-an-existing-dashboard)。


## 创建新仪表板

要创建新仪表板,请执行以下步骤:

1. 在[导航面板]({{site.url}}{{site.baseurl}}/dashboards/navigating-ui/#the-left-navigation-panel)中，选择 **OpenSearch Dashboards** > **仪表板**。

1. 从**仪表板**应用程序面板中，选择**创建**。

1. 从下拉菜单中，选择**仪表板**。

   Dashboards 应用程序在编辑模式下打开一个空仪表板，如下图所示。


## 复制仪表板

要复制仪表板，请执行以下步骤:

1. 在[导航面板]({{site.url}}{{site.baseurl}}/dashboards/navigating-ui/#the-left-navigation-panel)中，选择 **OpenSearch Dashboards** > **仪表板**。

1. 从**仪表板**表中的列表中，通过从表中选择其标题来选择仪表板。

1. 从工具栏中的菜单中，选择**克隆**。

1. 在**克隆仪表板**对话框中，输入复制的仪表板的名称。

1. (可选)要将面板从原始仪表板复制到复制的仪表板，请选择**复制面板**。有关更多信息，请参阅[复制面板](#copying-panels)。

1. 选择**确认克隆**。

### 复制面板
**3.11 版本引入**
{: .label .label-purple }

默认情况下，复制的仪表板与原始仪表板共享其面板。两个仪表板引用相同的保存的可视化和保存的搜索，因此编辑副本中的面板也会在原始仪表板中更改它。

要将面板复制到新仪表板，请执行以下步骤:

1. 在**克隆仪表板**或**保存仪表板**对话框中选择**复制面板**。

1. (可选)在**复制的面板标题**框中，自定义复制的面板的标题模板。因为一次复制多个面板，所以每个面板标题在复制时都是从模板生成的。模板必须包含 {% raw %}`{{panelTitle}}`{% endraw %}，它将被替换为原始面板标题。您还可以包含 {% raw %}`{{dashboardTitle}}`{% endraw %}，它将被替换为新仪表板标题。例如，如果您使用模板 {% raw %}`{{panelTitle}} ({{dashboardTitle}})`{% endraw %} 将名为 `Errors by host` 的面板从名为 `Logs` 的仪表板复制到名为 `Logs archive` 的新仪表板，则该面板将复制为 `Errors by host (Logs archive)`。

仅复制面板。共享数据(如索引模式和数据源)保持共享。

如果无法复制面板，例如，因为其可视化已被删除，新仪表板仍会被保存。该面板继续使用原始对象，警告会列出未复制的面板。
{: .note}


## 编辑现有仪表板

要编辑现有仪表板，请执行以下步骤:

1. 在[导航面板]({{site.url}}{{site.baseurl}}/dashboards/navigating-ui/#the-left-navigation-panel)中，选择 **OpenSearch Dashboards** > **仪表板**。

1. 从**仪表板**表中的列表中，通过从表中选择其标题来选择仪表板。

1. 从工具栏中的菜单中，选择**编辑**。
