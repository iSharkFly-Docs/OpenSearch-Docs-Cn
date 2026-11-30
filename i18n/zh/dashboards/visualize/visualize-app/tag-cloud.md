---
layout: default
title: 标签云
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 150
redirect_from:
  - /dashboards/visualize/tag-cloud/
---

# 标签云

标签云显示数据中的一组文本字段（桶标签，在可视化中称为_标签_）。每个标签的字体大小对应于数据中桶的大小。例如，如果可视化指定 `Average`，标签云中标签的字体大小与分桶字段的平均值成比例。

您可以将标签云视为一种反向显示，通过将值显示为桶标签的大小而不是图形化数量（如条形的长度）来映射分桶值。

## 何时使用标签云

使用标签云来提供不同文本标签桶大小的戏剧性比较。

## 创建标签云

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建标签云，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**标签云**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。

   由于数据未分桶，可视化面板以大字母显示 `all`。默认情况下，标签大小与文档计数成比例，但没有其他词条可以与其大小进行比较。
   {: .note}

2. 在**指标**下，展开**标签大小 count**。
3. 将**聚合**设置为**唯一计数**，将**字段**设置为 **DestLocation**。
4. （可选）输入**自定义标签**，例如 `服务的目的地`。
5. 选择**更新**。

   可视化没有变化。标签云仍然只有一个条目 `all`，因为数据尚未分桶。

6. 在**分桶**下，选择**添加** > **标签**。
7. 将**聚合**设置为**词条**，将**字段**设置为 **Carrier**。
8. 选择**更新**。

   标签云按唯一目的地数量显示每个承运人的大小，如下图所示。

   ![按唯一目的地大小显示承运人的标签云]({{site.url}}{{site.baseurl}}/images/dashboards/example-tagcloud-carrier-destinations.png)

## 配置标签云

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
