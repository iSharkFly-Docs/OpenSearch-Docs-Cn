---
layout: default
title: 应用程序分析
nav_order: 10
redirect_from:
  - /observing-your-data/app-analytics/
---

# 应用程序分析

你可以使用应用程序分析创建自定义可观测性应用程序来查看系统的可用性状态，你可以将日志事件与链路追踪和指标数据组合成整体系统健康状况的单一视图。这使你能够快速在日志、链路追踪和指标之间切换，以深入挖掘任何问题的根源。

## 应用程序分析入门

要开始，请选择 OpenSearch Dashboards 界面左上角的菜单按钮。接下来，选择 **可观测性**，然后选择 **应用程序分析**。

### 创建应用程序

1. 选择 **创建应用程序**。
2. 输入应用程序的名称，并可选择添加描述。
3. 至少执行以下操作之一：

- 使用 [PPL]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index) 指定基础查询。

应用程序创建后无法更改基础查询。
{: .note }

- 从下拉菜单或服务地图中选择服务和实体。
- 从下拉菜单或表格中选择链路追踪组。

4\. 选择 **创建**。

### 创建可视化

1. 选择 **日志事件** 选项卡。
1. 使用 [PPL]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index) 在基础查询上构建。
1. 选择 **可视化** 选项卡查看你的可视化。
1. 展开 **保存** 下拉菜单，输入可视化的名称，然后选择 **保存**。

要查看你的可视化，请选择 **面板** 选项卡。

### 配置可用性

可用性是由[时间序列指标]({{site.url}}{{site.baseurl}}/observing-your-data/app-analytics/#时间序列指标)上设置的可用性级别确定的应用程序状态。

要创建可用性级别，你必须配置以下内容：
- color：主页上可用性徽章的颜色。
- name：主页上可用性徽章中的文本。
- expression：用于确定可用性的比较运算符。
- value：计算可用性时使用的值。

![配置可用性]({{site.url}}{{site.baseurl}}/images/app_availability_level.gif)

默认情况下，应用程序分析显示数据过去 24 小时的结果。要查看不同时间范围的数据，请使用日期和时间选择器。

#### 时间序列指标

时间序列指标是任何具有跨越时间戳的查询且为折线图的可视化。然后你可以使用 PPL 在日志上定义任意条件，以创建随时间变化的可视化。

##### 示例
```
source = <index_name> | ... | ... | stats ... by span(<timestamp_field>, 1h)
```

在可视化配置中选择 **折线图** 以创建时间序列指标。

![将可视化更改为折线图]({{site.url}}{{site.baseurl}}/images/visualization-line-type.gif)
