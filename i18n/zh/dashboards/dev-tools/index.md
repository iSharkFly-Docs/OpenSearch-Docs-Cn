---
layout: default
title: 使用开发工具
parent: 探索数据
nav_order: 20
has_children: true
has_toc: false
redirect_from:
  - /dashboards/run-queries/
  - /dashboards/dev-tools/run-queries/
  - /dashboards/dev-tools/index-dev/
  - /dashboards/visualize/run-queries/
  - /dashboards/discover/run-queries/
  - /dashboards/dev-tools/
---

# 使用开发工具

OpenSearch Dashboards 中的**开发工具**应用程序提供了查询集群和测试查询及摄取模式的工具。

如果您是开发工具应用程序的新手，请参阅[在开发工具控制台中运行查询]({{site.url}}{{site.baseurl}}/dashboards/getting-started/explore-dev-tools/)以获取实践介绍。
{: .tip}

## 导航到开发工具

要打开开发工具，请在 OpenSearch Dashboards 主页上选择**开发工具**，如下图所示。

![从主页打开开发工具控制台]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-main.png)

您可以从任何其他页面打开开发工具，方法是导航到主菜单并选择**管理** > **开发工具**，如下图所示。

![从所有页面打开开发工具控制台]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-left.png){: width="200" }

在启用了工作区的安装中，选择导航面板左下角的代码图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/code-icon.png" class="inline-icon" alt="代码图标"/>{:/})。

## 使用开发工具

**开发工具**应用程序如下图所示。

![开发工具控制台应用程序]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-console.png)

开发工具包含以下应用程序:

- [**控制台**]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/console/)向 OpenSearch 发送 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 查询和其他 REST API 请求，并显示响应。
- [**Grok 调试器**]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/grok-debugger/)在您将 [Grok 模式]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/grok/)用于摄取管道之前，针对示例日志数据构建和测试它们。
- [**查询分析器**]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/query-profiler/)测量搜索查询的每个部分运行需要多长时间，以便您可以识别慢速组件。
