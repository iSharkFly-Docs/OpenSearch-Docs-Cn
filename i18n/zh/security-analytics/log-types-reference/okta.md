---
layout: default
title: Okta
parent: 支持的日志类型
nav_order: 80
---

# Okta 日志类型

`okta` 日志类型记录从一系列操作生成的 Okta 事件，例如下载导出文件、请求应用程序访问或撤销权限。

以下代码片段包含此日志类型的所有 `raw_field` 和 `ecs` 映射：

```json
  "mappings": [
    {
      "raw_field":"eventtype",
      "ecs":"okta.event_type"
    },
    {
      "raw_field":"displaymessage",
      "ecs":"okta.display_message"
    }
  ]
```