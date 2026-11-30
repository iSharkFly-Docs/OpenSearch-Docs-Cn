---
layout: default
title: 威胁情报
nav_order: 40
has_children: true
redirect_from:
  - /security-analytics/threat-intelligence/
---

# 威胁情报

安全分析中的威胁情报提供了集成威胁情报源的能力。情报源包含入侵指标（IOC），通过设置威胁情报监控器在您的数据中搜索恶意指标。这些监控器会生成发现，并在威胁情报源中的恶意 IP、域名或哈希值与您的数据匹配时发送通知。


您可以通过以下方式与威胁情报交互：

- 威胁情报 API：要使用 API 操作配置威胁情报，请参阅[威胁情报 API]({{site.url}}{{site.baseurl}}/security-analytics/threat-intelligence/api/threat-intel-api/)。
- OpenSearch 仪表板：要通过 OpenSearch 仪表板界面配置和使用威胁情报，请参阅[入门指南]({{site.url}}{{site.baseurl}}/security-analytics/threat-intelligence/getting-started/)。