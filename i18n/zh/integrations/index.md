---
title: OpenSearch 集成
---

# OpenSearch 集成
<Badge type="tip" text="Introduced 2.9" />

OpenSearch 集成（Integrations）为 OpenSearch 和 OpenSearch Dashboards 用户提供了一个简单直接的起点，可用于可视化和理解特定资源（例如 NGINX）的日志和指标数据。一个 *集成* 包含一组元数据、数据映射和可视化内容，使你能够轻松监控来自集成资源的数据。

OpenSearch 项目希望听取你对此功能的反馈。欢迎在 [OpenSearch 论坛](https://forum.opensearch.org/)上告诉我们 OpenSearch 集成的使用体验以及可以改进的地方。

## 设置 OpenSearch 集成

有关最新的开发者信息，包括示例代码、文章、教程和 API 参考，请参阅以下资源：

- GitHub 上的 [Integrations 仓库](https://github.com/opensearch-project/observability/tree/e18cf354fd7720a6d5df6a6de5d53e51a9d43127/integrations)
- [集成创建指南](https://github.com/opensearch-project/dashboards-observability/wiki/Integration-Creation-Guide)
- [集成文档参考](https://github.com/opensearch-project/dashboards-observability/wiki/Integration-Documentation-Reference)
- [OpenSearch Dashboards 可观测性插件](https://github.com/opensearch-project/dashboards-observability/wiki)

## 集成模式

OpenSearch 集成模式（schema）概述了如何采集、分析和可视化数据。它涵盖了监控工具的选择和配置、数据采集方法、数据存储和保留策略，以及可视化和告警机制。它遵循 [OpenTelemetry 协议约定](https://github.com/open-telemetry)，并由 OpenSearch [可观测性简单模式（Simple Schema for Observability）](https://opensearch.org/docs/latest/observing-your-data/ssfo/)负责将 OpenTelemetry（OTel）模式转换为物理索引映射模板。

有关该模式的详细信息（包括模式示例），请参阅 [OpenSearch Observability README 文件](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/schema/observability/README.md)以及 [OpenSearch Observability wiki](https://github.com/opensearch-project/dashboards-observability/wiki/OpenSearch-Observability--Home#observability-schema)。

## 入门

使用 OpenSearch Dashboards 界面，你可以连接数据、应用程序和流程，从而集中管理你所使用的服务。所有集成都在同一个视图中提供，你可以从 OpenSearch Dashboards 的主页和主菜单进入该视图。

了解如何使用 OpenSearch Dashboards 界面完成以下操作：

- 访问集成
- 查看集成
- 添加集成

下图展示了集成界面的概览：

![集成入门演示](/images/integrations/nginx-integration.gif)

### 访问集成

要访问集成，请打开 OpenSearch Dashboards，然后从 **Management** 菜单中选择 **Integrations**。界面会显示已安装和可用的集成。

## 查看集成

要查看某个集成，请查看与该集成关联的仪表板。如果该集成没有关联的仪表板，请在 **Installed** 窗口下选择所需的集成，查看该集成的详细信息，例如资产和字段。

## 添加集成

如果你尚未安装任何集成，集成界面会提示你进行安装。受支持的集成列在 **Available** 窗口中。

要添加集成，请选择所需的预打包资产。目前，OpenSearch 集成有两种流程：Add（添加）或 Try it（试用）。以下示例使用 Try it 流程：

1. 在 **Integrations** 页面上，选择 **NginX Dashboard**。
2. 选择 **Try it** 按钮。*Try it 流程会自动创建一个示例索引模板，向该模板中添加示例数据，然后基于这些数据创建集成。*
3. 查看资产列表并选择一个仪表板资产。
4. 预览数据可视化和示例数据详情。
