---
layout: default
title: 坐标地图
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 55
redirect_from:
  - /dashboards/visualize/coordinate-maps/
---

# 坐标地图

坐标地图使用纬度和经度坐标在地图上绘制地理数据点。每个标记代表一个具有 geo_point 字段的文档，标记大小表示该位置的聚合值。

## 何时使用坐标地图

使用坐标地图来揭示位置上的分布模式和空间相关性，例如客户位置、服务覆盖区域、事件分布或具有地理坐标的事件。您可以选择地理区域来过滤同一仪表板上的其他可视化。对于多图层地理可视化，请使用[地图应用]({{site.url}}{{site.baseurl}}/dashboards/visualize/maps/)。

## 创建坐标地图

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建坐标地图，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**坐标地图**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。
2. 将时间过滤器设置为**过去 7 天**。
3. 在**分桶**下，选择**添加** > **地理坐标**。
4. 将**聚合**设置为 **Geohash**，将**字段**设置为 **OriginLocation**。
5. 选择**更新**。

地图在航班出发地位置显示标记，标记大小与每个位置的文档计数成比例，如下图所示。

![显示航班出发地的坐标地图]({{site.url}}{{site.baseurl}}/images/dashboards/coordinate-map-example.png)

### 自定义地图显示

1. 选择**选项**选项卡。
2. 在**地图类型**下，选择标记样式：**缩放圆形标记**、**阴影圆形标记**、**阴影 Geohash 网格**或**热力图**。
3. 调整**精度**以控制 geohash 桶大小（更高的精度 = 更小、更多的桶）。
4. 选择**更新**。

## 配置坐标地图

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

### 选项选项卡

| 设置 | 描述 |
| :--- | :--- |
| **地图类型** | 标记样式。支持的值：**缩放圆形标记**（按值缩放大小）、**阴影圆形标记**（按值着色）、**阴影 Geohash 网格**（按值着色的矩形单元格）、**热力图**（连续颜色渐变）。 |
| **精度** | 控制 geohash 网格分辨率。较高的值产生更小、更多的桶。 |
| **显示工具提示** | 启用后，悬停时显示聚合值。 |
| **WMS 兼容地图服务器** | 启用后，使用 WMS 服务器作为底图。有关更多信息，请参阅[配置 Web 地图服务]({{site.url}}{{site.baseurl}}/dashboards/visualize/maptiles/)。 |

## 相关文档

- [配置地图]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-maps/)

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
