---
layout: default
title: 准备数据
parent: 入门指南
nav_order: 20
---

# 准备数据

在您可以在 OpenSearch Dashboards 中探索、可视化或创建数据仪表板之前，您需要在 OpenSearch 中有数据和指向它的索引模式。

## 步骤 1: 将数据添加到 OpenSearch

选择以下选项之一将数据添加到 OpenSearch。我们建议从添加示例数据开始。

### 添加示例数据

示例数据集带有预构建的索引模式、可视化和仪表板。[**示例航班数据**](https://playground.opensearch.org/app/home#/tutorial_directory)数据集已安装在 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中。

如果您已安装本地 OpenSearch Dashboards 实例，请按照以下步骤添加一个或多个示例数据集:

**经典导航:**

1. 在 OpenSearch Dashboards 主页上，选择**添加示例数据**。
1. 在**添加示例数据**页面上，选择**示例航班数据**图块和您要添加的任何其他图块中的**添加数据**按钮。

**工作区导航:**

1. 在左侧导航面板中，展开**管理工作区**并选择**示例数据**。
1. 选择**示例航班数据**图块和您要添加的任何其他图块中的**添加数据**按钮。

下图显示了可用的示例数据集。

![添加示例数据窗口]({{site.url}}{{site.baseurl}}/images/dashboards/add-sample.png)

如果您安装了示例数据，索引模式会自动创建，您可以开始[探索发现应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-discover/)。
{: .note}

### 摄取您自己的数据

OpenSearch Dashboards 从 OpenSearch 读取数据，因此您需要将自己的数据添加到 OpenSearch。使用批量 API、Data Prepper 或其他摄取工具将数据加载到 OpenSearch 中。有关更多信息，请参阅[摄取数据]({{site.url}}{{site.baseurl}}/getting-started/ingest-data/)。

要从 OpenSearch Dashboards 发送 API 请求(如批量 API 请求)，请使用开发工具控制台。有关更多信息，请参阅[在开发工具控制台中运行查询]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dev-tools/)。

摄取数据后，按照[步骤 2](#step-2-create-an-index-pattern) 中的描述为其创建索引模式。

## 步骤 2: 创建索引模式

索引模式告诉 OpenSearch Dashboards 要查询哪些索引。在使用您自己的数据的发现、可视化或仪表板之前，您至少需要一个索引模式。

要创建索引模式，请执行以下步骤:

1. 在左侧导航菜单中，转到**管理** > **索引模式**。
2. 选择**创建索引模式**。
3. 输入索引名称或模式(例如，`my-index-*` 以匹配多个索引)。
4. 选择**下一步**。
5. 如果您的索引包含时间戳字段，请从**时间字段**下拉列表中选择它。对于本节中的示例，选择 `timestamp`。这将在发现和可视化中启用基于时间的过滤。
6. 选择**创建索引模式**。

有关更多信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

## 进一步阅读

- 有关索引模式的更多信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。
- [连接数据源]({{site.url}}{{site.baseurl}}/dashboards/management/data-sources/)。

## 后续步骤

- 在[了解主要应用程序]({{site.url}}{{site.baseurl}}/dashboards/getting-started/learn-dashboards/)中了解每个应用程序。
