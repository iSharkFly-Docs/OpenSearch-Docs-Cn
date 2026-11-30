---
layout: default
title: 保存对象的访问控制列表
parent: 保存的对象
grand_parent: Dashboards 管理
nav_order: 20
---

# 保存对象的访问控制列表
2.18 版本引入
{: .label .label-purple }

您可以使用访问控制列表 (ACL) 管理保存对象的权限，提供授权 (AuthZ) 功能，而无需后端插件集成。

## 了解 ACL 类型

ACL 在两个级别应用:

1. **工作区 ACL:** 工作区对象从其父工作区继承权限。有关更多信息，请参阅[工作区 ACL]({{site.url}}{{site.baseurl}}/dashboards/workspace/workspace-acl/)。
2. **对象 ACL:** 每个单独的对象可以有自己的 ACL 策略。对这些对象的所有操作都必须通过 ACL 策略验证。

## 启用 ACL 功能

在定义任何访问控制之前，必须先启用 ACL 功能。通过以下方式启用:

1. 打开您的 `opensearch_dashboards.yml` 文件。
2. 使用 `savedObjects.permission.enabled: true` 启用权限。

## 定义 ACL 权限

使用以下模式定义 ACL 权限: 

```json
{
  "permissions": {
    "<permission_type_1>": {
        "users": ["<principal_1>", "<principal_2>"],
        "groups": ["<principal_3>", "<principal_4>"]
    }
  } 
}
```
{% include copy-curl.html %}

### 向已认证用户授予权限

通配符 (`*`) 向所有已认证用户授予权限。在以下示例中，ACL 向 `finance_manager` 组授予工作区管理权限，向 `finance_analyst` 组授予仪表板创建权限:

```json
{
  "permissions": {
    "write": {
        "groups": ["finance_manager"]
    },
    "library_write": {
        "groups": ["finance_analyst"]
    }
  } 
}
```
{% include copy-curl.html %}

### 配置混合级别权限

要允许一个用户(例如 `user-1`)修改对象，同时为其他用户提供只读访问权限，您可以按如下方式配置 ACL 策略:

```json
{
  "permissions": {
    "read": {
        "users": ["*"]
    },
    "write": {
        "users": ["user-1"]
    },
  }
}
```
{% include copy-curl.html %}
