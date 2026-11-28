---
layout: default
title: 告警
nav_order: 70
has_children: true
redirect_from:
  - /monitoring-plugins/alerting/
  - /monitoring-plugins/alerting/index/
---

# 告警

要创建告警，请执行以下操作：

- 配置一个_监控器_，这是一个按定义的计划运行并查询 OpenSearch 索引的作业。必需。
- 配置一个或多个_触发器_，定义生成事件的条件。可选。
- 配置_操作_，即告警触发后会发生什么。可选。

## 关键术语

下表列出了 OpenSearch 中常用的告警术语以及整个告警文档中使用的术语。

术语 | 定义
:--- | :---
监控器 | 按定义的计划运行并查询 OpenSearch 索引的作业。这些查询的结果随后用作一个或多个触发器的输入。
触发器 | 如果满足条件，则生成告���的条件。请参阅[触发器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/)。
告警 | 与触发器关联的事件。当创建告警时，触发器执行操作，包括发送通知。
操作 | 触发告警时执行的特定任务。请参阅[操作]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/actions/)。
通知 | 触发告警时发送给用户的消息。请参阅[通知]({{site.url}}{{site.baseurl}}/notifications-plugin/index/)。

## 告警状态

下表列出了告警状态。

状态 | 描述
:--- | :---
活动 | 告警正在进行中且未被确认。告警将保持此状态，直到你确认它们、删除与告警关联的触发器或完全删除监控器。如果触发条件不再满足，告警也可以从活动状态移出。例如，如果索引有 4,000 个文档，触发条件是 `numOfDocs > 5000`，当向索引添加 3,000 个文档时会生成活动告警。如果随后从索引中删除添加的 3,000 个文档，告警会更改为已完成状态，因为条件不再触发。
已确认 | 告警已被确认，但根本原因尚未修复。
已完成 | 告警不再进行中。当相应触发器评估为 `false` 后，告警进入此状态。
错误 | 执行触发器时发生错误——通常是由于错误的触发器或目的地导致的。
已删除 | 在告警进行中时，与此告警关联的监控器或触发器被删除。

## 创建告警监控器

你可以按照以下基本步骤创建告警监控器：

1. 在 **OpenSearch 插件** 主菜单中，选择 **告警**。
1. 选择 **创建监控器**。有关监控器类型的更多信息，请参阅[监控器]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)。
1. 输入 **监控器详情**，包括监控器类型、方法和计划。
1. 从下拉列表中选择数据源。
1. 在查询部分定义指标。
1. 添加触发器。有关触发器的更多信息，请参阅[触发器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/)。
1. 添加操作。有关操作的更多信息，请参阅[操作]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/actions/)。
1. 选择 **创建**。

在各自的文档中了解有关创建特定监控器类型的更多信息。
