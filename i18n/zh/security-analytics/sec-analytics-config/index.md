---
layout: default
title: 设置安全分析
nav_order: 10
has_children: true
has_toc: false
redirect_from:
  - /security-analytics/sec-analytics-config/
---

# 设置安全分析

在安全分析能够开始生成发现结果和发送告警之前，管理员必须创建检测器并使日志数据对系统可用。一旦检测器能够生成发现结果，你就可以微调告警以关注特定的感兴趣领域。以下步骤概述了在安全分析中设置组件的基本工作流程。

1. 创建威胁检测器和告警，并摄取日志数据。有关更多信息，请参阅[创建检测器]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/detectors-config/)。
1. 考虑[创建关联规则]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/correlation-config/)以识别系统中不同日志中发生的事件和可能威胁之间的连接。
1. 检查检测器输出生成的发现结果并创建任何其他告警。
1. 如果需要，创建自定义规则以更好地聚焦检测器关注系统中的高优先级问题。有关更多信息，请参阅[创建检测规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/rules/#creating-detection-rules)。

## 导航到安全分析

1. 要开始，请选择 Dashboards 主页上的顶部菜单，然后选择**安全分析**。将显示安全分析的概览页面。
1. 从页面左侧的选项中，选择**检测器**开始创建检测器。

<img src="{{site.url}}{{site.baseurl}}/images/Security/secanalytics-det-nav.png" alt="导航到创建检测器页面" width="70%">
