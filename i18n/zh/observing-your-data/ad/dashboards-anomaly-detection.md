---
layout: default
title: 异常检测可视化和仪表板
parent: 异常检测
nav_order: 50
---

# 异常检测仪表板和可视化
引入于 2.9 版本
{: .label .label-purple }

当你启用异常检测时，OpenSearch 提供了一种自动检测有害异常值并保护数据的方法。当应用于指标时，OpenSearch 使用算法持续分析系统和应用程序，确定正常基线，并发现异常。

你可以将数据可视化连接到 OpenSearch 数据集，然后从**仪表板**界面中的可视化创建、运行和查看异常告警和结果。只需几个步骤，你就可以将追踪、指标和日志汇集在一起，使你的应用程序和基础设施完全可观测。

## 入门

在开始之前，你必须：

- 安装 OpenSearch 和 OpenSearch Dashboards 2.9 或更高版本。请参阅[安装 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/)。
- 安装异常检测插件 2.9 或更高版本。请参阅[安装 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins)。
- 安装异常检测 Dashboards 插件 2.9 或更高版本。请参阅[管理 OpenSearch Dashboards 插件]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/plugins/)开始使用。

## 异常检测可视化的一般要求

异常检测可视化显示为时间序列图表，让你可以快照查看你为可视化配置的不同异常检测器发生的异常时间。你可以在图表上显示最多 10 个指标，每个系列可以显示为图表上的一条线。

在设置或创建异常检测可视化时，请记住以下要求。可视化：

- 必须是 [Vizlib 折线图](https://community.vizlib.com/support/solutions/articles/35000107262-vizlib-line-chart-introduction)
- 必须至少包含一个 Y 轴指标聚合
- 不得有非 Y 轴指标聚合类型
- 必须对 X 轴桶使用日期直方图聚合类型
- 必须在底部有 X 轴
- 必须定义一个 X 轴聚合桶
- 必须有有效的基于时间的 X 轴

## 配置管理员设置

用户只能访问、创建或管理他们有权限的资源的异常检测器。对异常检测仪表板和可视化的访问由 OpenSearch 和 OpenSearch Dashboards 权限控制。默认情况下启用，显示为 **Dashboards 管理** > **高级设置** > **可视化** 下的功能。如果禁用该设置，它不会显示在 **Dashboards 管理** 下。你可以在 `opensearch-dashboards.yml` 文件中在集群级别禁用该设置。

## 创建异常检测器

要开始，首先创建一个异常检测器：

1. 从 OpenSearch Dashboards 主菜单选择 **仪表板**。
2. 从 **仪表板** 窗口，选择 **创建**，然后选择 **仪表板**。
3. 选择 **添加现有项**，然后从 **添加面板** 列表中选择适当的可视化。可视化被添加到仪表板。
4. 从可视化面板，选择省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/})。
5. 从 **选项** 菜单，选择 **异常检测** > **添加异常检测器**。
6. 选择 **创建新检测器**。
7. 输入 **检测器详情** 和 **模型特征** 的信息。最多允许五个模型特征。
8. 要在弹出窗口中预览可视化，切换 **显示可视化** 按钮。
9. 选择 **创建检测器**。创建新检测器后，检测器会添加到可视化中，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/add-detector.png" alt="添加检测器的界面" width="800" height="800">

## 将异常检测器添加到可视化

使用单一界面添加、查看和编辑要与可视化关联的异常检测器。继续使用前面教程中的可视化和仪表板，按照以下步骤将异常检测器与可视化关联：

1. 从可视化面板，选择省略号图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/ellipsis-icon.png" class="inline-icon" alt="省略号图标"/>{:/})，然后选择 **异常检测**。
2. 选择 **关联检测器**。
3. 从 **选择要关联的检测器** 下拉菜单，选择检测器。下拉菜单中只列出符合条件的检测器。
4. 查看检测器的基本信息。要查看详细信息，选择 **查看检测器页面** 打开异常检测插件页面。
5. 选择 **关联检测器**。现有检测器现在与可视化关联，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/anomaly-detect-dashboard.png" alt="关联检测器的界面和确认消息" width="800" height="800">

## 刷新可视化

根据阈值设置，可视化会按指定的间隔自动刷新。要手动刷新可视化，请在仪表板页面上选择 **刷新** 按钮。

## 后续步骤

- [了解更多关于仪表板应用程序]({{site.url}}{{site.baseurl}}/dashboards/dashboard/index/)。
- [了解更多关于异常检测]({{site.url}}{{site.baseurl}}/observing-your-data/ad/index/)。
