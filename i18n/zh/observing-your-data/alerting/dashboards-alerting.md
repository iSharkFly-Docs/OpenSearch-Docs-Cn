---
layout: default
title: 告警仪表板和可视化
parent: 告警
nav_order: 50
---

# 告警仪表板和可视化
引入于 2.9 版本
{: .label .label-purple }

在单一整合视图中创建、管理和处理告警，快速识别和解决问题。使用 **仪表板** 界面可以：

- 设置、添加和调整触发告警和通知的规则和条件。
- 创建显示趋势和模式的图表，构建直观的仪表板，实时了解重要指标和数据点。
- 在一个地方监控你的告警，提供一目了然的视图。

下图展示了仪表板界面的快照。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/alerting-dashboard.png" alt="告警可视化示例" width="800" height="800">

## 入门

在开始之前，你必须：

- 安装 OpenSearch 和 OpenSearch Dashboards 2.9 或更高版本。请参阅[安装 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/)。
- 安装告警和通知 Dashboards 插件。请参阅[管理 OpenSearch Dashboards 插件]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/plugins/)开始使用。

## 配置管理员设置

用户只能访问、创建或管理他们有权限的资源的告警。告警仪表板和可视化的访问由 OpenSearch 和 OpenSearch Dashboards 权限控制。默认情况下启用，显示为 **Dashboards 管理** > **高级设置** > **可视化** 下的功能。如果禁用该设置，它不会显示。你可以在 `opensearch-dashboards.yml` 文件中在集群级别禁用该设置。

## 告警可视化的一般要求

告警可视化显示为时间序列图表，提供告警、告警状态、最后更新时间和告警原因的快照。你可以在图表上显示最多 10 个指标，每个系列可以显示为图表上的一条线。

设置或创建告警可视化时，请记住以下要求。可视化：

- 必须是 [Vizlib 折线图](https://community.vizlib.com/support/solutions/articles/35000107262-vizlib-line-chart-introduction)
- 必须至少包含一个 Y 轴指标聚合
- 不得有非 Y 轴指标聚合类型
- 必须对 X 轴桶使用日期直方图聚合类型
- 必须在底部有 X 轴
- 必须定义一个 X 轴聚合桶
- 必须有有效的基于时间的 X 轴

## 创建告警监控器

默认情况下，当你开始使用仪表板界面创建告警监控器工作流时，会显示一个菜单驱动的界面。此界面提供一系列选项，以全屏、弹出窗口、下拉菜单的形式显示。它们允许你定义可监控的指标、设置阈值、自定义自动化工作流的触发器，以及在满足条件时生成操作。目前，你只能创建[按查询监控器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/)。

要创建告警监控器：

1. 从 OpenSearch Dashboards 主菜单选择 **仪表板**。
2. 从 **仪表板** 窗口，选择 **创建**，然后选择 **仪表板**。
3. 选择 **添加现有项**，然后从 **添加面板** 列表中选择适当的告警可视化。可视化被添加到仪表板。
4. 从可视化面板，选择省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/})。
5. 从 **选项** 菜单，选择 **添加告警监控器**。
6. 输入 **监控器详情** 和 **触发器** 的信息。
7. 选择 **创建监控器**。监控器被添加到可视化。

以下截图显示了这些步骤的示例。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/create-monitor-menu.png" alt="创建监控器界面" width="400" height="400">

## 关联监控器

你可以使用仪表板界面（而不是插件页面）将某些监控器类型与可视化关联，为你提供一个添加、查看和编辑监控器数据的单一界面。

继续使用前面部分创建的告警可视化和仪表板，按照以下步骤将现有监控器与可视化关联：

1. 从可视化面板，选择省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/})。
2. 选择 **关联的监控器**。
3. 从 **选择要关联的监控器** 下拉菜单，选择监控器。下拉菜单中只列出符合条件的监控器。
4. 查看监控器的基本信息。要查看详细信息，选择 **查看监控器页面** 打开告警插件页面。
5. 选择 **关联监控器**。现有监控器与可视化关联。

## 探索告警监控器详情

创建或关联告警监控器后，验证监控器是否正在生成告警并按照以下步骤探索告警详情：

1. 打开告警仪表板。告警在可视化上用三角形图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/triangle-icon.png" class="inline-icon" alt="三角形图标"/>{:/}) 指示。
2. 将鼠标悬停在三角形图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/triangle-icon.png" class="inline-icon" alt="三角形图标"/>{:/}) 上查看高级数据，如告警数量。要调查告警详情，选择三角形图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/triangle-icon.png" class="inline-icon" alt="三角形图标"/>{:/}) 打开包含更多详细监控器信息的弹出窗口。或者，选择可视化面板中的省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/}) 并选择 **查看事件**。
3. 选择省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/})，然后 **告警** > **关联的监控器**。
4. 从列表中选择一个告警监控器。历史记录、告警和关联可视化等信息显示在可视化面板中。
5. 取消链接或编辑监控器。
   1. 通过选择 **操作** 下的链接图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/link-icon.png" class="inline-icon" alt="链接图标"/>{:/}) 从可视化取消链接监控器。这只会从可视化取消链接监控器；不���删除监控器。
   2. 通过选择编辑图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/edit-icon.png" class="inline-icon" alt="编辑图标"/>{:/}) 编辑监控器的指标。

## 后续步骤

- [了解更多关于仪表板应用程序](https://opensearch.org/docs/latest/dashboards/dashboard/index/)。
- [了解更多关于告警](https://opensearch.org/docs/latest/observing-your-data/alerting/index/)。
