---
layout: default
title: 概览页面
parent: 使用安全分析
nav_order: 25
---

# 概览页面

当你从顶部菜单选择**安全分析**时，会显示概览页面。概览页面由五个部分组成：
* 发现结果和告警计数
* 最近的告警
* 最近的发现结果
* 最常触发的检测规则
* 检测器

每个部分都为安全分析的每个元素提供摘要描述，以及允许你对每个项目执行操作的控件。

---
## 概览和入门

概览页面的上部包含两个控制按钮，用于刷新信息和开始使用安全分析。你可以选择**刷新**按钮刷新页面上的所有信息。

你还可以选择**入门**链接展开"开始使用安全分析"窗口，其中包含设置步骤的摘要以及允许你跳转到任何步骤的控制按钮。

<img src="{{site.url}}{{site.baseurl}}/images/Security/overview.png" alt="带有入门快速启动窗口的概览页面" width="85%">

* 在设置的步骤 1 中，选择**创建检测器**来定义检测器。
* 在步骤 2 中，选择**查看发现结果**转到"发现结果"页面。有关此页面的详细信息，请参阅[使用发现结果]({{site.url}}{{site.baseurl}}/security-analytics/usage/findings/)。
* 在步骤 3 中，选择**查看告警**转到"安全告警"页面。有关此页面的详细信息，请参阅[使用告警]({{site.url}}{{site.baseurl}}/security-analytics/usage/alerts/)。
* 在步骤 4 中，选择**管理规则**转到"规则"页面。有关规则的更多信息，请参阅[使用规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/rules/)。

---
## 发现结果和告警计数

"发现结果和告警计数"部分提供了一个图表，显示最新发现结果的数据。使用**分组依据**下拉列表选择**所有发现结果**或**日志类型**。

<img src="{{site.url}}{{site.baseurl}}/images/Security/count.png" alt="显示发现结果和告警计数的图表" width="75%">

---
## 最近的告警

"最近的告警"表按时间、触发器名称和告警严重性显示最近的告警。选择**查看告警**转到"告警"页面。

<img src="{{site.url}}{{site.baseurl}}/images/Security/recent-alerts.png" alt="显示最近告警的表格" width="50%">

---
## 最近的发现结果

"最近的发现结果"表按时间、规则名称、规则严重性和检测器显示最近的发现结果。选择**查看所有发现结果**转到"发现结果"页面。

<img src="{{site.url}}{{site.baseurl}}/images/Security/recent-findings.png" alt="显示最近发现结果的表格" width="50%">

---
## 最常触发的检测规则

此部分提供最常触发发现结果的检测规则的图形表示，以及它们与其他规则相比占整体的百分比。图表右侧列出了图表所代表的规则名称。你可以将鼠标悬停在图表上的每种颜色上，以查看它所代表的检测规则的详细信息。

<img src="{{site.url}}{{site.baseurl}}/images/Security/rule_graph.png" alt="概览页面上的检测规则图表" width="50%">

---
## 检测器

"检测器"部分按检测器名称、状态（活动/非活动）和日志类型显示可用检测器列表。选择**查看所有检测器**转到"检测器"页面。选择**创建检测器**直接转到"定义检测器"页面。

<img src="{{site.url}}{{site.baseurl}}/images/Security/detector-overview.png" alt="显示可用检测器的表格" width="50%">
