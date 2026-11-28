---
layout: default
title: 创建自定义日志类型
parent: 设置安全分析
nav_order: 18
---


# 创建自定义日志类型

日志类型表示安全分析中用于威胁检测的不同数据源。除了安全分析支持的标准[日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/log-types/)外，你还可以为威胁检测器创建自定义日志类型。

## 创建自定义日志类型

要创建自定义日志类型：
1. 从仪表板中，选择 **OpenSearch 插件** > **安全分析**，然后选择**检测器** > **日志类型**。
1. 选择**创建日志类型**。
1. 输入日志类型的名称和描述（可选）。

   日志类型名称支持字符 a--z（小写）、0--9、连字符和下划线。
   {: .note }

1. 选择一个类别。类别列在[支持的日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/log-types/)中。
1. 选择屏幕右下角的**创建日志类型**。屏幕返回到**日志类型**页面，新的日志类型出现在列表中。请注意，新日志类型的来源显示为**自定义**。

## 日志类型 API

要使用 REST API 执行自定义日志类型的操作，请参阅[日志类型 API]({{site.url}}{{site.baseurl}}/security-analytics/api-tools/log-type-api/)。
