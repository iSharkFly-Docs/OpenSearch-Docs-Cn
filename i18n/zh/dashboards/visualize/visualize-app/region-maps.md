---
layout: default
title: 区域地图
parent: 可视化类型
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 145
redirect_from:
  - /dashboards/visualize/region-maps/
  - /dashboards/visualize/geojson-regionmaps/
  - /dashboards/geojson-regionmaps/
---

# 区域地图

区域地图根据聚合值为地理区域（国家、州或县）着色，使用颜色强度显示指标在各区域间的变化。

## 何时使用区域地图

使用区域地图比较按地理边界聚合的数据值，例如按国家的销售额、按州的人口或按县的事件。对于多图层地理可视化，请使用[地图应用]({{site.url}}{{site.baseurl}}/dashboards/visualize/maps/)。

## 创建区域地图

本页面上的示例使用**示例航班数据**数据集。在开始之前，请完成[先决条件]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/#prerequisites)。
{: .note}

要创建区域地图，请按照以下步骤操作：

1. 在**新建可视化**对话框中，选择**区域地图**，然后选择您的索引模式（例如，**opensearch_dashboards_sample_data_flights**）。
2. 将时间过滤器设置为**过去 7 天**。
3. 在**分桶**下，选择**添加** > **形状字段**。
4. 将**聚合**设置为**词条**，将**字段**设置为 **OriginCountry**。
5. 选择**更新**。

地图按航班计数为每个国家着色，如下图所示。

![按出发国家显示航班计数的区域地图]({{site.url}}{{site.baseurl}}/images/dashboards/region-map-example.png)

### 自定义地图显示

1. 选择**选项**选项卡。
2. 在**图层设置**下，选择矢量地图（例如，**世界各国**）。
3. 在**连接字段**中，选择矢量地图中与您的数据匹配的字段（例如，`ISO 3166-1 alpha-2`）。
4. 在**样式设置**下，调整颜色方案。
5. 选择**更新**。

## 使用 GeoJSON 自定义矢量地图

如果内置矢量地图不包含您需要的区域（例如，美国县或邮政编码），您可以上传自定义 GeoJSON 文件。

要使用带有 GeoJSON 的自定义矢量地图，请安装以下插件：
- OpenSearch Dashboards Maps [`dashboards-maps`](https://github.com/opensearch-project/dashboards-maps) 前端插件
- OpenSearch [`geospatial`](https://github.com/opensearch-project/geospatial) 后端插件
{: .note}

### 上传自定义 GeoJSON 文件

1. 准备一个扩展名为 `.geojson` 或 `.json` 的 JSON 文件。
2. 在**区域地图**编辑器中，在右侧面板中选择**导入矢量地图**。
3. 在**上传地图**中，选择或拖放您的 JSON 文件。
4. 输入**地图名称前缀**（例如，`usa-counties`）。地图名称变为 `<前缀>-map`。
5. 选择**导入文件**，然后在确认弹出窗口中选择**刷新**。

### 选择自定义矢量地图

1. 在**图层选项** > **图层设置**中，选择**自定义矢量地图**。
2. 在**矢量地图**下，选择您上传的地图。
3. （可选）在**样式设置**下，增加**边框粗细**以提高可见性。
4. 选择**更新**。

### GeoJSON 文件示例

以下 GeoJSON 文件定义了两个美国县：

```json
{
  "type": "FeatureCollection",
  "name": "usa counties",
  "features": [
    {
      "type": "Feature",
      "properties": { "iso2": "US", "iso3": "LA-CA", "name": "Los Angeles County", "country": "US", "county": "LA" },
      "geometry": { "type": "Polygon", "coordinates": [[[-118.718, 34.071], [-118.696, 34.034], [-118.570, 34.030], [-118.488, 33.957], [-118.372, 33.861], [-118.455, 33.756], [-118.339, 33.715], [-118.229, 33.756], [-118.141, 33.679], [-117.911, 33.578], [-117.751, 33.496], [-117.559, 33.555], [-117.307, 33.596], [-117.070, 33.674], [-116.697, 34.062], [-116.944, 34.284], [-117.180, 34.430], [-117.378, 34.543], [-117.625, 34.570], [-118.048, 34.615], [-118.449, 34.543], [-118.619, 34.389], [-118.740, 34.212], [-118.718, 34.071]]] }
    },
    {
      "type": "Feature",
      "properties": { "iso2": "US", "iso3": "SD-CA", "name": "San Diego County", "country": "US", "county": "SD" },
      "geometry": { "type": "Polygon", "coordinates": [[[-117.235, 32.861], [-117.241, 32.755], [-117.164, 32.681], [-117.142, 32.584], [-117.092, 32.463], [-117.054, 32.292], [-116.960, 32.194], [-116.856, 32.166], [-116.675, 32.204], [-116.367, 32.320], [-116.147, 32.551], [-116.164, 32.806], [-116.411, 33.073], [-116.730, 33.082], [-117.092, 32.995], [-117.252, 32.963], [-117.235, 32.861]]] }
    }
  ]
}
```

## 配置 GeoJSON 复杂度

上传的 GeoJSON 文件的复杂度使用以下集群设置配置：

| 设置 | 默认值 | 描述 |
| :--- | :--- | :--- |
| `plugins.geospatial.geojson.max_coordinates_per_geo` | `10000` | 每个几何体允许的最大坐标数。 |
| `plugins.geospatial.geojson.max_holes_per_polygon` | `1000` | 每个多边形允许的最大孔数。 |
| `plugins.geospatial.geojson.max_multi_geometries` | `100` | 多几何体对象中的最大几何体数。 |
| `plugins.geospatial.geojson.max_geometry_collection_nested_depth` | `5` | 几何体集合的最大嵌套深度。 |

有关更新动态设置的更多信息，请参阅[动态设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/#dynamic-settings)。

## 配置区域地图

有关通用可视化配置的信息，请参阅[配置可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/configuring-viz/)。

### 选项选项卡

| 设置 | 描述 |
| :--- | :--- |
| **矢量地图** | 包含地理边界的底图。选择内置地图或自定义上传的地图。 |
| **连接字段** | 矢量地图中用于匹配您的数据值的字段。 |
| **颜色方案** | 用于表示值的颜色渐变。 |
| **显示工具提示** | 启用后，悬停时显示区域值。 |

## 后续步骤

- 要选择不同的可视化类型，请参阅[可视化类型]({{site.url}}{{site.baseurl}}/dashboards/visualize/visualize-app/viz-types/)。
- 要将此可视化添加到仪表板，请参阅[创建仪表板]({{site.url}}{{site.baseurl}}/dashboards/dashboard/)。
