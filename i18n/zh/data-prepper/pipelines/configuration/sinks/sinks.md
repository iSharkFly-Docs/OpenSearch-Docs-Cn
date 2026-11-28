---
layout: default
title: Sinks
parent: 管道
has_children: true
nav_order: 30
---

# Sinks

Sinks 定义 Data Prepper 将数据写入的位置。

## 所有 sink 类型的通用选项

下表描述了可用于配置 `sinks` sink 的选项。

选项 | 是否必需 | 类型        | 描述
:--- | :--- |:------------| :---
routes | 否 | 字符串列表 | 此 sink 适用的路由列表。如果未提供，此 sink 接收所有事件。有关更多信息，请参阅[条件路由]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/pipelines#conditional-routing)。
tags_target_key | 否 | 字符串   | 指定时，在提供的键的输出中包含事件标签。
include_keys | 否 | 字符串列表 | 指定时，在发送到 sink 的数据中提供此列表中的键。某些编解码器和 sink 不允许使用此字段。
exclude_keys | 否 | 字符串列表 | 指定时，从发送到 sink 的数据中排除给定的键。某些编解码器和 sink 不允许使用此字段。
