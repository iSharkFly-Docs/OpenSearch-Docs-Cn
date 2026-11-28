---
layout: default
title: 操作面板
nav_order: 60
redirect_from:
  - /observing-your-data/operational-panels/
  - /observability-plugin/operational-panels/
---

# 操作面板

OpenSearch Dashboards 中的操作面板是使用[管道处理语言]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index) (PPL) 查询生成的可视化集合。

## 操作面板入门

如果你想在不添加任何数据的情况下开始使用操作面板，请展开 **操作** 菜单，选择 **添加示例**，Dashboards 会添加一组带有保存的可视化的操作面板供你探索。

## 创建操作面板

要创建操作面板并添加可视化：

1. 从 **添加可视化** 下拉菜单中，选择 **选择现有可视化** 或 **创建新可视化**，这将带你进入[事件分析]({{site.url}}{{site.baseurl}}/observing-your-data/event-analytics)浏览器，你可以在那里使用 PPL 创建可视化。
1. 如果你要添加已存在的可视化，请从下拉菜单中选择一个可视化。
1. 选择 **添加**。

![操作面板示例]({{site.url}}{{site.baseurl}}/images/operational-panel.png)

要在操作面板中搜索特定可视化，请使用 PPL 查询搜索你已添加到面板的数据。
