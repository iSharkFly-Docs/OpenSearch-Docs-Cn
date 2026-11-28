---
layout: default
title: Dashboards 管理
nav_order: 100
has_children: true
---

# Dashboards 管理
引入于 2.10 版本
{: .label .label-purple }

**Dashboards 管理** 是根据你的需求自定义 OpenSearch Dashboards 的命令中心。以下图像显示了界面的视图。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/dashboards-management-ui.png" alt="Dashboards 管理界面" width="700"/>

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/alert-icon.png" class="inline-icon" alt="警告图标"/>{:/} **注意**<br>OpenSearch 和 OpenSearch Dashboards 权限控制对各个功能的访问。如果你没有适当的访问权限，请咨询你的管理员。
{: .note}

## 应用程序

**Dashboards 管理** 中提供以下应用程序：

- **[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)：** 要访问 OpenSearch 数据，你需要创建索引模式，以便选择要使用的数据并定义字段的属性。索引模式工具使你能够从 UI 中创建索引模式。索引模式指向一个或多个索引、数据流或索引别名。
- **[数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)：** 数据源工具用于配置和管理 OpenSearch 用于收集和分析数据的数据源。你可以使用该工具在你的 [OpenSearch Dashboards 配置文件]({{site.url}}{{site.baseurl}}https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)副本中指定源配置。
- **[保存的对象](https://opensearch.org/blog/enhancement-multiple-data-source-import-saved-object/)：** 保存的对象工具帮助你组织和管理保存的对象。保存的对象是存储数据（如仪表板、可视化和地图）以供以后使用的文件。
- **[高级设置]({{site.url}}{{site.baseurl}}/dashboards/management/advanced-settings/)：** 高级设置工具使你能够灵活地个性化 OpenSearch Dashboards 的行为。该工具分为多个设置部分，如常规、辅助功能和通知，你可以使用它来自定义和优化许多 Dashboards 设置。
