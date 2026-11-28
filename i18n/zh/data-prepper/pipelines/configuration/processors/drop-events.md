---
layout: default
title: drop_events
parent: 处理器
grand_parent: 管道
nav_order: 53
---

# drop_events


`drop_events` 处理器丢弃传入的所有事件。下表描述了何时丢弃事件以及如何处理丢弃事件的异常。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
drop_when | 是 | 字符串 | 接受遵循 [Data Prepper 表达式语法]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/expression-syntax/) 的 Data Prepper 表达式字符串。配置 `drop_events` 为 `drop_when: true` 会丢弃所有接收到的事件。
handle_failed_events | 否 | 枚举 | 指定在评估事件时发生异常时如何处理异常。默认值为 `drop`，它丢弃事件使其不发送到 OpenSearch。可用选项有 `drop`、`drop_silently`、`skip` 和 `skip_silently`。有关更多信息，请参阅 [handle_failed_events](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/drop-events-processor#handle_failed_events)。

<!---## Configuration

Content will be added to this section.--->
