---
layout: default
title: 创建关联规则
parent: 设置安全分析
nav_order: 17
---

# 创建关联规则

关联规则允许你通过匹配不同日志类型中发生的威胁事件签名来定义涉及基础设施中多个系统的威胁场景。一旦规则包含至少两个不同的日志源以及定义预期威胁场景的首选字段和字段值，关联引擎就可以查询相关规则中指定的索引，并识别发现结果之间的任何关联。

---
## 配置规则

在规则配置中至少有两个数据源是在基础设施中不同系统之间建立连接和识别关联的基础。因此，每个关联规则至少需要两个查询。但是，你可以包含两个以上的查询，以更好地定义威胁场景并查找多个系统之间的关联。按照以下步骤创建关联规则：

1. 首先在 OpenSearch Dashboards 主菜单中选择**安全分析**。然后从屏幕左侧的安全分析菜单中选择**关联规则**。将显示**关联规则**页面，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/sec-analytics/create-corr-rule.png" alt="关联规则页面" width="85%">

1. 选择**创建关联规则**。**创建关联规则**窗口将打开。
1. 在**关联规则详细信息**字段中，输入规则的名称，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/sec-analytics/corr-rule-config1.png" alt="关联规则名称" width="50%">

1. **关联查询**字段包含两个下拉列表。在**选择索引**下拉列表中，指定数据源的索引或索引模式。在**日志类型**下拉列表中，指定与索引关联的日志类型，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/sec-analytics/corr-rule-config2.png" alt="查询的数据源和日志类型" width="45%">

1. 在**字段**下拉列表中，指定一个日志字段。在**字段值**文本框中，输入字段的值，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/sec-analytics/corr-rule-config3.png" alt="查询的字段和字段值" width="45%">

1. 要向查询添加更多字段，请选择**添加字段**。
1. 配置第一个查询后，重复上一步配置第二个查询。你可以选择窗口底部的**添加查询**为规则添加更多查询，如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/Security/sec-analytics/corr-rule-config4.png" alt="关联规则的第二个查询" width="50%">

1. 规则完成后，选择窗口右下角的**创建关联规则**。OpenSearch 创建一个新规则，屏幕返回到**关联规则**窗口，新规则出现在关联规则表中。要编辑规则，请选择**名称**列中的规则名称。**编辑关联规则**窗口将打开。

---
## 设置时间窗口

集群设置 API 允许你在设定的时间窗口内关联发现结果。例如，如果你的时间窗口是三分钟，系统只有在威胁场景中定义的发现结果在三分钟内发生时才会尝试关联它们。默认情况下，时间窗口是五分钟。有关集群设置 API 的更多信息，请参阅[集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/)。

### 示例请求

以下 PUT 调用将时间窗口设置为两分钟：

```json
PUT /_cluster/settings
{
  "transient": {
    "plugins.security_analytics.correlation_time_window": "2m"
  }
}
```
{% include copy-curl.html %}

---
## 下一步

创建检测器和关联规则后，你可以使用关联图观察来自不同日志源的发现结果之间的关联。有关使用关联图的信息，请参阅[使用关联图]({{site.url}}{{site.baseurl}}/security-analytics/usage/correlation-graph/)。
