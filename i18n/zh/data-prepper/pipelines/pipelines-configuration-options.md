---
layout: default
title: 管道选项
parent: 管道
nav_order: 11
---

# 管道选项

本页提供有关 Data Prepper 中管道配置选项的信息。

## 通用管道选项

选项 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
workers | 否 | Integer | 本质上是应用程序线程的数量。作为用例的起点，尝试将此值设置为机器上 CPU 核心的数量。默认为 1。
delay | 否 | Integer | worker 在 buffer 读取尝试之间等待的时间量（以毫秒为单位）。默认为 `3000`。
