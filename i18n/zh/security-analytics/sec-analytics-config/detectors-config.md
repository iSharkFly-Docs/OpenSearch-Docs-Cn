---
layout: default
title: 创建检测器
parent: 设置安全分析
nav_order: 15
---

# 创建检测器

安全分析提供监控和响应各种安全威胁的选项和功能。检测器是确定要查找什么以及如何响应这些威胁的基本组件。本节介绍它们的创建和配置。

有关使用现有检测规则的信息，请参阅[创建检测规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/detectors/)。

---
## 步骤 1. 定义检测器

你可以通过命名检测器，然后选择数据源和检测器类型来定义新检测器。定义检测器后，你可以配置字段映射、创建检测器计划和设置告警。

要定义检测器：

1. 在**安全分析**主页或**检测器**页面上，选择**创建检测器**。
1. 为检测器提供名称和描述（可选）。
1. 在**数据源**部分，为日志数据选择一个或多个来源。使用星号（*）表示通配符模式。选择多个数据源时，它们的日志必须是相同类型。最好的做法是为不同的日志类型创建单独的检测器。安全分析还支持以下内容：

  - [别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)：将别名配置为数据源时，它必须附加到**写入**索引别名。使用别名时，确保你的文档通过别名摄取，而**不是**通过为其创建别名的索引摄取。
  - [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)：存储在多个索引中但使用单个命名资源调用的时间序列数据集。

1. 在**检测**部分，为数据源选择日志类型。有关支持的日志类型列表，请参阅[支持的日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/log-types/)。要创建自己的日志类型，请参阅[创建自定义日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/custom-log-type/)。

    当你选择 `network`、`cloudtrail` 或 `s3` 作为日志类型时，系统会自动创建一个检测器仪表板。该仪表板为检测器提供可视化，并可以提供对日志源数据的安全相关洞察。有关可视化的更多信息，请参阅[构建数据可视化]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)。


1. 展开**检测规则**以显示所选日志类型的可用检测规则列表。最初，默认选择所有规则。以下示例显示了与 **windows** 日志类型关联的规则。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/detector-rules.png" alt="选择威胁检测器日志类型以自动填充规则" width="100%">

    查看规则时，你可以执行以下操作：

    * 使用**规则名称**左侧的开关来选择或取消选择规则。
    * 使用**规则严重性**和**来源**下拉列表来筛选你想要选择的规则。
    * 使用**搜索**栏搜索特定规则。

    要快速选择一个或多个已知规则并忽略其他规则，首先关闭**规则名称**开关以取消选择所有规则，然后搜索目标规则名称并通过打开其开关单独选择每个规则。
    {: .tip }

1. 查看字段映射。字段映射允许系统准确地将事件数据从日志传递到检测器，然后使用这些数据触发告警。有关字段映射的更多信息，请参阅[关于字段名称的说明](#关于字段名称的说明)。

1. 选择是否启用[威胁情报]({{site.url}}{{site.baseurl}}/security-analytics/usage/detectors#threat-intelligence-feeds)源。威胁情报源仅适用于**标准**日志类型。

1. 在**检测器计划**部分，创建检测器运行频率的计划。指定时间单位和相应的数字来设置间隔。以下图像显示检测器每 3 分钟运行一次。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/detector-schedule.png" alt="检测器计划设置以确定检测器运行频率" width="40%">

1. 选择**下一步**。将出现**设置告警**页面并显示告警触发器的设置。


---
## 步骤 2. 设置告警

创建检测器的第二步涉及设置告警。告警被配置为创建触发器，当与一组检测规则条件匹配时，发送可能的安全事件通知。你可以选择规则名称、规则严重性和标签的任意组合来定义触发器。一旦定义了触发器，告警设置允许你选择接收通知的渠道，并提供自定义通知消息的选项。

在检测器开始生成发现结果之前，至少需要一个告警条件。
{: .note }

你还可以从**发现结果**窗口配置告警。要了解如何从**发现结果**窗口设置告警，请参阅[发现结果列表]({{site.url}}{{site.baseurl}}/security-analytics/usage/findings/#the-findings-list)。添加其他告警的最后一个选项是编辑检测器并导航到**告警触发器**选项卡，你可以在其中编辑现有告警以及添加新告警。有关详细信息，请参阅[编辑检测器]({{site.url}}{{site.baseurl}}/security-analytics/usage/detectors/#editing-a-detector)。

要为检测器设置告警，请继续以下步骤：

1. 在**触发器名称**框中，可选地输入触发器的名称或编辑默认名称。
1. 要定义告警的规则匹配，请选择安全规则、严重性级别和标签。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/alert_rules.png" alt="定义告警" width="70%">

    * 选择一个或多个将触发告警的规则。将光标放在**规则名称**框中并输入名称进行搜索。要删除规则名称，请选择名称旁边的 **X**。要删除所有规则名称，请选择下拉列表向下箭头旁边的 **X**。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/rule_name_delete.png" alt="删除所有选定的规则" width="45%">

    * 选择一个或多个规则严重性级别作为告警的条件。
    * 从标签列表中选择要包含作为告警条件的标签。

1. 要为告警定义通知，请分配告警严重性，选择通知渠道，并自定义为告警生成的消息。

    <img src="{{site.url}}{{site.baseurl}}/images/Security/alert_notify.png" alt="告警的通知设置" width="45%">

    * 为告警分配严重性级别，以向接收者指示其紧迫性。
    * 从**选择通知渠道**下拉列表中选择通知渠道。示例包括 Slack、Chime 或电子邮件。要创建新渠道，请选择字段右侧的**管理渠道**链接。通知的**渠道**页面将在新选项卡中打开，你可以在其中编辑和创建新渠道。有关通知的更多信息，请参阅[通知]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)文档。
    * 展开**显示通知消息**以显示消息首选项。消息主题和消息正文已填充当前告警配置的详细信息。你可以编辑这些文本字段以自定义消息。在消息正文文本框下方，你可以选择**生成消息**以在消息中填充更多详细信息，如规则名称、规则严重性级别和规则标签。
    * 选择**添加另一个告警触发器**以配置其他告警。

1. 在前面的字段中配置条件后，选择屏幕右下角的**创建检测器**。

## 集成的告警插件工作流

默认情况下，当你创建威胁检测器时，系统会自动为告警插件创建复合监视器和触发工作流。检测器的规则被转换为告警插件监视器的搜索查询，监视器根据从检测器配置派生的计划执行其查询。

你可以通过使用 `plugins.security_analytics.enable_workflow_usage` 设置启用或禁用工作流功能来更改自动生成的复合监视器的行为。此设置使用[集群设置 API]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/) 定义。

有关复合监视器及其工作流的更多信息，请参阅[复合监视器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/composite-monitors/)。

---


## 自动映射的字段

选择数据源和日志类型后，系统会尝试自动映射日志字段和规则字段之间的字段。切换到**映射的字段**选项卡以显示这些映射的列表。当字段名称彼此相似时，系统可以成功匹配两者，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/Security/automatic-mappings.png" alt="自动映射的字段映射示例" width="85%">

虽然这些自动匹配通常是可靠的，但检查**映射的字段**表中的映射并验证它们是否正确且按预期匹配仍然是一个好主意。如果你发现映射看起来不准确，可以使用下拉列表搜索并选择正确的字段名称。有关匹配字段名称的更多信息，请参阅以下部分。

## 可用字段

未自动映射的字段名称会出现在**可用字段**表中。在此表中，你可以手动将检测规则字段映射到数据源字段，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/Security/pending-mappings.png" alt="可用映射的字段映射示例" width="85%">

映射字段时，请考虑以下几点：
* **检测规则字段**列根据与所选日志类型关联的所有预打包规则列出字段名称。
* **数据源字段**列为每个检测器字段包含一个下拉列表。每个下拉列表包含从日志索引中提取的字段名称。
* 要将检测器字段名称映射到日志源字段名称，请使用下拉箭头打开日志源字段列表，并从列表中选择日志字段名称。要搜索日志字段列表中的名称，请在**选择数据源字段**框中输入文本。

* 一旦日志源字段名称被选中并映射到检测器字段名称，右侧**状态**列中的图标会从告警图标更改为复选标记。
* 在字段名称之间进行尽可能多的匹配，以完成检测器和日志源字段的准确映射。

### 关于字段名称的说明

如果你选择执行手动字段映射，你应该熟悉日志索引中的字段名称，并了解这些字段中包含的数据。如果你了解索引中的日志源字段，映射通常是一个简单的过程。

安全分析利用预打包的 Sigma 规则进行安全事件检测。因此，字段名称来自 Sigma 规则字段标准。然而，为了使它们更容易识别，我们根据以下规范为 Sigma 规则字段创建了别名：

- 对于所有日志类型，请访问开源 Elastic Common Schema (ECS) 规范。
- 对于 AWS CloudTrail、域名系统 (DNS) 日志类型和虚拟私有云 (VPC) 流日志，请访问 [Open Cybersecurity Framework](https://github.com/ocsf/ocsf-schema)。

这些别名规则字段名称是这些步骤中使用的字段名称。它们出现在映射表的**检测器字段名称**列中。

在以下位置，你可以找到所有支持的日志类型的 Sigma 规则字段名称到 ECS 规则字段名称的预定义映射：

- [支持的日志类型]({{site.url}}{{site.baseurl}}/security-analytics/sec-analytics-config/log-types/)参考文档。

- [GitHub Security Analytics](https://github.com/opensearch-project/security-analytics) 仓库。要查找字段映射：
   1. 导航到 [OSMappings](https://github.com/opensearch-project/security-analytics/tree/main/src/main/resources/OSMapping) 文件夹。
2. 选择日志类型的文件。例如，要查看与 Windows 日志类型的 ECS 规则字段对应的 Sigma 规则字段，请选择 [`windows_logtype.json` 文件](https://github.com/opensearch-project/security-analytics/blob/main/src/main/resources/OSMapping/windows_logtype.json)。文件中的 `raw_field` 值表示映射中的 Sigma 规则字段名称。

## Amazon Security Lake 日志

[Amazon Security Lake](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) 将安全日志和事件数据转换为 [Open Cybersecurity Schema Framework](https://docs.aws.amazon.com/security-lake/latest/userguide/open-cybersecurity-schema-framework.html) (OCSF) 以规范化组合数据并简化其管理。OpenSearch 支持从 Security Lake 以 OCSF 格式摄取日志数据，安全分析可以自动将字段从 OCSF 映射到 ECS（默认字段映射模式）。

可用作创建检测器的日志源的 Security Lake 日志类型包括 AWS CloudTrail、Amazon Route 53 和 Amazon VPC Flow Logs。鉴于 Amazon Route 53 捕获 DNS 活动，在[定义检测器](#步骤-1-定义检测器)时，其日志类型应指定为 **dns**。此外，由于 AWS CloudTrail 日志等日志可能以原始格式和 OCSF 格式捕获，因此最好以一种使这些日志保持分离和易于识别的方式命名索引。这在与安全分析相关的任何 API 中指定索引名称时非常有帮助。

要显示以原始格式或 OCSF 格式的日志索引的字段，请使用[获取映射视图]({{site.url}}{{site.baseurl}}/security-analytics/api-tools/mappings-api/#get-mappings-view) API，并在请求的 `index_name` 字段中指定索引。
{: .tip }


## 下一步

如果你准备好查看新检测器生成的发现结果，请参阅[使用发现结果]({{site.url}}{{site.baseurl}}/security-analytics/usage/findings/)部分。如果你想在处理发现结果之前导入规则或设置自定义规则，请参阅[使用检测规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/rules/)部分。

要配置安全分析以识别系统中不同日志中发生的事件之间的关联，请参阅[使用关联规则]({{site.url}}{{site.baseurl}}/security-analytics/usage/rules/)。
