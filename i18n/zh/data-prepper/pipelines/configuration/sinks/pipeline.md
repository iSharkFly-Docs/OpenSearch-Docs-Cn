---
layout: default
title: pipeline 
parent: Sinks
grand_parent: 管道
nav_order: 55
---

# pipeline

使用 `pipeline` sink 写入到另一个管道。

## 配置选项

`pipeline` sink 支持以下配置选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
name | 是 | 字符串 | 要写入的管道的名称。

## 用法

以下示例配置一个写入名为 `movies` 的管道的 `pipeline` sink：

```
sample-pipeline:
  sink:
    - pipeline:
        name: movies
```
