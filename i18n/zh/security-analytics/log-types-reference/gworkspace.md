---
layout: default
title: Google Workspace
parent: 支持的日志类型
nav_order: 45
---

# Google Workspace 日志类型

`gworkspace` 日志类型监控 Google Workspace 日志条目，例如以下内容：

- 管理员操作
- 组和组成员资格操作
- 与登录相关的事件

以下代码片段包含此日志类型的所有 `raw_field` 和 `ecs` 映射：

```json
  "mappings": [
    {
      "raw_field":"eventSource",
      "ecs":"google_workspace.admin.service.name"
    },
    {
      "raw_field":"eventName",
      "ecs":"google_workspace.event.name"
    },
    {
      "raw_field":"new_value",
      "ecs":"google_workspace.admin.new_value"
    }
  ]
```