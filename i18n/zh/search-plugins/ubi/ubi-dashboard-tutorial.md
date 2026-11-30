---
layout: default
title: UBI 仪表板教程
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 25
---


# UBI 仪表板教程

无论您是已经收集用户事件和查询一段时间了，还是[已上传了一些示例事件](https://github.com/o19s/chorus-OpenSearch-edition/blob/main/katas/003_import_preexisting_event_data.md)，您现在已准备好在 OpenSearch 的仪表板中可视化通过用户行为洞察（UBI）收集的数据。

> 本教程是学习如何制作自定义仪表板的好方法。

要快速查看仪表板而不完成完整教程，请执行以下操作：
1. 下载并保存[示例 UBI 仪表板]({{site.url}}{{site.baseurl}}/assets/examples/ubi-dashboard.ndjson)。
1. 在顶部菜单上，转到**管理 > 仪表板管理**。
1. 在**仪表板**面板中，选择**已保存对象**。
1. 在右上角，选择**导入**。
1. 在**选择文件**面板中，选择**导入**。
1. 选择您下载的 UBI 仪表板文件，然后选择**导入**按钮。

## 1. 启动 OpenSearch Dashboards

启动 OpenSearch Dashboards。例如，转到 `http://{server}:5601/app/home#/`。有关更多信息，请参阅 [OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/dashboards/)。下图显示了主页。
![仪表板主页]({{site.url}}{{site.baseurl}}/images/ubi/home.png)

## 2. 创建索引模式

在 OpenSearch 管理中，导航到**仪表板管理 > 索引模式**或使用 URL 导航，如 `http://{server}:5601/app/management/OpenSearch-dashboards/indexPatterns`。

OpenSearch Dashboards 使用索引模式访问您的索引。要可视化用户的在线搜索行为，您必须创建索引模式以访问 UBI 创建的索引。有关更多信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

选择**创建索引模式**后，将显示 OpenSearch 实例中的索引列表。UBI 存储可能默认隐藏，因此请确保选择**包含系统和隐藏索引**，如下图所示。
![索引模式]({{site.url}}{{site.baseurl}}/images/ubi/index_pattern2.png)

您可以使用通配符将索引分组到仪表板的同一数据源中。对于本教程，您将把查询和事件存储组合成 `ubi_*` 模式。

OpenSearch Dashboards 会提示您过滤模式中的任何 `date` 字段，以便您可以查看过去 15 分钟内的热门查询等内容。但是，对于您的第一个仪表板，请选择**我不想使用时间过滤器**，如下图所示。
![索引模式]({{site.url}}{{site.baseurl}}/images/ubi/index_pattern3.png){: width="400" }


选择**创建索引模式**后，您就可以开始构建显示 UBI 存储数据的仪表板了。

## 3. 创建新仪表板

要创建新仪表板，请在顶部菜单上选择 **OpenSearch Dashboards > 仪表板**，然后选择**创建 > 仪表板** > **新建**。
如果您之前没有创建过仪表板，您将看到创建新仪表板的选项。否则，将显示之前创建的仪表板。


在**新建可视化**窗口中，选择**饼图**以创建新的饼图。然后选择您在步骤 2 中创建的索引模式。

大多数可视化需要对桶/分面/可聚合字段（数字或关键字）进行某种聚合函数。您将向 `action_name` 字段添加 `Terms` 聚合，以便查看事件名称的分布。将**大小**更改为要显示的切片数量，如下图所示。
![饼图]({{site.url}}{{site.baseurl}}/images/ubi/pie.png)

保存可视化，使其添加到您的新仪表板中。现在您的仪表板上显示了一个可视化，您可以保存仪表板。

## 4. 添加标签云可视化

现在您将添加一个用于热门搜索的词云，方法与上一步类似创建新可视化。

在**新建可视化**窗口中，选择**标签云**，然后选择您在步骤 2 中创建的索引模式。选择 `message` 字段中术语的标签云可视化，JavaScript 客户端在此字段中记录原始搜索文本。注意：由 OpenSearch 处理的真正查询（包括过滤器、提升等）位于 `ubi_queries` 索引中。但是，您将查看 `ubi_events` 索引的 `message` 字段，JavaScript 客户端在其中捕获用户实际输入的文本。

下图显示了 `message` 字段上的标签云可视化。
![词云]({{site.url}}{{site.baseurl}}/images/ubi/tag_cloud1.png)

底层查询可以在 [SQL 热门查询]({{site.url}}{{site.baseurl}}/search-plugins/ubi/sql-queries/#trending-queries)中找到。
{: .note}


生成的可视化可能包含与您要查找的不同的信息。`message` 字段随每个事件更新，因此它可能包含错误消息、调试消息、点击信息和其他不需要的数据。
要仅查看查询事件的搜索词，您需要向可视化添加过滤器。因为在设置期间您为每个搜索事件提供了 `message_type` 为 `QUERY`，您可以按该消息类型过滤以隔离特定用户的搜索。为此，请选择**添加过滤器**，然后在**编辑过滤器**面板中选择 **QUERY**，如下图所示。
![词云]({{site.url}}{{site.baseurl}}/images/ubi/tag_cloud2.png)

现在您的仪表板上应该显示两个可视化（饼图和标签云），如下图所示。
![UBI 仪表板]({{site.url}}{{site.baseurl}}/images/ubi/dashboard2.png)

## 5. 添加项目点击直方图

现在您将向仪表板添加直方图可视化，方法与上一步类似。在**新建可视化**窗口中，选择**垂直条形图**。然后选择您在步骤 2 中创建的索引模式。

检查 `event_attributes.position.ordinal` 数据字段。此字段包含用户选择的项目在列表中的位置。对于直方图可视化，x 轴表示所选项目的序号（n）。y 轴表示第 n 个项目被点击的次数，如下图所示。

![垂直条形图]({{site.url}}{{site.baseurl}}/images/ubi/histogram.png)

## 6. 过滤显示的数据

现在您可以进一步过滤显示的数据。例如，您可以查看购买发生时点击位置的变化。选择**添加过滤器**，然后选择 `action_name:product_purchase` 字段，如下图所示。
![产品购买]({{site.url}}{{site.baseurl}}/images/ubi/product_purchase.png)


您可以通过添加通配符来过滤包含单词 `*laptop*` 的事件消息，如下图所示。
![笔记本电脑]({{site.url}}{{site.baseurl}}/images/ubi/laptop.png "Laptop")。
