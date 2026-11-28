---
layout: default
title: 删除控制器
parent: 控制器 API
grand_parent: ML Commons API
nav_order: 50
---

# 删除控制器
**2.12 版本引入**
{: .label .label-purple }

使用此 API 根据 `model_id` 删除模型的控制器。

## 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/controllers/<model_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `model_id` | 字符串 | 要删除控制器的模型的模型 ID。 |

#### 请求示例

```json
DELETE /_plugins/_ml/controllers/MzcIJX8BA7mbufL6DOwl
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "_index" : ".plugins-ml-controller",
  "_id" : "MzcIJX8BA7mbufL6DOwl",
  "_version" : 2,
  "result" : "deleted",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 27,
  "_primary_term" : 18
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/controllers/delete`。