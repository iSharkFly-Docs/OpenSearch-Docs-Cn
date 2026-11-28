---
layout: default
title: API
parent: 访问控制
nav_order: 120
redirect_from: 
 - /security-plugin/access-control/api/
---

# API

Security 插件 REST API 允许你以编程方式创建和管理用户、角色、角色映射、操作组和租户。

---

#### 目录
1. TOC
{:toc}


---

## API 的访问控制

与 OpenSearch 权限一样，你可以使用角色控制对 Security 插件 REST API 的访问。在 `opensearch.yml` 中指定角色：

```yml
plugins.security.restapi.roles_enabled: ["<role>", ...]
```
{% include copy.html %}

如果你正在使用需要超级管理员访问权限的 `Distinguished names` 或 `Certificates` 管理 API，请在 `opensearch.yml` 文件中启用 REST API 管理员配置，如以下示例所示：

```yml
plugins.security.restapi.admin.enabled: true
```
{% include copy.html %}

这些角色现在可以访问所有 API。要阻止对某些 API 的访问：

```yml
plugins.security.restapi.endpoints_disabled.<role>.<endpoint>: ["<method>", ...]
```
{% include copy.html %}

角色还允许你控制对特定 REST API 的访问。你可以向角色添加单个或多个集群权限，并在用户映射到该角色时授予其访问关联 API 的权限。以下集群权限列表包含与 Security REST API 对应的端点：

| **权限**                       | **授予的 API**                     | **描述**                                                                                                                                           |
|:-------------------------------|:-----------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------|
| restapi:admin/actiongroups     | `/actiongroup` 和 `/actiongroups`  | 获取、删除、创建和修补操作组的权限（包括批量更新）。                                                                                                |
| restapi:admin/allowlist        | `/allowlist`                       | 将任何端点和 HTTP 请求添加到允许的端点和请求列表的权限。                                                                                            |
| restapi:admin/internalusers    | `/internaluser` 和 `/user`         | 添加、检索、修改和删除集群中任何用户的权限。                                                                                                        |
| restapi:admin/nodesdn          | `/nodesdn`                         | 添加、检索、更新或删除允许列表中任何可分辨名称的权限，并启用集群和/或节点之间的通信。                                                               |
| restapi:admin/roles            | `/roles`                           | 添加、检索、修改和删除集群中任何角色的权限。                                                                                                        |
| restapi:admin/rolesmapping     | `/rolesmapping`                    | 添加、检索、修改和删除任何角色映射的权限。                                                                                                          |
| restapi:admin/ssl/certs/info   | `/ssl/certs/info`                  | 查看当前传输层和 HTTP 证书的权限。                                                                                                                  |
| restapi:admin/ssl/certs/reload | `/ssl/certs/reload`                | 查看和重新加载传输层和 HTTP 证书的权限。                                                                                                            |
| restapi:admin/tenants          | `/tenants`                         | 获取、删除、创建和修补租户的权限。                                                                                                                  |



`endpoint` 的可能值为：

- ACTIONGROUPS
- ROLES
- ROLESMAPPING
- INTERNALUSERS
- CONFIG
- CACHE
- SYSTEMINFO
- NODESDN
- SSL

`method` 的可能值为：

- GET
- PUT
- POST
- DELETE
- PATCH

例如，以下配置授予三个角色访问 REST API 的权限，但阻止 `test-role` 对 `_plugins/_security/api/roles` 或 `_plugins/_security/api/internalusers` 发出 PUT、POST、DELETE 或 PATCH 请求：

```yml
plugins.security.restapi.roles_enabled: ["all_access", "security_rest_api_access", "test-role"]
plugins.security.restapi.endpoints_disabled.test-role.ROLES: ["PUT", "POST", "DELETE", "PATCH"]
plugins.security.restapi.endpoints_disabled.test-role.INTERNALUSERS: ["PUT", "POST", "DELETE", "PATCH"]
```
{% include copy.html %}

要对[配置 API](#配置) 使用 PUT 和 PATCH 方法，请将以下行添加到 `opensearch.yml`：

```yml
plugins.security.unsupported.restapi.allow_securityconfig_modification: true
```
{% include copy.html %}


## 保留和隐藏资源

你可以将用户、角色、角色映射和操作组标记为保留。将此标志设置为 true 的资源无法使用 REST API 或 OpenSearch Dashboards 进行更改。

要将资源标记为保留，请添加以下标志：

```yml
kibana_user:
  reserved: true
```
{% include copy.html %}

同样，你可以将用户、角色、角色映射和操作组标记为隐藏。将此标志设置为 true 的资源不会被 REST API 返回，也不会在 OpenSearch Dashboards 中可见：

```yml
kibana_user:
  hidden: true
```
{% include copy.html %}

隐藏资源会自动被保留。

要添加或删除这些标志，请修改 `config/opensearch-security/internal_users.yml` 并运行 `plugins/opensearch-security/tools/securityadmin.sh`。


---

## 账户

### 获取账户详情
1.0 版本引入
{: .label .label-purple }

返回当前用户的账户详情。例如，如果你以 `admin` 用户身份签署请求，响应将包含该用户的详情。


#### 请求

```json
GET _plugins/_security/api/account
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "user_name": "admin",
  "is_reserved": true,
  "is_hidden": false,
  "is_internal_user": true,
  "user_requested_tenant": null,
  "backend_roles": [
    "admin"
  ],
  "custom_attribute_names": [],
  "tenants": {
    "global_tenant": true,
    "admin_tenant": true,
    "admin": true
  },
  "roles": [
    "all_access",
    "own_index"
  ]
}
```


### 更改密码
1.0 版本引入
{: .label .label-purple }

更改当前用户的密码。

#### 路径和 HTTP 方法

```json
PUT _plugins/_security/api/account
```
{% include copy-curl.html %}

#### 请求字段

| 字段             | 数据类型   | 描述                   | 必需    |
|:-----------------|:-----------|:-----------------------|:--------|
| current_password | String     | 当前密码。             | 是      |
| password         | String     | 要设置的新密码。       | 是      |

##### 示例请求

```json
PUT _plugins/_security/api/account
{
    "current_password": "old-password",
    "password": "new-password"
}
```
{% include copy-curl.html %}


##### 示例响应

```json
{
  "status": "OK",
  "message": "'test-user' updated."
}
```

#### 响应字段

| 字段     | 数据类型   | 描述                 |
|:---------|:-----------|:---------------------|
| status   | String     | 操作的状态。         |
| message  | String     | 描述性消息。         |


---

## 操作组

### 获取操作组
1.0 版本引入
{: .label .label-purple }

检索一个操作组。

```json
GET _plugins/_security/api/actiongroups/<action-group>
```
{% include copy-curl.html %}

#### 请求

```json
GET _plugins/_security/api/actiongroups/custom_action_group
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "custom_action_group": {
    "reserved": false,
    "hidden": false,
    "allowed_actions": [
      "kibana_all_read",
      "indices:admin/aliases/get",
      "indices:admin/aliases/exists"
    ],
    "description": "My custom action group",
    "static": false
  }
}
```


### 获取操作组列表
1.0 版本引入
{: .label .label-purple }

检索所有操作组。


#### 请求

```json
GET _plugins/_security/api/actiongroups/
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "read": {
    "reserved": true,
    "hidden": false,
    "allowed_actions": [
      "indices:data/read*",
      "indices:admin/mappings/fields/get*",
      "indices:admin/resolve/index"
    ],
    "type": "index",
    "description": "Allow all read operations",
    "static": true
  },
  "cluster_all": {
    "reserved": true,
    "hidden": false,
    "allowed_actions": [
      "cluster:*"
    ],
    "type": "cluster",
    "description": "Allow everything on cluster level",
    "static": true
  },
  ...
}
```


### 删除操作组
1.0 版本引入
{: .label .label-purple }

#### 请求

```json
DELETE _plugins/_security/api/actiongroups/<action-group>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"actiongroup SEARCH deleted."
}
```


### 创建操作组
1.0 版本引入
{: .label .label-purple }

创建或替换指定的操作组。

#### 请求

```json
PUT _plugins/_security/api/actiongroups/<action-group>
{
  "allowed_actions": [
    "indices:data/write/index*",
    "indices:data/write/update*",
    "indices:admin/mapping/put",
    "indices:data/write/bulk*",
    "read",
    "write"
  ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "CREATED",
  "message": "'my-action-group' created."
}
```


### 修补操作组
1.0 版本引入
{: .label .label-purple }

更新操作组的单个属性。

#### 请求

```json
PATCH _plugins/_security/api/actiongroups/<action-group>
[
  {
    "op": "replace", "path": "/allowed_actions", "value": ["indices:admin/create", "indices:admin/mapping/put"]
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"actiongroup SEARCH deleted."
}
```


### 批量修补操作组
1.0 版本引入
{: .label .label-purple }

在单次调用中创建、更新或删除多个操作组。

#### 请求

```json
PATCH _plugins/_security/api/actiongroups
[
  {
    "op": "add", "path": "/CREATE_INDEX", "value": { "allowed_actions": ["indices:admin/create", "indices:admin/mapping/put"] }
  },
  {
    "op": "remove", "path": "/CRUD"
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"actiongroup SEARCH deleted."
}
```


---

## 用户

这些调用允许你创建、更新和删除内部用户。如果你使用外部身份验证后端，你可能不需要担心内部用户。


### 获取用户
1.0 版本引入
{: .label .label-purple }

#### 请求

```json
GET _plugins/_security/api/internalusers/<username>
```
{% include copy-curl.html %}


#### 示例响应

```json
{
  "kirk": {
    "hash": "",
    "roles": [ "captains", "starfleet" ],
    "attributes": {
       "attribute1": "value1",
       "attribute2": "value2",
    }
  }
}
```


### 获取用户列表
1.0 版本引入
{: .label .label-purple }

#### 请求

```json
GET _plugins/_security/api/internalusers/
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "kirk": {
    "hash": "",
    "roles": [ "captains", "starfleet" ],
    "attributes": {
       "attribute1": "value1",
       "attribute2": "value2",
    }
  }
}
```


### 删除用户
1.0 版本引入
{: .label .label-purple }

#### 请求

```json
DELETE _plugins/_security/api/internalusers/<username>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"user kirk deleted."
}
```


### 创建用户
1.0 版本引入
{: .label .label-purple }

创建或替换指定的用户。你必须指定 `password`（明文）或 `hash`（哈希后的用户密码）。如果你指定 `password`，Security 插件会在存储之前自动对密码进行哈希处理。

请注意，你在 `opendistro_security_roles` 数组中提供的任何角色必须已经存在，Security 插件才能将用户映射到该角色。要查看预定义角色，请参阅[预定义角色列表]({{site.url}}{{site.baseurl}}/security/access-control/users-roles#predefined-roles)。有关如何创建角色的说明，请参阅[创建角色](#创建角色)。

#### 请求

```json
PUT _plugins/_security/api/internalusers/<username>
{
  "password": "kirkpass",
  "opendistro_security_roles": ["maintenance_staff", "database_manager"],
  "backend_roles": ["role 1", "role 2"],
  "attributes": {
    "attribute1": "value1",
    "attribute2": "value2"
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"CREATED",
  "message":"User kirk created"
}
```


### 修补用户
1.0 版本引入
{: .label .label-purple }

更新内部用户的单个属性。

#### 请求

```json
PATCH _plugins/_security/api/internalusers/<username>
[
  {
    "op": "replace", "path": "/backend_roles", "value": ["klingons"]
  },
  {
    "op": "replace", "path": "/opendistro_security_roles", "value": ["ship_manager"]
  },
  {
    "op": "replace", "path": "/attributes", "value": { "newattribute": "newvalue" }
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'kirk' updated."
}
```

### 批量修补用户
1.0 版本引入
{: .label .label-purple }

在单次调用中创建、更新或删除多个内部用户。

#### 请求

```json
PATCH _plugins/_security/api/internalusers
[
  {
    "op": "add", "path": "/spock", "value": { "password": "testpassword1", "backend_roles": ["testrole1"] }
  },
  {
    "op": "add", "path": "/worf", "value": { "password": "testpassword2", "backend_roles": ["testrole2"] }
  },
  {
    "op": "remove", "path": "/riker"
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```


---

## 角色


### 获取角色
1.0 版本引入
{: .label .label-purple }

检索一个角色。

#### 请求

```json
GET _plugins/_security/api/roles/<role>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "test-role": {
    "reserved": false,
    "hidden": false,
    "cluster_permissions": [
      "cluster_composite_ops",
      "indices_monitor"
    ],
    "index_permissions": [{
      "index_patterns": [
        "movies*"
      ],
      "dls": "",
      "fls": [],
      "masked_fields": [],
      "allowed_actions": [
        "read"
      ]
    }],
    "tenant_permissions": [{
      "tenant_patterns": [
        "human_resources"
      ],
      "allowed_actions": [
        "kibana_all_read"
      ]
    }],
    "static": false
  }
}
```


### 获取角色列表
1.0 版本引入
{: .label .label-purple }

检索所有角色。

#### 请求

```json
GET _plugins/_security/api/roles/
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "manage_snapshots": {
    "reserved": true,
    "hidden": false,
    "description": "Provide the minimum permissions for managing snapshots",
    "cluster_permissions": [
      "manage_snapshots"
    ],
    "index_permissions": [{
      "index_patterns": [
        "*"
      ],
      "fls": [],
      "masked_fields": [],
      "allowed_actions": [
        "indices:data/write/index",
        "indices:admin/create"
      ]
    }],
    "tenant_permissions": [],
    "static": true
  },
  ...
}
```


### 删除角色
1.0 版本引入
{: .label .label-purple }

#### 请求

```json
DELETE _plugins/_security/api/roles/<role>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"role test-role deleted."
}
```


### 创建角色
1.0 版本引入
{: .label .label-purple }

创建或替换指定的角色。

#### 请求

```json
PUT _plugins/_security/api/roles/<role>
{
  "cluster_permissions": [
    "cluster_composite_ops",
    "indices_monitor"
  ],
  "index_permissions": [{
    "index_patterns": [
      "movies*"
    ],
    "dls": "",
    "fls": [],
    "masked_fields": [],
    "allowed_actions": [
      "read"
    ]
  }],
  "tenant_permissions": [{
    "tenant_patterns": [
      "human_resources"
    ],
    "allowed_actions": [
      "kibana_all_read"
    ]
  }]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'test-role' updated."
}
```

>由于与 Unicode 特殊字符相关的词边界，当包含这些特殊字符之一时，Unicode 标准分析器无法将[文本字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/text/)值作为整体值进行索引。因此，包含特殊字符的文本字段值会被标准分析器解析为由特殊字符分隔的多个值，有效地将其两侧的不同元素进行分词。
>
>例如，由于 ```"user.id": "User-1"``` 和 ```"user.id": "User-2"``` 字段中的值包含连字符/减号，此特殊字符将阻止分析器区分 `user.id` 的两个不同用户，并将它们解释为同一个。这可能导致无意的文档过滤，并可能危及对其访问的控制。
>
>为避免这种情况，你可以使用自定义分析器或将字段映射为 `keyword`，它执行精确匹配搜索。后一个选项请参阅 [Keyword 字段类型]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/keyword/)。
>
>有关字段类型为 `text` 时应避免的字符列表，请参阅 [Word Boundaries](https://unicode.org/reports/tr29/#Word_Boundaries)。
{: .warning}


### 修补角色
1.0 版本引入
{: .label .label-purple }

更新角色的单个属性。

#### 请求

```json
PATCH _plugins/_security/api/roles/<role>
[
  {
    "op": "replace", "path": "/index_permissions/0/fls", "value": ["myfield1", "myfield2"]
  },
  {
    "op": "remove", "path": "/index_permissions/0/dls"
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'<role>' updated."
}
```


### 批量修补角色
1.0 版本引入
{: .label .label-purple }

在单次调用中创建、更新或删除多个角色。

#### 请求

```json
PATCH _plugins/_security/api/roles
[
  {
    "op": "replace", "path": "/role1/index_permissions/0/fls", "value": ["test1", "test2"]
  },
  {
    "op": "remove", "path": "/role1/index_permissions/0/dls"
  },
  {
    "op": "add", "path": "/role2/cluster_permissions", "value": ["manage_snapshots"]
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```


---

## 角色映射

### 获取角色映射
1.0 版本引入
{: .label .label-purple }

检索一个角色映射。

#### 请求

```json
GET _plugins/_security/api/rolesmapping/<role>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "role_starfleet" : {
    "backend_roles" : [ "starfleet", "captains", "defectors", "cn=ldaprole,ou=groups,dc=example,dc=com" ],
    "hosts" : [ "*.starfleetintranet.com" ],
    "users" : [ "worf" ]
  }
}
```


### 获取角色映射列表
1.0 版本引入
{: .label .label-purple }

检索所有角色映射。

#### 请求

```json
GET _plugins/_security/api/rolesmapping
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "role_starfleet" : {
    "backend_roles" : [ "starfleet", "captains", "defectors", "cn=ldaprole,ou=groups,dc=example,dc=com" ],
    "hosts" : [ "*.starfleetintranet.com" ],
    "users" : [ "worf" ]
  }
}
```


### 删除角色映射
1.0 版本引入
{: .label .label-purple }

删除指定的角色映射。

#### 请求

```json
DELETE _plugins/_security/api/rolesmapping/<role>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'my-role' deleted."
}
```


### 创建角色映射
1.0 版本引入
{: .label .label-purple }

创建或替换指定的角色映射。

#### 请求

```json
PUT _plugins/_security/api/rolesmapping/<role>
{
  "backend_roles" : [ "starfleet", "captains", "defectors", "cn=ldaprole,ou=groups,dc=example,dc=com" ],
  "hosts" : [ "*.starfleetintranet.com" ],
  "users" : [ "worf" ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "CREATED",
  "message": "'my-role' created."
}
```


### 修补角色映射
1.0 版本引入
{: .label .label-purple }

更新角色映射的单个属性。

#### 请求

```json
PATCH _plugins/_security/api/rolesmapping/<role>
[
  {
    "op": "replace", "path": "/users", "value": ["myuser"]
  },
  {
    "op": "replace", "path": "/backend_roles", "value": ["mybackendrole"]
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'my-role' updated."
}
```


### 批量修补角色映射
1.0 版本引入
{: .label .label-purple }

在单次调用中创建或更新多个角色映射。

#### 请求

```json
PATCH _plugins/_security/api/rolesmapping
[
  {
    "op": "add", "path": "/human_resources", "value": { "users": ["user1"], "backend_roles": ["backendrole2"] }
  },
  {
    "op": "add", "path": "/finance", "value": { "users": ["user2"], "backend_roles": ["backendrole2"] }
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```


---

## 租户

### 获取租户
1.0 版本引入
{: .label .label-purple }

检索一个租户。

#### 请求

```json
GET _plugins/_security/api/tenants/<tenant>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "human_resources": {
    "reserved": false,
    "hidden": false,
    "description": "A tenant for the human resources team.",
    "static": false
  }
}
```


### 获取租户列表
1.0 版本引入
{: .label .label-purple }

检索所有租户。

#### 请求

```json
GET _plugins/_security/api/tenants/
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "global_tenant": {
    "reserved": true,
    "hidden": false,
    "description": "Global tenant",
    "static": true
  },
  "human_resources": {
    "reserved": false,
    "hidden": false,
    "description": "A tenant for the human resources team.",
    "static": false
  }
}
```


### 删除租户
1.0 版本引入
{: .label .label-purple }

删除指定的租户。

#### 请求

```json
DELETE _plugins/_security/api/tenants/<tenant>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"OK",
  "message":"tenant human_resources deleted."
}
```


### 创建租户
1.0 版本引入
{: .label .label-purple }

创建或替换指定的租户。

#### 请求

```json
PUT _plugins/_security/api/tenants/<tenant>
{
  "description": "A tenant for the human resources team."
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status":"CREATED",
  "message":"tenant human_resources created"
}
```


### 修补租户
1.0 版本引入
{: .label .label-purple }

添加、删除或修改单个租户。

#### 请求

```json
PATCH _plugins/_security/api/tenants/<tenant>
[
  {
    "op": "replace", "path": "/description", "value": "An updated description"
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```


### 批量修补租户
1.0 版本引入
{: .label .label-purple }

在单次调用中添加、删除或修改多个租户。

#### 请求

```json
PATCH _plugins/_security/api/tenants/
[
  {
    "op": "replace",
    "path": "/human_resources/description",
    "value": "An updated description"
  },
  {
    "op": "add",
    "path": "/another_tenant",
    "value": {
      "description": "Another description."
    }
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```

---


## 配置

### 获取配置
1.0 版本引入
{: .label .label-purple }

以 JSON 格式检索当前 Security 插件配置。

#### 请求

```json
GET _plugins/_security/api/securityconfig
```
{% include copy-curl.html %}


### 更新配置
1.0 版本引入
{: .label .label-purple }

使用 REST API 创建或更新现有配置。此操作可能会轻易破坏你现有的配置，因此我们建议改用 `securityadmin.sh`，它更安全得多。有关如何启用此操作，请参阅 [API 的访问控制](#api-的访问控制)。

#### 请求

```json
PUT _plugins/_security/api/securityconfig/config
{
  "dynamic": {
    "filtered_alias_mode": "warn",
    "disable_rest_auth": false,
    "disable_intertransport_auth": false,
    "respect_request_indices_options": false,
    "opensearch-dashboards": {
      "multitenancy_enabled": true,
      "server_username": "kibanaserver",
      "index": ".opensearch-dashboards"
    },
    "http": {
      "anonymous_auth_enabled": false
    },
    "authc": {
      "basic_internal_auth_domain": {
        "http_enabled": true,
        "transport_enabled": true,
        "order": 0,
        "http_authenticator": {
          "challenge": true,
          "type": "basic",
          "config": {}
        },
        "authentication_backend": {
          "type": "intern",
          "config": {}
        },
        "description": "Authenticate via HTTP Basic against internal users database"
      }
    },
    "auth_failure_listeners": {},
    "do_not_fail_on_forbidden": false,
    "multi_rolespan_enabled": true,
    "hosts_resolver_mode": "ip-only",
    "do_not_fail_on_forbidden_empty": false
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'config' updated."
}
```


### 修补配置
1.0 版本引入
{: .label .label-purple }

使用 REST API 更新现有配置。此操作可能会轻易破坏你现有的配置，因此我们建议改用 `securityadmin.sh`，它更安全得多。有关如何启用此操作，请参阅 [API 的访问控制](#api-的访问控制)。

在执行此操作之前，你必须首先将以下行添加到 `opensearch.yml`：

```yml
plugins.security.unsupported.restapi.allow_securityconfig_modification: true
```
{% include copy.html %}

#### 请求

```json
PATCH _plugins/_security/api/securityconfig
[
  {
    "op": "replace", "path": "/config/dynamic/authc/basic_internal_auth_domain/transport_enabled", "value": "true"
  }
]
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "Resource updated."
}
```

---

## 可分辨名称

这些 REST API 允许超级管理员（或具有足够权限访问此 API 的用户）添加、检索、更新或删除允许列表中的任何可分辨名称，以启用集群和/或节点之间的通信。

在使用 REST API 配置允许列表之前，你必须首先将以下行添加到 `opensearch.yml`：

```yml
plugins.security.nodes_dn_dynamic_config_enabled: true
```
{% include copy.html %}


### 获取可分辨名称

检索允许列表中的所有可分辨名称。

#### 请求

```json
GET _plugins/_security/api/nodesdn
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "cluster1": {
    "nodes_dn": [
      "CN=cluster1.example.com"
    ]
  }
}
```

要获取特定集群或节点允许列表中的可分辨名称，请在请求路径中包含集群名称。

#### 请求

```json
GET _plugins/_security/api/nodesdn/<cluster-name>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "cluster3": {
    "nodes_dn": [
      "CN=cluster3.example.com"
    ]
  }
}
```


### 更新可分辨名称

在集群或节点的允许列表中添加或更新指定的可分辨名称。

#### 请求

```json
PUT _plugins/_security/api/nodesdn/<cluster-name>
{
  "nodes_dn": [
    "CN=cluster3.example.com"
  ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "CREATED",
  "message": "'cluster3' created."
}
```

### 批量更新所有可分辨名称

对可分辨名称列表进行批量更新。

#### 路径和 HTTP 方法

```json
PATCH _plugins/_security/api/nodesdn
```
{% include copy-curl.html %}

#### 请求字段

| 字段            | 数据类型   | 描述                                                                                                              | 必需   |
|:----------------|:-----------|:------------------------------------------------------------------------------------------------------------------|:-------|
| op              | string     | 要对操作组执行的操作。可能的值：`remove`、`add`、`replace`、`move`、`copy`、`test`。                               | 是     |
| path            | string     | 资源的路径。                                                                                                      | 是     |
| value           | Array      | 用于更新的新值。                                                                                                  | 是     |


##### 示例请求

```
PATCH _plugins/_security/api/nodesdn
[
   {
      "op":"replace",
      "path":"/cluster1/nodes_dn/0",
      "value": ["CN=Karen Berge,CN=admin,DC=corp,DC=Fabrikam,DC=COM", "CN=George Wall,CN=admin,DC=corp,DC=Fabrikam,DC=COM"]
   }
]
```
{% include copy-curl.html %}

##### 示例响应

```json
{
  "status":"OK",
  "message":"Resources updated."
}
```

#### 响应字段

| 字段    | 数据类型  | 描述           |
|:--------|:----------|:---------------|
| status  | string    | 响应状态。     |
| message | string    | 响应消息。     |


### 删除可分辨名称

删除指定集群或节点允许列表中的所有可分辨名称。

#### 请求

```json
DELETE _plugins/_security/api/nodesdn/<cluster-name>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "status": "OK",
  "message": "'cluster3' deleted."
}
```


---

## 证书

### 获取证书
1.0 版本引入
{: .label .label-purple }

检索集群的安全证书。

#### 请求

```json
GET _plugins/_security/api/ssl/certs
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "http_certificates_list": [
    {
      "issuer_dn": "CN=Example Com Inc. Root CA,OU=Example Com Inc. Root CA,O=Example Com Inc.,DC=example,DC=com",
      "subject_dn": "CN=node-0.example.com,OU=node,O=node,L=test,DC=de",
      "san": "[[8, 1.2.3.4.5.5], [2, node-0.example.com]",
      "not_before": "2018-04-22T03:43:47Z",
      "not_after": "2028-04-19T03:43:47Z"
    }
  ],
  "transport_certificates_list": [
    {
      "issuer_dn": "CN=Example Com Inc. Root CA,OU=Example Com Inc. Root CA,O=Example Com Inc.,DC=example,DC=com",
      "subject_dn": "CN=node-0.example.com,OU=node,O=node,L=test,DC=de",
      "san": "[[8, 1.2.3.4.5.5], [2, node-0.example.com]",
      "not_before": "2018-04-22T03:43:47Z",
      "not_after": "2028-04-19T03:43:47Z"
    }
  ]
}
```

### 重新加载传输层证书

重新加载传输层通信证书。这些 REST API 允许超级管理员（或具有足够权限访问此 API 的用户）重新加载传输层证书。

#### 路径和 HTTP 方法

```json
PUT /_plugins/_security/api/ssl/transport/reloadcerts
```
{% include copy-curl.html %}

##### 示例请求

```bash
curl -X PUT "https://your-opensearch-cluster/_plugins/_security/api/ssl/transport/reloadcerts"
```
{% include copy-curl.html %}

##### 示例响应

```json
{
  "status": "OK",
  "message": "updated transport certs"
}
```

#### 响应字段

| 字段    | 数据类型  | 描述                                                                              |
|:--------|:----------|:----------------------------------------------------------------------------------|
| status  | String    | 表示操作的状态。可能的值："OK" 或错误消息。                                       |
| message | String    | 有关操作的附加信息。                                                              |


#### 重新加载 HTTP 证书

重新加载 HTTP 层通信证书。这些 REST API 允许超级管理员（或具有足够权限访问此 API 的用户）重新加载 HTTP 层证书。

#### 路径和 HTTP 方法

```json
PUT /_plugins/_security/api/ssl/http/reloadcerts
```
{% include copy-curl.html %}


##### 示例请求

```
curl -X PUT "https://your-opensearch-cluster/_plugins/_security/api/ssl/http/reloadcerts"
```
{% include copy-curl.html %}

##### 示例响应

```json
{
  "status": "OK",
  "message": "updated http certs"
}
```

#### 响应字段

| 字段    | 数据类型  | 描述                                                        |
|:--------|:----------|:------------------------------------------------------------|
| status  | String    | API 操作的状态。可能的值："OK"。                            |
| message | String    | 表示 HTTP 证书已更新的消息。                                |

---

## 缓存

### 刷新缓存
1.0 版本引入
{: .label .label-purple }

刷新 Security 插件用户、身份验证和授权缓存。


#### 请求

```json
DELETE _plugins/_security/api/cache
```
{% include copy-curl.html %}


#### 示例响应

```json
{
  "status": "OK",
  "message": "Cache flushed successfully."
}
```


---

## 健康检查

### 健康检查
1.0 版本引入
{: .label .label-purple }

检查 Security 插件是否正在运行。如果你在负载均衡器后面操作集群，此操作对于确定节点健康状态很有用，并且不需要签名请求。


#### 请求

```json
GET _plugins/_security/health
```
{% include copy-curl.html %}


#### 示例响应

```json
{
  "message": null,
  "mode": "strict",
  "status": "UP"
}
```


---

## 审计日志

以下 API 可用于 Security 插件中的审计日志记录。

### 启用审计日志

此 API 允许你启用或禁用审计日志记录，定义审计日志记录和合规性的配置，并对设置进行更新。

有关使用审计日志跟踪对 OpenSearch 集群的访问的详细信息，以及有关进一步配置的信息，请参阅[审计日志]({{site.url}}{{site.baseurl}}/security/audit-logs/index/)。

你可以在 `opensearch-project/security/config` 目录中的 `audit.yml` 文件中进行审计日志记录的初始配置。之后，你可以使用 REST API 或 Dashboards 进一步更改配置。
{: note.}

#### 请求字段

字段 | 数据类型 | 描述
:--- | :--- | :---
`enabled` | Boolean | 启用或禁用审计日志记录。默认为 `true`。
`audit` | Object | 包含审计日志记录配置的字段。
`audit.ignore_users` | Array | 要从审计中排除的用户。支持通配符模式。<br>示例：`ignore_users: ["test-user", employee-*"]`
`audit.ignore_requests` | Array | 要从审计中排除的请求。支持通配符模式。<br>示例：`ignore_requests: ["indices:data/read/*", "SearchRequest"]`
`audit.disabled_rest_categories` | Array | 要从 REST API 审计中排除的类别。默认类别是 `AUTHENTICATED`、`GRANTED_PRIVILEGES`。
`audit.disabled_transport_categories` | Array | 要从 Transport API 审计中排除的类别。默认类别是 `AUTHENTICATED`、`GRANTED_PRIVILEGES`。
`audit.log_request_body` | Boolean | 包含 REST 和传输层的请求正文（如果可用）。默认为 `true`。
`audit.resolve_indices` | Boolean | 记录受请求影响的所有索引。解析别名和通配符/日期模式。默认为 `true`。
`audit.resolve_bulk_requests` | Boolean | 记录批量请求中的单个操作。默认为 `false`。
`audit.exclude_sensitive_headers` | Boolean | 排除敏感头信息不包含在日志中。默认为 `true`。
`audit.enable_transport` | Boolean | 启用/禁用 Transport API 审计。默认为 `true`。
`audit.enable_rest` | Boolean | 启用/禁用 REST API 审计。默认为 `true`。
`compliance` | Object | 包含合规性配置的字段。
`compliance.enabled` | Boolean | 启用或禁用合规性。默认为 `true`。
`compliance.write_log_diffs` | Boolean | 仅记录文档更新的差异。默认为 `false`。
`compliance.read_watched_fields` | Object | 要监控读取事件的索引和字段的映射。索引名称和字段都支持通配符模式。
`compliance.read_ignore_users` | Array | 读取事件要忽略的用户列表。支持通配符模式。<br>示例：`read_ignore_users: ["test-user", "employee-*"]`
`compliance.write_watched_indices` | Array | 要监控写入事件的索引列表。支持通配符模式。<br>示例：`write_watched_indices: ["twitter", "logs-*"]`
`compliance.write_ignore_users` | Array | 写入事件要忽略的用户列表。支持通配符模式。<br>示例：`write_ignore_users: ["test-user", "employee-*"]`
`compliance.read_metadata_only` | Boolean | 读取事件仅记录文档的元数据。默认为 `true`。
`compliance.write_metadata_only` | Boolean | 写入事件仅记录文档的元数据。默认为 `true`。
`compliance.external_config` | Boolean | 记录节点的外部配置文件。默认为 `false`。
`compliance.internal_config` | Boolean | 记录内部安全更改的更新。默认为 `true`。

更改 `_readonly` 属性会导致 409 错误，如下面的响应所示。
{: .note}

```json
{
  "status" : "error",
  "reason" : "Invalid configuration",
  "invalid_keys" : {
    "keys" : "_readonly,config"
  }
}
```

#### 示例请求

**GET**

GET 调用检索审计配置。

```json
GET /_opendistro/_security/api/audit
```
{% include copy-curl.html %}

**PUT**

PUT 调用更新审计配置。

```json
PUT /_opendistro/_security/api/audit/config
{
  "enabled": true,
  "audit": {
    "ignore_users": [],
    "ignore_requests": [],
    "disabled_rest_categories": [
      "AUTHENTICATED",
      "GRANTED_PRIVILEGES"
    ],
    "disabled_transport_categories": [
      "AUTHENTICATED",
      "GRANTED_PRIVILEGES"
    ],
    "log_request_body": false,
    "resolve_indices": false,
    "resolve_bulk_requests": false,
    "exclude_sensitive_headers": true,
    "enable_transport": false,
    "enable_rest": true
  },
  "compliance": {
    "enabled": true,
    "write_log_diffs": false,
    "read_watched_fields": {},
    "read_ignore_users": [],
    "write_watched_indices": [],
    "write_ignore_users": [],
    "read_metadata_only": true,
    "write_metadata_only": true,
    "external_config": false,
    "internal_config": true
  }
}
```
{% include copy-curl.html %}

**PATCH**

PATCH 调用用于更新审计配置中的指定字段。PATCH 方法需要操作、路径和值来完成有效请求。有关使用 PATCH 方法的详细信息，请参阅 Wikipedia 上的以下 [Patching resources](https://en.wikipedia.org/wiki/PATCH_%28HTTP%29#Patching_resources) 描述。

使用 PATCH 方法还需要用户具有包含用于加密的管理员证书的安全配置。要了解有关这些证书的更多信息，请参阅[配置管理员证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#configuring-admin-certificates)。

```bash
curl -X PATCH -k -i --cert <admin_cert file name> --key <admin_cert_key file name> <domain>/_opendistro/_security/api/audit -H 'Content-Type: application/json' -d'[{"op":"add","path":"/config/enabled","value":"true"}]'
```
{% include copy.html %}

OpenSearch Dashboards 开发工具目前不支持 PATCH 方法。你可以使用 [curl](https://curl.se/)、[Postman](https://www.postman.com/) 或其他替代流程来使用此方法更新配置。要关注 Dashboards 中 PATCH 方法支持的 GitHub issue，请参阅 [issue #2343](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/2343)。
{: .note}

#### 示例响应

GET 调用生成类似于以下内容的响应：

```json
{
  "_readonly" : [
    "/audit/exclude_sensitive_headers",
    "/compliance/internal_config",
    "/compliance/external_config"
  ],
  "config" : {
    "compliance" : {
      "enabled" : true,
      "write_log_diffs" : false,
      "read_watched_fields" : { },
      "read_ignore_users" : [ ],
      "write_watched_indices" : [ ],
      "write_ignore_users" : [ ],
      "read_metadata_only" : true,
      "write_metadata_only" : true,
      "external_config" : false,
      "internal_config" : true
    },
    "enabled" : true,
    "audit" : {
      "ignore_users" : [ ],
      "ignore_requests" : [ ],
      "disabled_rest_categories" : [
        "AUTHENTICATED",
        "GRANTED_PRIVILEGES"
      ],
      "disabled_transport_categories" : [
        "AUTHENTICATED",
        "GRANTED_PRIVILEGES"
      ],
      "log_request_body" : true,
      "resolve_indices" : true,
      "resolve_bulk_requests" : true,
      "exclude_sensitive_headers" : true,
      "enable_transport" : true,
      "enable_rest" : true
    }
  }
}
```
PUT 请求生成类似于以下内容的响应：

```json
{
  "status" : "OK",
  "message" : "'config' updated."
}
```

PATCH 请求生成类似于以下内容的响应：

```bash
HTTP/1.1 200 OK
content-type: application/json; charset=UTF-8
content-length: 45
```
