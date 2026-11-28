---
layout: default
title: 删除记忆
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 30
---

# 删除记忆
**2.12 版本引入**
{: .label .label-purple }

使用此 API 根据 `memory_id` 删除记忆。

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/memory/<memory_id>
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`memory_id` | 字符串 | 要删除的记忆的 ID。

#### 请求示例

```json
DELETE /_plugins/_ml/memory/MzcIJX8BA7mbufL6DOwl
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "success": true
}
```
