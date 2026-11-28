---
layout: default
title: 索引管理安全性
nav_order: 40
redirect_from:
  - /im-plugin/security/
---

# 索引管理安全性

如果使用安全插件，你可以通过角色和权限管理谁可以执行索引管理操作。本文档描述了索引管理相关的权限。

---

#### 目录
1. TOC
{:toc}


---

## 索引管理权限

下表列出了索引管理中可用的权限。

权限 | 描述
:--- | :---
`indices:admin/create` | 创建索引。
`indices:admin/delete` | 删除索引。
`indices:admin/get` | 获取索引设置和映射。
`indices:admin/exists` | 检查索引是否存在。
`indices:admin/close` | 关闭索引。
`indices:admin/open` | 打开索引。
`indices:admin/refresh` | 刷新索引。
`indices:admin/flush` | 刷新索引。
`indices:admin/forcemerge` | 强制合并索引。
`indices:admin/shrink` | 收缩索引。
`indices:admin/split` | 拆分索引。
`indices:admin/clone` | 克隆索引。
`indices:admin/resize` | 调整索引大小。
`indices:admin/mapping/put` | 更新映射。
`indices:admin/settings/update` | 更新设置。
`indices:admin/aliases` | 管理别名。
`indices:admin/rollover` | 滚动索引。
`indices:admin/data_stream/create` | 创建数据流。
`indices:admin/data_stream/delete` | 删除数据流。
`indices:admin/data_stream/get` | 获取数据流。

## ISM 权限

下表列出了索引状态管理 (ISM) 相关的权限。

权限 | 描述
:--- | :---
`cluster:admin/opendistro/ism/policy/write` | 创建、更新和删除 ISM 策略。
`cluster:admin/opendistro/ism/policy/get` | 获取 ISM 策略。
`cluster:admin/opendistro/ism/policy/search` | 搜索 ISM 策略。
`cluster:admin/opendistro/ism/managedindex/add` | 将策略添加到索引。
`cluster:admin/opendistro/ism/managedindex/change` | 更改索引的策略。
`cluster:admin/opendistro/ism/managedindex/remove` | 从索引移除策略。
`cluster:admin/opendistro/ism/managedindex/explain` | 获取托管索引的解释。
`cluster:admin/opendistro/ism/managedindex/retry` | 重试失败的托管索引。

## 索引滚动权限

下表列出了索引滚动相关的权限。

权限 | 描述
:--- | :---
`cluster:admin/opendistro/rollup/index` | 创建和更新滚动作业。
`cluster:admin/opendistro/rollup/get` | 获取滚动作业。
`cluster:admin/opendistro/rollup/search` | 搜索滚动作业。
`cluster:admin/opendistro/rollup/delete` | 删除滚动作业。
`cluster:admin/opendistro/rollup/start` | 启动滚动作业。
`cluster:admin/opendistro/rollup/stop` | 停止滚动作业。
`cluster:admin/opendistro/rollup/explain` | 获取滚动作业的解释。

## 索引转换权限

下表列出了索引转换相关的权限。

权限 | 描述
:--- | :---
`cluster:admin/opendistro/transform/index` | 创建和更新转换作业。
`cluster:admin/opendistro/transform/get` | 获取转换作业。
`cluster:admin/opendistro/transform/search` | 搜索转换作业。
`cluster:admin/opendistro/transform/delete` | 删除转换作业。
`cluster:admin/opendistro/transform/start` | 启动转换作业。
`cluster:admin/opendistro/transform/stop` | 停止转换作业。
`cluster:admin/opendistro/transform/explain` | 获取转换作业的解释。
`cluster:admin/opendistro/transform/preview` | 预览转换作业。

## 创建索引管理角色

以下示例创建一个具有完整 ISM 权限的角色：

```json
PUT _plugins/_security/api/roles/ism_admin
{
  "cluster_permissions": [
    "cluster:admin/opendistro/ism/*"
  ],
  "index_permissions": [
    {
      "index_patterns": ["*"],
      "allowed_actions": [
        "indices:admin/*"
      ]
    }
  ]
}
```
{% include copy-curl.html %}

以下示例创建一个具有只读 ISM 权限的角色：

```json
PUT _plugins/_security/api/roles/ism_read_only
{
  "cluster_permissions": [
    "cluster:admin/opendistro/ism/policy/get",
    "cluster:admin/opendistro/ism/policy/search",
    "cluster:admin/opendistro/ism/managedindex/explain"
  ],
  "index_permissions": [
    {
      "index_patterns": ["*"],
      "allowed_actions": [
        "indices:admin/get",
        "indices:admin/exists"
      ]
    }
  ]
}
```
{% include copy-curl.html %}

## 将角色映射到用户

创建角色后，你可以将其映射到用户或后端角色：

```json
PUT _plugins/_security/api/rolesmapping/ism_admin
{
  "users": ["ism_admin_user"],
  "backend_roles": ["ism_admin_group"]
}
```
{% include copy-curl.html %}

有关安全设置的更多信息，请参阅[安全]({{site.url}}{{site.baseurl}}/security/index/)文档。
