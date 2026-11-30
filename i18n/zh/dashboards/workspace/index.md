---
layout: default
title: 工作区入门
parent: 工作区
nav_order: 0
redirect_from:
  - /dashboards/workspace/
---

# 工作区入门
**2.18 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 2.18 引入了增强的主页，提供所有工作区的全面视图。

新主页包括以下功能: 

1. **创建工作区**按钮，供 [OpenSearch Dashboard 管理员]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/#configuring-dashboard-administrators)导航到[创建工作区]({{site.url}}{{site.baseurl}}/dashboards/workspace/create-workspace/)页面。
2. 工作区访问时间信息和工作区概述页面的链接。
3. 显示工作区用途信息的用例信息图标。
4. **查看所有工作区**按钮，导航到[工作区管理]({{site.url}}{{site.baseurl}}/dashboards/workspace/manage-workspace/#navigating-the-workspaces-list)页面。
5. 通过**从文档了解更多**按钮链接到最新的 OpenSearch 文档，以及通过**在 playground.opensearch.org 探索实时演示环境**按钮链接到 [OpenSearch Playground](https://playground.opensearch.org/app/home#/)。

导航逻辑根据您的工作区访问级别将您定向到适当的页面，确保无缝的用户体验:

- 如果您配置了默认工作区，您将被定向到工作区概述页面。
- 如果您只有一个工作区，您将被定向到该工作区的概述页面。
- 如果您有多个工作区，您将被定向到新主页。
- 如果您没有工作区，您将被定向到新主页。
