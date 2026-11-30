---
layout: default
title: 配置 Web 地图服务（WMS）
grand_parent: 构建数据可视化
parent: 使用坐标和区域地图
nav_order: 30
redirect_from:
  - /dashboards/maptiles/
---

{%- comment -%}/docs/opensearch-dashboards/maptiles/ 重定向专门用于支持 OpenSearch Dashboards 1.0.0 中的 UI 链接。{%- endcomment -%}

# 配置 Web 地图服务（WMS）

开放地理空间联盟（OGC）Web 地图服务（WMS）规范是用于在网络上请求动态地图的国际规范。OpenSearch Dashboards 包含默认地图切片。对于专业地图，您可以按照以下步骤在 OpenSearch Dashboards 上配置 WMS：

1. 在 `https://<host>:<port>` 登录 OpenSearch Dashboards。例如，您可以通过连接到 [https://localhost:5601](https://localhost:5601) 来连接 OpenSearch Dashboards。默认用户名和密码是 `admin`。
2. 选择**管理** > **高级设置**。
3. 找到 `visualization:tileMap:WMSdefaults`。
4. 将 `enabled` 更改为 `true` 并添加有效 WMS 服务器的 URL，如以下示例所示：

   ```json
   {
     "enabled": true,
     "url": "<wms-map-server-url>",
     "options": {
       "format": "image/png",
       "transparent": true
     }
   }
   ```

Web 地图服务可能有许可费或限制，您有责任遵守任何此类费用或限制。
{: .note }
