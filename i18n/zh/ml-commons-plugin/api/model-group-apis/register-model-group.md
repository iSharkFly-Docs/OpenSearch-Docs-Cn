---
layout: default
title: 注册模型组
parent: 模型组 API
grand_parent: ML Commons API
nav_order: 10
---

# 注册模型组

要注册模型组，请向 `_register` 端点发送 `POST` 请求。你可以在 `public`（公开）、`private`（私有）或 `restricted`（受限）访问模式下注册模型组。

集群中的每个模型组名称必须全局唯一。
{: .important}

有关更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/model_groups/_register
```

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 描述 
:--- | :--- | :---
`name` | 字符串 | 模型组名称。必需。
`description` | 字符串 | 模型组描述。可选。
`access_mode` | 字符串 | 此模型的访问模式。有效值为 `public`、`private` 和 `restricted`。当此参数设置为 `restricted` 时，你必须指定 `backend_roles` 或 `add_all_backend_roles`，但不能同时指定两者。可选。如果你未指定任何安全参数（`access_mode`、`backend_roles` 和 `add_all_backend_roles`），默认 `access_mode` 为 `private`。
`backend_roles` | 数组 | 要添加到模型的模型所有者的后端角色列表。仅当 `access_mode` 为 `restricted` 时才能指定。不能与 `add_all_backend_roles` 同时指定。可选。
`add_all_backend_roles` | 布尔值 | 如果为 `true`，则将模型所有者的所有后端角色添加到模型组。默认值为 `false`。不能与 `backend_roles` 同时指定。管理员用户不能将此参数设置为 `true`。可选。

#### 示例请求

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "test_model_group_public",
    "description": "This is a public model group",
    "access_mode": "public"
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
    "model_group_id": "GDNmQ4gBYW0Qyy5ZcBcg",
    "status": "CREATED"
}
```

## 响应字段

下表列出了可用的响应字段。

字段 | 数据类型 | 描述 
:--- | :--- | :---
`model_group_id` | 字符串 | 可用于访问此模型组的模型组 ID。
`status` | 字符串 | 操作状态。

## 注册公开模型组

如果你使用 `public` 访问模式注册模型组，此模型组中的任何模型都将对任何有权访问集群的用户可访问。以下请求注册一个公开模型组：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "test_model_group_public",
    "description": "This is a public model group",
    "access_mode": "public"
}
```
{% include copy-curl.html %}

## 注册受限模型组

要按后端角色限制访问，你必须使用 `restricted` 访问模式注册模型组。

注册模型组时，你必须使用以下两种方法之一（但不能同时使用）将一个或多个后端角色附加到模型：
    - 在 `backend_roles` 参数中提供后端角色列表。
    - 将 `add_all_backend_roles` 参数设置为 `true`，以将你的所有后端角色添加到模型组。此选项对管理员用户不可用。

任何与模型组共享后端角色的用户都可以访问此模型组中的任何模型。这将授予用户映射到后端角色的用户角色所包含的权限。

管理员用户可以访问所有模型组，无论其访问模式如何。
{: .note}

#### 示例请求：后端角色列表

以下请求注册一个受限模型组，只有具有 `IT` 后端角色的用户才能访问：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "model_group_test",
    "description": "This is an example description",
    "access_mode": "restricted",
    "backend_roles" : ["IT"]
}
```
{% include copy-curl.html %}

#### 示例请求：所有后端角色

以下请求注册一个受限模型组，将用户的所有后端角色添加到模型组：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "model_group_test",
    "description": "This is an example description",
    "access_mode": "restricted",
    "add_all_backend_roles": "true"
}
```
{% include copy-curl.html %}

## 注册私有模型组

如果你使用 `private` 访问模式注册模型组，此模型组中的任何模型都只能由你和管理员用户访问。以下请求注册一个私有模型组：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "model_group_test",
    "description": "This is an example description",
    "access_mode": "private"
}
```
{% include copy-curl.html %}

如果你不指定 `access_mode`、`backend_roles` 或 `add_all_backend_roles` 中的任何一个，模型将具有 `private` 访问模式：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "model_group_test",
    "description": "This is an example description"
}
```
{% include copy-curl.html %}

## 在禁用模型访问控制的集群中注册模型组

如果你的集群禁用了模型访问控制（未满足[先决条件](ml-commons-plugin/model-access-control/#model-access-control-prerequisites)之一），你可以使用 `name` 和 `description` 注册模型组，但不能指定任何访问参数（`model_access_name`、`backend_roles` 或 `add_backend_roles`）。默认情况下，在此类集群中，所有模型组都是公开的。
