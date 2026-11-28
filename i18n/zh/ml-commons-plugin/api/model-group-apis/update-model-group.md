---
layout: default
title: 更新模型组
parent: 模型组 API
grand_parent: ML Commons API
nav_order: 20
---

# 更新模型组

要更新模型组，请向 `model_groups` 端点发送 `PUT` 请求，并提供要更新的模型组的 ID。

更新模型组时，以下限制适用：

- 模型所有者或管理员用户可以更新所有字段。与模型组共享一个或多个后端角色的任何用户只能更新 `name` 和 `description` 字段。
- 将 `access_mode` 更新为 `restricted` 时，你必须指定 `backend_roles` 或 `add_all_backend_roles`，但不能同时指定两者。
- 更新 `name` 时，请确保名称在集群中全局唯一。

有关更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 路径和 HTTP 方法

```json
PUT /_plugins/_ml/model_groups/<model_group_id>
```

## 请求字段

有关请求字段描述，请参阅[请求字段](#request-fields)。

#### 示例请求

```json
PUT /_plugins/_ml/model_groups/<model_group_id>
{
    "name": "model_group_test",
    "description": "This is the updated description",
    "add_all_backend_roles": true
}
```
{% include copy-curl.html %}

## 在禁用模型访问控制的集群中更新模型组

如果你的集群禁用了模型访问控制（未满足[先决条件](ml-commons-plugin/model-access-control/#model-access-control-prerequisites)之一），你只能更新模型组的 `name` 和 `description`，但不能更新任何访问参数（`model_access_name`、`backend_roles` 或 `add_backend_roles`）。
