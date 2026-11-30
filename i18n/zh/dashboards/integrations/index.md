---
layout: default
title: 集成
nav_order: 100
has_children: false
redirect_from:
  - /integrations/
  - /integrations/index/
  - /dashboards/integrations/
---

# OpenSearch Dashboards 集成
**2.9 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的**集成**应用程序提供了一个用户友好的平台，用于数据可视化、查询和投影资源数据，例如流日志。_集成资产_，如 NGINX 或 Amazon Virtual Private Cloud (VPC)，包含元数据、数据映射和可视化的捆绑包，简化了资源数据的监控，无需冗余的配置步骤。

下图显示了 OpenSearch Dashboards 中可用的集成资产。

![OpenSearch Dashboards 中可用的集成资产]({{site.url}}{{site.baseurl}}/images/dashboards/integrations-assets.png)



## 用例

**集成**考虑了跨多个领域的既定数据模式，为您提供无缝的数据映射和集成，适用于各种用例，例如电商产品搜索、可观测性监控(例如，跟踪和指标分析)以及安全监控和威胁分析。

## 用于可观测性的 OpenTelemetry 协议

一致的遥测数据模式对于有效的可观测性至关重要，使跨应用程序、服务和基础设施组件的数据关联和分析成为可能，以提供系统行为和性能的整体视图。

OpenSearch 采用 [OpenTelemetry (OTel)](https://opentelemetry.io/) 协议作为其可观测性解决方案的基础。OTel 是一个社区驱动的标准，为指标、日志和跟踪定义了一致的模式和数据收集方法。它得到 API、SDK 和遥测收集器的广泛支持，支持自动仪器化等功能，实现无缝的可观测性集成。

这种共享模式允许跨不同数据源的交叉关联和分析。为此，OpenSearch 派生了[简单可观测性模式](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability)，它将 OTel 标准编码为 OpenSearch 映射。OpenSearch 还支持[管道处理语言 (PPL)]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/)，它专为可观测性用例中的高维查询而设计。



## 摄取数据

摄取到 OpenSearch 的数据必须符合数据集成及其关联仪表板支持的模式。需要兼容的数据管道，例如以下:

- [Data Prepper](https://github.com/opensearch-project/data-prepper)
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)
- [Fluent Bit for OpenSearch](https://docs.fluentbit.io/manual/pipeline/outputs/opensearch)

这些管道使用 OTel 模式(或简单模式)将信号文档索引到表示观察到的资源信号的正确索引中。有关索引命名约定，请参阅[命名约定](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/schema/observability/Naming-convention.md)。

### 摄取结构

每个集成资产包含以下元数据和资产:

* 名称和描述
* 源 URL 和许可证
* 模式规范，例如，映射或组件映射
* 用于测试功能的示例数据
* 资产，如仪表板、索引模式、查询或警报



## 安装集成资产

集成资产可以直接从每个 OpenSearch 版本附带的[默认目录](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/integrations/Release.md)安装。

要安装资产，请执行以下步骤:

1. 转到**集成** > **可用**以查看可用选项。
2. 选择一个工具，例如 **NGINX** 或 **Amazon VPC**。您可以选择**添加**以使用预打包的集成资产添加或配置新的数据集成。您可以选择**试用**以在完全添加之前测试或探索集成。
3. 在**可用**页面上，选择**类别**下拉菜单以过滤集成列表。

### 试用演示

要试用预打包的集成资产，请执行以下步骤:

1. 在**集成**页面上，选择 **NGINX**。
2. 选择**试用**按钮。**试用**选项会自动创建示例索引模板，向模板添加示例数据，然后基于该数据创建集成。
3. 从**资产列表**中选择一个资产。资产包括仪表板、索引模式和可视化。
4. 预览数据可视化和示例数据详细信息。下图显示了一个示例。

  ![带有可视化的集成仪表板]({{site.url}}{{site.baseurl}}/images/integrations/nginx-integration-dashboard.png)

## 加载自定义集成资产

要加载自定义集成资产，请执行以下步骤:

1. 从[目录存储库](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/integrations/Release.md)下载集成工件。
2. 转到 **Dashboards 管理** > **保存的对象**。
3. 在右上角工具栏菜单上选择**导入**，导航到保存集成工件的文件夹，然后选择文件(扩展名为 .ndjson 的文件)。下图显示了此步骤的示例。
  ![导入文件夹窗口]({{site.url}}{{site.baseurl}}/images/integrations/integration-import-file.png)
4. 选择您上传的保存的对象以确认它已上传到**保存的对象**。下图显示了此步骤的示例。
  ![集成保存的对象列表]({{site.url}}{{site.baseurl}}/images/integrations/select-uploaded-integration.png)



## 开发者资源

有关示例代码、文章、教程和 API 参考，请参阅以下开发者资源:

- [OpenSearch 集成存储库](https://github.com/opensearch-project/opensearch-catalog)
- [OpenSearch 集成参考文档](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/integrations)
- [OpenSearch 可观测性目录](https://htmlpreview.github.io/?https://github.com/opensearch-project/opensearch-catalog/blob/main/integrations/observability/catalog.html)
- [OpenSearch 可观测性目录发布页面](https://github.com/opensearch-project/opensearch-catalog/blob/main/docs/integrations/Release.md)
- [简单可观测性模式](https://github.com/opensearch-project/opensearch-catalog/tree/main/docs/schema/observability)

## 后续步骤

- 要请求目录中不可用的集成，请提交[集成请求](https://github.com/opensearch-project/dashboards-observability/issues/new?assignees=&labels=integration%2C+untriaged&projects=&template=integration_request.md&title=%5BIntegration%5D)。
