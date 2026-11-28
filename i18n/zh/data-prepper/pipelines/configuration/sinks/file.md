---
layout: default
title: file
parent: Sinks
grand_parent: 管道
nav_order: 45
---

# file

使用 `file` sink 创建平面文件输出，通常是 `.log` 文件。

## 配置选项

下表描述了可以为 `file` sink 配置的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
path | 是 | 字符串 | 输出文件的路径（例如 `logs/my-transformed-log.log`）。

## 用法

以下示例展示了 `file` sink 的基本用法：

```
sample-pipeline:
  sink:
    - file:
        path: path/to/output-file
```
