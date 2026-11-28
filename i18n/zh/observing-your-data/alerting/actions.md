---
layout: default
title: 操作
nav_order: 50
grand_parent: 告警
parent: 监控器
---

# 操作

操作在触发条件满足时发送通知。请参阅[通知]({{site.url}}{{site.baseurl}}/notifications-plugin/index/)了解如何创建通知。如果你不想接收通知，请不要向触发器添加操作。

## 添加操作

要添加操作：

1. 在 **触发器** 面板中，选择 **添加操作**。
1. 在 **通知** 部分输入操作详情，包括操作名称、通知渠道和通知消息正文。

    你可以使用 [Mustache 模板](https://mustache.github.io/mustache.5.html) 向消息添加变量。你可以访问 `ctx.action.name`（当前操作的名称）以及所有[操作变量](#操作变量)。

    如果你的通知渠道是期望特定数据格式的自定义 webhook，请直接在消息正文中包含 JSON（或 XML）：

    ```json
    {% raw %}{ "text": "监控器 {{ctx.monitor.name}} 刚刚进入告警状态。请调查该问题。- 触发器：{{ctx.trigger.name}} - 严重性：{{ctx.trigger.severity}} - 周期开始：{{ctx.periodStart}} - 周期结束：{{ctx.periodEnd}}" }{% endraw %}
    ```

    在前面的示例中，消息内容必须符合[自定义 webhook]({{site.url}}{{site.baseurl}}/notifications-plugin/index/) 中的 `Content-Type` 头。

1. 如果你使用桶级监控器，请选择监控器是应该为每次执行还是为每个告警执行操作。
1. （可选）使用操作节流来限制你在给定时间范围内收到的通知数量。

    例如，如果监控器每分钟检查一次触发条件，你可能每分钟收到一个通知。如果你将操作节流设置为 60 分钟，你每小时收到的通知不超过一个，即使触发条件在该小时内被满足数十次。

1. 选择 **创建**。

操作发送消息后，该消息的内容就已经脱离了[安全分析]({{site.url}}{{site.baseurl}}/security-analytics/index/)插件的管辖范围。保护对消息的访问（例如，对 Slack 频道的访问）是你的责任。

#### 示例消息

```mustache
{% raw %}监控器 {{ctx.monitor.name}} 刚刚进入告警状态。请调查该问题。
- 触发器：{{ctx.trigger.name}}
- 严重性：{{ctx.trigger.severity}}
- 周期开始：{{ctx.periodStart}}
- 周期结束：{{ctx.periodEnd}}{% endraw %}
```

要在消息中使用 `ctx.results` 变量，请使用 `{% raw %}{{ctx.results.0}}{% endraw %}` 而不是 `{% raw %}{{ctx.results[0]}}{% endraw %}`。这种差异是由于 Mustache 处理括号表示法的方式。
{: .note }

#### 操作变量

变量 | 数据类型 | 描述
:--- | :--- | : ---
`ctx.trigger.actions.id` | 字符串 | 操作 ID。
`ctx.trigger.actions.name` | 字符串 | 操作名称。
`ctx.trigger.actions.message_template.source` | 字符串 | 在告警中发送的消息。
`ctx.trigger.actions.message_template.lang` | 字符串 | 用于定义消息的脚本语言。必须是 Mustache。
`ctx.trigger.actions.throttle_enabled` | 布尔值 | 是否为此触发器启用节流。有关节流的更多信息，请参阅[添加操作](#添加操作)。
`ctx.trigger.actions.subject_template.source` | 字符串 | 告警中消息的主题。
`ctx.trigger.actions.subject_template.lang` | 字符串 | 用于定义主题的脚本语言。必须是 Mustache。
