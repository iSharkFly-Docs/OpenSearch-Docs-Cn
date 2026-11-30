---
layout: default
title: GitHub
parent: 支持的日志类型
nav_order: 40
---

# GitHub 日志类型

`github` 日志类型监控由 [GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions) 创建的工作流。

以下代码片段包含此日志类型的所有 `raw_field` 和 `ecs` 映射：

```json
  "mappings": [
    {
      "raw_field":"action",
      "ecs":"github.action"
    }
  ]
```