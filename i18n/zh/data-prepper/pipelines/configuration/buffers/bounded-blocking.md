---
layout: default
title: Bounded blocking
parent: Buffers
grand_parent: 管道
nav_order: 50
---

# Bounded blocking

## 概述

`Bounded blocking` 是默认的 buffer，基于内存。下表描述了 `Bounded blocking` 参数。

| 选项 | 是否必需 | 类型 | 描述 |
| --- | --- | --- | --- |
| buffer_size | 否 | 整数 | buffer 接受的最大记录数。默认值为 `12800`。 |
| batch_size | 否 | 整数 | 每次读取后 buffer 排出的最大记录数。默认值为 `200`。 |

<!--- ## 配置

将在此部分添加内容。

## 指标

将在此部分添加内容。 --->
