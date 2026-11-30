---
layout: default
title: 构建数据可视化
nav_order: 60
has_children: true
has_toc: false
redirect_from:
  - /dashboards/visualize/
  - /dashboards/visualize/gantt/
---

# 构建数据可视化

OpenSearch Dashboards 提供两种创建数据可视化的方法：可视化方式构建和查询方式构建。两种方法都可以生成图表，您可以保存这些图表并将其添加到仪表板中。

## 选择可视化方法

当您在仪表板中选择**新建**（或在**可视化**应用中选择**创建新可视化**）时，会出现一个对话框显示可用的可视化类型。第一个选项**添加可视化**会打开基于查询的可视化编辑器。其他所有选项（如**面积图**、**折线图**或**饼图**）会打开可视化点击式工具。

下表比较了两种方法。*斜体*可视化类型是该方法独有的。

如果您刚开始使用，请使用**可视化**应用来可视化方式构建——它在所有安装中默认可用。使用查询构建可视化需要额外配置以及 PPL 或 PromQL 知识。
{: .tip}

| | 在可视化应用中创建可视化 | 使用查询创建可视化 |
| :--- | :--- | :--- |
| **入口点** | 在**新建**对话框中，选择图表类型（面积图、折线图、饼图等） | 在**新建**对话框中，选择**添加可视化** |
| **配置** | 使用点击式面板配置指标和分桶。在搜索栏中使用 DQL 过滤数据。 | 编写管道处理语言（PPL）或 Prometheus 查询语言（PromQL）查询来定义数据。编辑器会自动建议图表类型。 |
| **可视化类型** | - 面积图<br>- 条形图<br>- *坐标地图*<br>- *数据表*<br>- 仪表图<br>- 热力图<br>- 折线图<br>- *指标*<br>- 饼图<br>- *区域地图*<br>- *标签云*<br>- *时间线*<br>- *TSVB*<br>- *Vega*<br>- *VisBuilder* | - 面积图<br>- 条形图<br>- *条形仪表*<br>- 仪表图<br>- 热力图<br>- 折线图<br>- 饼图<br>- *散点图*<br>- *状态时间线* |
| **先决条件** | 无（在所有安装中默认可用） | 需要在 `opensearch_dashboards.yml` 中设置 `workspace.enabled: true` 和 `explore.enabled: true`。如果管理员未启用这些设置，可视化编辑器将不可用。 |
| **最适合** | 无需编写查询的基于聚合的分析 | 需要精确控制数据整形的查询驱动探索 |
| **应用** | [**可视化**应用]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/) | [可视化编辑器]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/) |

## 在可视化应用中创建可视化

**可视化**应用使用点击式界面从聚合构建可视化。选择图表类型，选择索引模式，配置指标和分桶，然后渲染结果，如下图所示。使用 [DQL]({{site.url}}{{site.baseurl}}/dashboards/dql/) 搜索栏过滤底层数据。

![可视化应用显示带有点击式配置面板的折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualize-app-example.png)

有关更多信息，请参阅[在可视化应用中创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/)。

## 使用查询创建可视化

可视化编辑器允许您编写 PPL 或 PromQL 查询，并将查询结果直接映射到图表字段。编辑器会根据查询结果的形状自动建议图表类型并将字段映射到坐标轴，如下图所示。这种方法支持[仪表板变量]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/dashboard-variables/)进行交互式过滤。

![可视化编辑器显示从 PPL 查询构建的带有仪表板变量的多折线图]({{site.url}}{{site.baseurl}}/images/dashboards/visualization-editor/visualization-editor-example.png)

有关更多信息，请参阅[使用查询创建可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualization-editor/)。

## 相关文档

- [使用发现功能探索数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)
- [创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)
