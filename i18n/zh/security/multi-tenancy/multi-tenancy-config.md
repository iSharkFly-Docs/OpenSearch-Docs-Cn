---
layout: default
title: 多租户配置
parent: OpenSearch Dashboards 多租户
nav_order: 145
---


# 多租户配置

多租户在 OpenSearch Dashboards 中默认启用。如果你需要禁用或更改与多租户相关的设置，请参阅 `config/opensearch-security/config.yml` 中的 `kibana` 设置，如以下示例所示：

```yml
config:
  dynamic:
    kibana:
      multitenancy_enabled: true
      private_tenant_enabled: true
      default_tenant: global tenant
      server_username: kibanaserver
      index: '.kibana'
    do_not_fail_on_forbidden: false
```

| 设置 | 描述 |
| :--- | :--- |
| `multitenancy_enabled` | 启用或禁用多租户。默认值为 `true`。 |
| `private_tenant_enabled` | 启用或禁用私有租户。默认值为 `true`。 |
| `default_tenant` | 用于设置用户登录时可用的租户。 |
| `server_username` | 必须与 `opensearch_dashboards.yml` 中 OpenSearch Dashboards 服务器用户的名称匹配。默认值为 `kibanaserver`。 |
| `index` | 必须与 `opensearch_dashboards.yml` 中 OpenSearch Dashboards 索引的名称匹配。默认值为 `.kibana`。 |
| `do_not_fail_on_forbidden` | 当为 `true` 时，Security 插件会从搜索结果中删除用户不允许看到的任何内容。当为 `false` 时，插件返回安全异常。默认值为 `false`。 |

`opensearch_dashboards.yml` 文件包含其他设置：

```yml
opensearch.username: kibanaserver
opensearch.password: kibanaserver
opensearch.requestHeadersAllowlist: ["securitytenant","Authorization"]
opensearch_security.multitenancy.enabled: true
opensearch_security.multitenancy.tenants.enable_global: true
opensearch_security.multitenancy.tenants.enable_private: true
opensearch_security.multitenancy.tenants.preferred: ["Private", "Global"]
opensearch_security.multitenancy.enable_filter: false
```

| 设置 | 描述 |
| :--- | :--- |
| `opensearch.requestHeadersAllowlist` | OpenSearch Dashboards 要求你将所有 HTTP 头添加到允许列表，以便头传递到 OpenSearch。多租户使用特定的头 `securitytenant`，它必须与标准 `Authorization` 头一起存在。如果 `securitytenant` 头不在允许列表中，OpenSearch Dashboards 将以红色状态启动。
| `opensearch_security.multitenancy.enabled` | 在 OpenSearch Dashboards 中启用或禁用多租户。默认值为 `true`。 |
| `opensearch_security.multitenancy.tenants.enable_global` | 启用或禁用全局租户。默认值为 `true`。 |
| `opensearch_security.multitenancy.tenants.enable_private` | 启用或禁用私有租户。默认值为 `true`。 |
| `opensearch_security.multitenancy.tenants.preferred` | 允许你更改 OpenSearch Dashboards 中 **Tenants** 选项卡的排序。默认情况下，列表以 Global 和 Private（如果启用）开头，然后按字母顺序排列。你可以在此处添加租户以将它们移到列表顶部。 |
| `opensearch_security.multitenancy.enable_filter` | 如果你有很多租户，可以在列表顶部添加搜索栏。默认值为 `false`。 |


## 添加租户

要创建租户，请使用 OpenSearch Dashboards、REST API 或 `tenants.yml`。


#### OpenSearch Dashboards

1. 打开 OpenSearch Dashboards。
1. 选择 **Security**、**Tenants** 和 **Create tenant**。
1. 为租户提供名称和描述。
1. 选择 **Create**。


#### REST API

请参阅[创建租户]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-tenant)。


#### tenants.yml

```yml
---
_meta:
  type: "tenants"
  config_version: 2

## 演示租户
admin_tenant:
  reserved: false
  description: "Demo tenant for admin user"
```

## 授予角色对租户的访问权限

创建租户后，使用 OpenSearch Dashboards、REST API 或 `roles.yml` 授予角色对它的访问权限。

- 读写（`kibana_all_write`）权限允许角色查看和修改租户中的对象。
- 只读（`kibana_all_read`）权限允许角色查看对象，但不能修改它们。


#### OpenSearch Dashboards

1. 打开 OpenSearch Dashboards。
1. 选择 **Security**、**Roles** 和一个角色。
1. 对于 **Tenant permissions**，添加租户，按 Enter，并授予角色对它的读取和/或写入权限。


#### REST API

请参阅[创建角色]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-role)。


#### roles.yml

```yml
---
test-role:
  reserved: false
  hidden: false
  cluster_permissions:
  - "cluster_composite_ops"
  - "indices_monitor"
  index_permissions:
  - index_patterns:
    - "movies*"
    dls: ""
    fls: []
    masked_fields: []
    allowed_actions:
    - "read"
  tenant_permissions:
  - tenant_patterns:
    - "human_resources"
    allowed_actions:
    - "kibana_all_read"
  static: false
_meta:
  type: "roles"
  config_version: 2
```


## 管理 OpenSearch Dashboards 索引

开源版本的 OpenSearch Dashboards 将所有对象保存到单个索引：`.kibana`。Security 插件将此索引用于全局租户，但为其他每个租户使用单独的索引。每个用户还有一个私有租户，因此你可能会看到大量遵循两种模式的索引：

```
.kibana_<hash>_<tenant_name>
.kibana_<hash>_<username>
```

Security 插件会清理这些索引名称中的特殊字符，因此它们可能与租户名称和用户名不完全匹配。
{: .tip }

要备份你的 OpenSearch Dashboards 数据，请使用索引模式（如 `.kibana*`）[拍摄所有租户索引的快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/)。
