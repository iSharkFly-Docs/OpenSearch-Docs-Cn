---
layout: default
title: 使用自托管地图服务器
parent: 配置地图
grand_parent: 在可视化应用中创建可视化
great_grand_parent: 构建数据可视化
nav_order: 40
redirect_from:
  - /dashboards/visualize/selfhost-maps-server/
  - /dashboards/selfhost-maps-server/
---

# 使用自托管地图服务器

OpenSearch Dashboards 的自托管地图服务器提供在离线环境中访问默认地图服务的功能。兼容 OpenSearch 的地图 URL 包括带有地图切片和矢量的地图清单、地图切片和地图矢量。

以下部分提供了设置和使用 OpenSearch Dashboards 自托管地图服务器的步骤。

您可以从官方 OpenSearch [Docker Hub 仓库](https://hub.docker.com/u/opensearchproject)访问 `maps-server` 镜像。
{: .note}

## 拉取 Docker 镜像

打开终端并运行以下命令：

`docker pull opensearchproject/opensearch-maps-server:1.0.0`

## 设置服务器

在运行服务器之前，您必须设置地图切片。您有两个设置选项：使用 OpenSearch 提供的地图服务切片集，或生成栅格切片集。

### 选项 1：使用 OpenSearch 提供的地图服务切片集

创建 Docker 卷以保存切片集：

`docker volume create tiles-data`

从 OpenSearch 地图服务下载切片集。根据所需的缩放级别，有两个行星切片集可用：

- 缩放级别 8 (https://maps.opensearch.org/offline/planet-osm-default-z0-z8.tar.gz)
- 缩放级别 10 (https://maps.opensearch.org/offline/planet-osm-default-z0-z10.tar.gz)

缩放级别 10 的行星切片集（压缩后 2 GB/解压后 6.8 GB）大约是缩放级别 8 切片集（压缩后 225 MB/解压后 519 MB）的 10 倍大小。
{: .note}

```
docker run \
    -e DOWNLOAD_TILES=https://maps.opensearch.org/offline/planet-osm-default-z0-z8.tar.gz \
    -v tiles-data:/usr/src/app/public/tiles/data/ \
    opensearch/opensearch-maps-server \
    import
```

### 选项 2：生成栅格切片集

要生成栅格切片集，请使用[栅格切片生成管道](https://github.com/opensearch-project/maps/tree/main/tiles-generation/cdk)，然后使用切片集的绝对路径创建卷以启动服务器。

## 启动服务器

使用以下命令使用 Docker 卷 `tiles-data` 启动服务器。以下命令是使用主机 URL "localhost" 和端口 "8080" 的示例：

```
docker run \
    -v tiles-data:/usr/src/app/public/tiles/data/ \
    -e HOST_URL='http://localhost' \
    -p 8080:8080 \
    opensearch/opensearch-maps-server \
    run
```

或者，如果您生成了栅格切片集，请使用该切片集运行服务器：

```
docker run \
    -v /absolute/path/to/tiles/:/usr/src/app/dist/public/tiles/data/ \
    -p 8080:8080 \
    opensearch/opensearch-maps-server \
    run
```
通过在主机上的浏览器中打开以下每个链接或使用 `curl` 命令（例如 `curl http://localhost:8080/manifest.json`）确认服务器正在运行。

* 地图清单 URL：`http://localhost:8080/manifest.json`
* 地图切片 URL：`http://localhost:8080/tiles/data/{z}/{x}/{y}.png`
* 地图切片演示 URL：`http://localhost:8080/`

## 在 OpenSearch Dashboards 中使用自托管地图服务器

您可以通过将参数添加到 `opensearch_dashboards.yml` 或在 OpenSearch Dashboards 中配置默认 WMS 属性来使用自托管地图服务器与 OpenSearch Dashboards。

### 选项 1：配置 opensearch_dashboards.yml

在 `opensearch_dashboards.yml` 中配置清单 URL：

`map.opensearchManifestServiceUrl: "http://localhost:8080/manifest.json"`

### 选项 2：在 OpenSearch Dashboards 中配置默认 WMS 属性

1. 在 OpenSearch Dashboards 控制台中，选择**仪表板管理** > **高级设置**。
2. 在**默认 WMS 属性**下找到 `visualization:tileMap:WMSdefaults`。
3. 将 `"enabled": false` 更改为 `"enabled": true` 并添加有效地图服务器的 URL。

## 许可证

切片根据 [Natural Earth 矢量地图数据使用条款](https://www.naturalearthdata.com/about/terms-of-use/)和 [OpenStreetMap 版权和许可证](https://www.openstreetmap.org/copyright)生成。

## 相关文档

* [配置 Web 地图服务（WMS）]({{site.url}}{{site.baseurl}}/dashboards/visualize/maptiles/)
* [坐标地图]({{site.url}}{{site.baseurl}}/dashboards/visualize/coordinate-maps/)
* [区域地图]({{site.url}}{{site.baseurl}}/dashboards/visualize/region-maps/)
