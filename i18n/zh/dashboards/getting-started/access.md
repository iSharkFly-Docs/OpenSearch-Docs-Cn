---
title: 访问 OpenSearch Dashboards
---

# 访问 OpenSearch Dashboards

一旦 OpenSearch 和 OpenSearch Dashboards 运行起来，打开浏览器并导航到以下 URL:

- `http://localhost:5601` 或 `https://localhost:5601` 用于本地安装。
- [https://playground.opensearch.org/app/home#/](https://playground.opensearch.org/app/home#/) 用于 OpenSearch Playground。

如果您的集群使用安全插件，OpenSearch Dashboards 会打开登录页面。使用 `admin` 用户和您在安装 OpenSearch 时在 `OPENSEARCH_INITIAL_ADMIN_PASSWORD` 中设置的密码登录。有关更多信息，请参阅[设置初始管理员密码](/security/configuration/passwords/#setting-the-initial-admin-password)。

::: info NOTE
>- _OpenSearch Dashboards_ 指的是 OpenSearch 的 Web UI---您在浏览器中看到的应用程序。
>- **仪表板**应用程序是 OpenSearch Dashboards 中用于将可视化组合到单个页面的工具。
>- _仪表板_(小写)是在**仪表板**应用程序中创建的单个可视化页面。
:::

## 访问本节中使用的应用程序

入门教程使用发现、可视化和仪表板应用程序以及开发工具控制台。使用 UI 左侧的_左侧导航面板_选择您要使用的任何应用程序或设置页面。要打开导航面板，请选择页面顶部标题栏中的 <img src="/images/icons/menu-icon.png" class="inline-icon" alt="菜单图标"/> (菜单) 图标。有关主页和左侧导航面板的更多信息，请参阅[导航 OpenSearch Dashboards](/dashboards/navigating-ui)。

### 经典导航

在未启用工作区的安装中，左侧导航面板直接列出所有应用程序。下图突出显示了教程中使用的应用程序。

*带有经典导航的 OpenSearch Dashboards 主页*

1. 准备您的数据。
1. 探索发现应用程序。
1. 探索仪表板应用程序。
1. 探索可视化应用程序。
1. 在 OpenSearch Dashboards 中运行查询。

本文档中的示例使用经典导航。如果您启用了工作区，菜单结构会有所不同，但相同的应用程序在您的工作区中可用。

### 工作区导航

如果启用了工作区，请先创建并选择一个工作区。有关更多信息，请参阅[工作区导航](/dashboards/navigating-ui#workspaces-navigation)。下图显示了示例分析工作区中的左侧导航，包括教程中使用的应用程序。

*分析工作区中的左侧导航*

1. 准备您的数据。
1. 探索发现应用程序。
1. 探索仪表板应用程序。
1. 探索可视化应用程序。
1. 在 OpenSearch Dashboards 中运行查询。

## 后续步骤

- 要了解每个应用程序的功能，请参阅[了解主要应用程序](/dashboards/getting-started/learn-dashboards)。
