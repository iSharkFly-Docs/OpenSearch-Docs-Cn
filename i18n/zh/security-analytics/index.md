---
layout: default
title: 关于安全分析
nav_order: 1
has_children: false
has_toc: false
nav_exclude: true
permalink: /security-analytics/
redirect_from:
  - /security-analytics/index/
---


# 关于安全分析


安全分析是 OpenSearch 的安全信息和事件管理（SIEM）解决方案，旨在调查、检测、分析和响应可能危及企业和组织及其在线运营成功的安全威胁。这些威胁包括机密数据的潜在泄露、网络攻击和其他不利的安全事件。安全分析提供了一个开箱即用的解决方案，可随任何 OpenSearch 发行版自动安装。它包括定义检测参数、生成告警和有效响应潜在威胁所需的工具和功能。


### 资源和信息

作为 OpenSearch 项目的一部分，安全分析存在于开源社区中，并受益于该社区的反馈和贡献。要了解更多关于其开发提案、贡献选项和平台一般信息，请参阅 GitHub 上的 [Security Analytics 仓库](https://github.com/opensearch-project/security-analytics)。

如果你想提供可以帮助改进安全分析的反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/c/plugins/security-analytics/73)的讨论。


---
## 组件和概念

安全分析包括许多对其运行至关重要的工具和功能。以下部分总结了组成该插件的主要组件。


### 检测器

检测器是核心组件，配置用于识别与 [MITRE ATT&CK](https://attack.mitre.org/) 组织维护的不断增长的对手战术和技术知识库相对应的一系列网络安全威胁。检测器使用日志数据来评估系统中发生的事件。然后它们应用为检测器指定的一组安全规则，并根据这些事件确定发现结果。

有关配置检测器的信息，请参阅[创建检测器]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/detectors-config/)。


### 日志类型

日志类型提供用于评估系统中发生的事件的数据。OpenSearch 支持多种类型的日志，并为最常见的日志源提供开箱即用的映射。有关安全分析当前支持的日志类型列表，请参阅[支持的日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/log-types/)。

在创建检测器时指定日志类型，包括将日志字段映射到检测器的步骤。安全分析还会根据特定的日志类型自动选择一组适当的规则并为检测器填充它们。


### 检测规则

安全规则或威胁检测规则定义了应用于摄取的日志数据的条件逻辑，使系统能够识别感兴趣的事件。安全分析使用预打包的开源 [Sigma 规则](https://github.com/SigmaHQ/sigma)作为描述相关日志事件的起点。但由于其固有的灵活格式和易于移植性，Sigma 规则为安全分析用户提供了导入和自定义规则的选项。你可以使用 OpenSearch Dashboards 或 API 利用这些选项。

有关配置规则的信息，请参阅[使用规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/rules/)。


### 发现结果

每当检测器将规则与日志事件匹配时，就会生成发现结果。发现结果不一定指向系统中的即时威胁，但它们总是隔离一个感兴趣的事件。由于它们代表检测器特定定义的结果，发现结果包括选定规则、日志类型和规则严重性的独特组合。因此，你可以在"发现结果"窗口中搜索特定的发现结果，并可以根据严重性和日志类型过滤列表中的发现结果。

要了解更多关于发现结果的信息，请参阅[使用发现结果]({{site.url}}{{site.baseurl}}/security-analytics/usage/findings/)。


### 告警

在定义检测器时，你可以指定将触发告警的某些条件。当事件触发告警时，系统会向首选渠道发送通知，例如 Amazon Chime、Slack 或电子邮件。当检测器匹配一个或多个规则时，可以触发告警。可以通过规则严重性和标签设置进一步的条件。你还可以创建带有自定义主题行和消息正文的通知消息。

有关设置告警的信息，请参阅[创建检测器]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/detectors-config/)。有关在"告警"窗口中管理告警的信息，请参阅[使用告警]({{site.url}}{{site.baseurl}}/security-analytics/usage/alerts/)。


### 关联引擎

关联引擎使安全分析能够比较来自不同日志类型的发现结果，并在它们之间绘制关联。这有助于理解来自基础设施中不同系统的发现结果之间的关系，并增加对事件有意义且需要关注的信心。

关联引擎使用关联规则来定义涉及不同日志类型的威胁场景。然后它可以对日志执行查询，以匹配来自这些不同日志源的相关发现结果。为了描绘不同日志中发生的事件之间的关系，关联图提供了发现结果、它们的连接以及这些连接的接近程度的可视化表示。虽然关联规则定义了要查找的威胁场景，但该图提供了可视化，帮助你识别安全事件链中不同发现结果之间的关系。

要了解更多关于为关联规则定义威胁场景的信息，请参阅[创建关联规则]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/correlation-config/)。要了解更多关于使用关联图的信息，请参阅[使用关联图]({{site.url}}{{site.baseurl}}/security-analytics/usage/correlation-graph/)。


---
## 第一步

要开始使用安全分析，你需要定义检测器、摄取日志数据、生成发现结果、定义关联规则和配置告警。请参阅[设置安全分析]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/index/)开始配置平台以满足你的目标。
