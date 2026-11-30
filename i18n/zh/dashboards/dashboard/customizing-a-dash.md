---
layout: default
title: 自定义仪表板
parent: 创建仪表板
nav_order: 30
has_children: false
---

# 自定义仪表板

您可以通过以下方式自定义仪表板:

- [调整面板大小](#resizing-a-panel)。
- [移动面板](#moving-a-panel)。
- [在全屏模式下查看面板](#using-full-screen-mode)
- [自定义](#customizing-a-visualization-panel)可视化中的标题、图例或颜色。


## 前提条件

只有在打开仪表板进行编辑时才能自定义仪表板。请参阅[打开仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/opening-a-dashboard/)。


### 调整面板大小

要调整面板大小，请执行以下步骤:

1. 选择并按住面板右下角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/resize-icon.png" class="inline-icon" alt="调整大小图标"/>{:/} (调整大小)图标。

1. 拖动到新尺寸。

   其他面板会移开以适应新的面板大小。


### 移动面板

要移动面板，请执行以下步骤:

1. 选择并按住面板标题或面板顶部，如下图所示，位置在 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="选项图标"/>{:/} (选项)图标的左侧。

![在 Dashboards 中拖动面板]({{site.url}}{{site.baseurl}}/images/dashboards/dash-panel-grab.png){: width="50%" }

1. 将面板拖动到新位置。

   其他面板会移开以适应新的面板位置。

## 使用全屏模式

您可以在全屏模式下查看单个可视化面板，然后返回仪表板模式。


### 在全屏模式下查看面板

要在全屏模式下查看面板，请执行以下步骤:

1. 选择面板右上角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/more-icon.png" class="inline-icon" alt="省略号图标"/>{:/} (省略号)图标。

   {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/more-icon.png" class="inline-icon" alt="省略号图标"/>{:/} (省略号)图标仅在您将鼠标指向可视化面板时可见。
   {: .note}

1. 在**选项**下拉菜单中，选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/maximize-icon.png" class="inline-icon" alt="最大化图标"/>{:/} (最大化)**最大化面板**。


### 从全屏模式还原面板

要从全屏模式还原面板，请执行以下步骤:

1. 选择面板右上角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/more-icon.png" class="inline-icon" alt="省略号图标"/>{:/} (省略号)图标。

   {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/more-icon.png" class="inline-icon" alt="省略号图标"/>{:/} (省略号)图标仅在您将鼠标指向可视化面板时可见。
   {: .note}

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/minimize-icon.png" class="inline-icon" alt="最小化图标"/>{:/} (最小化)**最小化**。


## 自定义可视化面板

您可以在仪表板中自定义可视化面板的以下方面:

- [隐藏或显示图例](#hiding-and-displaying-the-legend)。
- [更改可视化中的颜色](#changing-a-color)。
- [更改或隐藏面板标题](#changing-or-hiding-the-panel-title)。

### 隐藏和显示图例

要显示或隐藏面板图例:

- 选择面板左下角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/list-icon.png" class="inline-icon" alt="列表图标"/>{:/} (列表)图标。

### 更改颜色

要更改可视化中的颜色，请执行以下步骤:

1. 从可视化图例中，选择一个类别。

1. 从弹出窗口中，选择一种颜色。

    可视化图形会使用您的更改进行更新。

    颜色更改仅保存到当前面板和仪表板。它不会影响保存的可视化。
    
<!--     要更改可视化中的颜色，请参阅[可视化颜色]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-tool-ref/#visualization-colors)。
    {: .note}
 -->

### 更改或隐藏面板标题

要显示、隐藏或自定义面板标题，请执行以下步骤:

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="齿轮图标"/>{:/} (齿轮)图标。

1. 从**选项**窗口中，选择**编辑面板标题**。

1. 从**自定义面板**对话框中，在**面板标题**下输入标题。

1. (可选)切换**显示面板标题**以隐藏标题。

1. 选择**保存**。

    更改面板标题仅影响当前仪表板上的面板。更改不会影响任何其他仪表板上的可视化，也不会影响包含该可视化的任何其他面板。
    {: .note}


## 后续步骤

如果您对仪表板进行了要保留的更改，请保存仪表板。请参阅[保存仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/managing-a-dash/#saving-a-dashboard)。
