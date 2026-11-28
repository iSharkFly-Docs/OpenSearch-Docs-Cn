---
layout: default
title: 修改 YAML 文件
parent: 配置
nav_order: 10
redirect_from: 
  - /security-plugin/configuration/yaml/
---

# 修改 YAML 文件

Security 安装提供了许多 YAML 配置文件，用于存储定义 Security 插件管理用户、角色和集群内活动方式所需的设置。这些设置范围从身份验证后端的配置到允许的端点和 HTTP 请求列表。

在运行 [`securityadmin.sh`]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/) 将设置加载到 `.opendistro_security` 索引之前，请对 YAML 文件进行初始配置。这些文件可以在 `config/opensearch-security` 目录中找到。最好备份这些文件，以便你可以在其他集群中重用它们。

我们建议使用 YAML 文件的方法是首先配置[保留和隐藏资源]({{site.url}}{{site.baseurl}}/security/access-control/api#reserved-and-hidden-resources)，例如 `admin` 和 `kibanaserver` 用户。之后，你可以使用 OpenSearch Dashboards 或 REST API 创建其他用户、角色、映射、操作组和租户。


## internal_users.yml

此文件包含你要添加到 Security 插件内部用户数据库的任何初始用户。

文件格式需要哈希密码。要生成一个，请运行 `plugins/opensearch-security/tools/hash.sh -p <new-password>`。如果你决定保留任何演示用户，请*更改他们的密码*并重新运行 [securityadmin.sh]({{site.url}}{{site.baseurl}}/security/configuration/security-admin/) 以应用新密码。

```yml
---
# 这是内部用户数据库
# 哈希值是 bcrypt 哈希，可以使用 plugin/tools/hash.sh 生成

_meta:
  type: "internalusers"
  config_version: 2

# 在此处定义你的内部用户
new-user:
  hash: "$2y$12$88IFVl6IfIwCFh5aQYfOmuXVL9j2hz/GusQb35o.4sdTDAEMTOD.K"
  reserved: false
  hidden: false
  opendistro_security_roles:
  - "specify-some-security-role-here"
  backend_roles:
  - "specify-some-backend-role-here"
  attributes:
    attribute1: "value1"
  static: false

## 演示用户

admin:
  hash: "$2a$12$VcCDgh2NDk07JGN0rjGbM.Ad41qVR/YFJcgHp0UGns5JDymv..TOG"
  reserved: true
  backend_roles:
  - "admin"
  description: "演示管理员用户"

kibanaserver:
  hash: "$2a$12$4AcgAt3xwOWadA5s5blL6ev39OXDNhmOesEoo33eZtrq2N0YrU3H."
  reserved: true
  description: "OpenSearch Dashboards 服务器的演示用户"

kibanaro:
  hash: "$2a$12$JJSXNfTowz7Uu5ttXfeYpeYE0arACvcwlPBStB1F.MI7f0U9Z4DGC"
  reserved: false
  backend_roles:
  - "kibanauser"
  - "readall"
  attributes:
    attribute1: "value1"
    attribute2: "value2"
    attribute3: "value3"
  description: "OpenSearch dashboards 的演示只读用户"

logstash:
  hash: "$2a$12$u1ShR4l4uBS3Uv59Pa2y5.1uQuZBrZtmNfqB3iM/.jL0XoV9sghS2"
  reserved: false
  backend_roles:
  - "logstash"
  description: "演示 logstash 用户"

readall:
  hash: "$2a$12$ae4ycwzwvLtZxwZ82RmiEunBbIPiAmGZduBAjKN0TXdwQFtCwARz2"
  reserved: false
  backend_roles:
  - "readall"
  description: "演示 readall 用户"

snapshotrestore:
  hash: "$2y$12$DpwmetHKwgYnorbgdvORCenv4NAK8cPUg8AI6pxLCuWf/ALc0.v7W"
  reserved: false
  backend_roles:
  - "snapshotrestore"
  description: "演示 snapshotrestore 用户"
```

## opensearch.yml

除了许多 OpenSearch 设置外，此文件还包含 TLS 证书的路径及其属性，例如可分辨名称和受信任的证书颁发机构。

```yml
plugins.security.ssl.transport.pemcert_filepath: esnode.pem
plugins.security.ssl.transport.pemkey_filepath: esnode-key.pem
plugins.security.ssl.transport.pemtrustedcas_filepath: root-ca.pem
plugins.security.ssl.transport.enforce_hostname_verification: false
plugins.security.ssl.http.enabled: true
plugins.security.ssl.http.pemcert_filepath: esnode.pem
plugins.security.ssl.http.pemkey_filepath: esnode-key.pem
plugins.security.ssl.http.pemtrustedcas_filepath: root-ca.pem
plugins.security.allow_unsafe_democertificates: true
plugins.security.allow_default_init_securityindex: true
plugins.security.authcz.admin_dn:
  - CN=kirk,OU=client,O=client,L=test, C=de

plugins.security.audit.type: internal_opensearch
plugins.security.enable_snapshot_restore_privilege: true
plugins.security.check_snapshot_restore_write_privileges: true
plugins.security.cache.ttl_minutes: 60
plugins.security.restapi.roles_enabled: ["all_access", "security_rest_api_access"]
plugins.security.system_indices.enabled: true
plugins.security.system_indices.indices: [".opendistro-alerting-config", ".opendistro-alerting-alert*", ".opendistro-anomaly-results*", ".opendistro-anomaly-detector*", ".opendistro-anomaly-checkpoints", ".opendistro-anomaly-detection-state", ".opendistro-reports-*", ".opendistro-notifications-*", ".opendistro-notebooks", ".opendistro-asynchronous-search-response*"]
node.max_local_storage_nodes: 3
```

有关 `opensearch.yml` Security 插件设置的完整列表，请参阅[安全设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/security-settings/)。
{: .note}

### 优化你的配置

`plugins.security.allow_default_init_securityindex` 设置，当设置为 `true` 时，如果在 OpenSearch 启动时尝试创建安全索引失败，则将 Security 插件设置为其默认安全设置。默认安全设置存储在 `opensearch-project/security/config` 目录中的 YAML 文件中。默认情况下，此设置为 `false`。

```yml
plugins.security.allow_default_init_securityindex: true
```

Security 插件存在身份验证缓存，通过临时存储从后端返回的用户对象来帮助加速身份验证，这样 Security 插件就不需要重复请求它们。要确定缓存超时需要多长时间，你可以使用 `plugins.security.cache.ttl_minutes` 属性设置一个以分钟为单位的值。默认值为 `60`。你可以通过将值设置为 `0` 来禁用缓存。

```yml
plugins.security.cache.ttl_minutes: 60
```

### 启用用户对系统索引的访问

将系统索引权限映射到用户允许该用户修改权限名称中指定的系统索引（唯一的例外是 Security 插件的[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)）。`plugins.security.system_indices.permissions.enabled` 设置为管理员提供了一种方式来使此权限对角色映射可用或隐藏。

当设置为 `true` 时，该功能被启用，有权修改角色的用户可以创建包含授予系统索引访问权限的角色：

```yml
plugins.security.system_indices.permissions.enabled: true
```

当设置为 `false` 时，该权限被禁用，只有具有管理员证书的管理员才能对系统索引进行更改。默认情况下，在新集群中该权限设置为 `false`。

要了解有关系统索引权限的更多信息，请参阅[系统索引权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/#system-index-permissions)。


### 密码设置

如果你想对用户密码进行某些验证，请在此文件中指定正则表达式（regex）。你还可以包含一条当密码未通过验证时加载的错误消息。以下示例演示如何包含正则表达式，以便 OpenSearch 要求新密码至少包含八个字符，其中至少包含一个大写字母、一个小写字母、一个数字和一个特殊字符。

请注意，OpenSearch 仅验证通过 OpenSearch Dashboards 或 REST API 创建的用户和密码。

```yml
plugins.security.restapi.password_validation_regex: '(?=.*[A-Z])(?=.*[^a-zA-Z\d])(?=.*[0-9])(?=.*[a-z]).{8,}'
plugins.security.restapi.password_validation_error_message: "密码必须至少 8 个字符，且必须包含至少一个大写字母、一个小写字母、一个数字和一个特殊字符。"
```

此外，基于评分的密码强度估计器允许你在创建新内部用户或更新用户密码时设置密码强度阈值。此功能利用 [zxcvbn 库](https://github.com/dropbox/zxcvbn)来应用强调密码复杂性的策略，而不是满足大写字母、数字和特殊字符等传统标准的能力。

有关创建用户的信息，请参阅[创建用户]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#create-users)。

此功能与指定为保留的用户不兼容。有关保留资源的信息，请参阅[保留和隐藏资源]({{site.url}}{{site.baseurl}}/security/access-control/api#reserved-and-hidden-resources)。
{: .important }

基于评分的密码强度需要两个设置来配置该功能。下表描述了这两个设置。

| 设置 | 描述 |
| :--- | :--- |
| `plugins.security.restapi.password_min_length` | 设置密码长度的最小字符数。默认值为 `8`。这也是最小值。 |
| `plugins.security.restapi.password_score_based_validation_strength` | 设置阈值以确定密码是强还是弱。有四个值代表阈值的复杂性递增。<br>`fair`——一个非常"可猜测"的密码：提供对限流在线攻击的保护。<br>`good`——一个有点可猜测的密码：提供对不限流在线攻击的保护。<br>`strong`——一个安全的"不可猜测"密码：提供对离线慢哈希场景的中等保护。<br>`very_strong`——一个非常不可猜测的密码：提供对离线慢哈希场景的强保护。 |

以下示例显示了为 `opensearch.yml` 文件配置的设置，并启用了最小 10 个字符且需要最高强度阈值的密码：

```yml
plugins.security.restapi.password_min_length: 10
plugins.security.restapi.password_score_based_validation_strength: very_strong
```

当你尝试创建密码未达到指定阈值的用户时，系统会生成"弱密码"警告，表明需要修改密码才能保存用户。

以下示例显示了当密码较弱时[创建用户]({{site.url}}{{site.baseurl}}/security/access-control/api/#create-user) API 的响应：

```json
{
  "status": "error",
  "reason": "Weak password"
}
```

## allowlist.yml

你可以使用 `allowlist.yml` 将任何端点和 HTTP 请求添加到允许的端点和请求列表中。如果启用，除超级管理员外的所有用户只能访问指定的端点和 HTTP 请求，所有与该端点关联的其他 HTTP 请求都将被拒绝。例如，如果将 GET `_cluster/settings` 添加到允许列表，用户就不能向 `_cluster/settings` 提交 PUT 请求来更新集群设置。

请注意，虽然你可以通过这种方式配置对端点的访问，但对于大多数情况，最好使用 Security 插件的用户和角色来配置权限，它们具有更细粒度的设置。

```yml
---
_meta:
  type: "allowlist"
  config_version: 2

# 描述：
# enabled - 功能标志。
# 如果 enabled 为 false，则所有端点都可访问。
# 如果 enabled 为 true，除超级管理员外的所有用户只能向指定端点提交允许的请求。
# 超级管理员可以访问所有 API。
# 超级管理员由超级管理员证书定义，该证书通过 opensearch.yml 设置 plugins.security.authcz.admin_dn 配置：
# 请参阅 opensearch.yml 中的示例设置以了解有关配置超级管理员的更多信息。
#
# requests - 允许列出的端点和 HTTP 请求的映射

#此名称必须是 config
config:
  enabled: true
  requests:
    /_cluster/settings:
      - GET
    /_cat/nodes:
      - GET
```

要启用对集群设置的 PUT 请求，请在 `/_cluster/settings` 下的允许操作列表中添加 PUT。

```yml
requests:
  /_cluster/settings:
    - GET
    - PUT
```

你还可以将自定义索引添加到允许列表。`allowlist.yml` 不支持通配符，因此你必须手动指定要添加的所有索引。

```yml
requests: # 只允许对 /sample-index1/_doc/1 和 /sample-index2/_doc/1 进行 GET 请求
  /sample-index1/_doc/1:
    - GET
  /sample-index2/_doc/1:
    - GET
```


## roles.yml

此文件包含你要添加到 Security 插件的任何初始角色。除了一些元数据外，默认文件是空的，因为 Security 插件会自动添加许多静态角色。

```yml
---
complex-role:
  reserved: false
  hidden: false
  cluster_permissions:
  - "read"
  - "cluster:monitor/nodes/stats"
  - "cluster:monitor/task/get"
  index_permissions:
  - index_patterns:
    - "opensearch_dashboards_sample_data_*"
    dls: "{\"match\": {\"FlightDelay\": true}}"
    fls:
    - "~FlightNum"
    masked_fields:
    - "Carrier"
    allowed_actions:
    - "read"
  tenant_permissions:
  - tenant_patterns:
    - "analyst_*"
    allowed_actions:
    - "kibana_all_write"
  static: false
_meta:
  type: "roles"
  config_version: 2
```


## roles_mapping.yml

```yml
---
manage_snapshots:
  reserved: true
  hidden: false
  backend_roles:
  - "snapshotrestore"
  hosts: []
  users: []
  and_backend_roles: []
logstash:
  reserved: false
  hidden: false
  backend_roles:
  - "logstash"
  hosts: []
  users: []
  and_backend_roles: []
own_index:
  reserved: false
  hidden: false
  backend_roles: []
  hosts: []
  users:
  - "*"
  and_backend_roles: []
  description: "允许完全访问名称与用户名相同的索引"
kibana_user:
  reserved: false
  hidden: false
  backend_roles:
  - "kibanauser"
  hosts: []
  users: []
  and_backend_roles: []
  description: "将 kibanauser 映射到 kibana_user"
complex-role:
  reserved: false
  hidden: false
  backend_roles:
  - "ldap-analyst"
  hosts: []
  users:
  - "new-user"
  and_backend_roles: []
_meta:
  type: "rolesmapping"
  config_version: 2
all_access:
  reserved: true
  hidden: false
  backend_roles:
  - "admin"
  hosts: []
  users: []
  and_backend_roles: []
  description: "将 admin 映射到 all_access"
readall:
  reserved: true
  hidden: false
  backend_roles:
  - "readall"
  hosts: []
  users: []
  and_backend_roles: []
kibana_server:
  reserved: true
  hidden: false
  backend_roles: []
  hosts: []
  users:
  - "kibanaserver"
  and_backend_roles: []
```


## action_groups.yml

此文件包含你要添加到 Security 插件的任何初始操作组。

除了一些元数据外，默认文件是空的，因为 Security 插件会自动添加许多静态操作组。这些静态操作组涵盖了各种用例，是开始使用该插件的好方法。

```yml
---
my-action-group:
  reserved: false
  hidden: false
  allowed_actions:
  - "indices:data/write/index*"
  - "indices:data/write/update*"
  - "indices:admin/mapping/put"
  - "indices:data/write/bulk*"
  - "read"
  - "write"
  static: false
_meta:
  type: "actiongroups"
  config_version: 2
```

## tenants.yml

你可以使用此文件指定和添加任意数量的 OpenSearch Dashboards 租户到你的 OpenSearch 集群。有关租户的更多信息，请参阅 [OpenSearch Dashboards 多租户]({{site.url}}{{site.baseurl}}/security/multi-tenancy/tenant-index)。

与所有其他 YAML 文件一样，我们建议你使用 `tenants.yml` 添加集群中必须有的任何租户，然后如果需要进一步配置或创建任何其他租户，请使用 OpenSearch Dashboards 或 [REST API]({{site.url}}{{site.baseurl}}/security/access-control/api/#tenants)。

```yml
---
_meta:
  type: "tenants"
  config_version: 2
admin_tenant:
  reserved: false
  description: "管理员用户的演示租户"
```

## nodes_dn.yml

`nodes_dn.yml` 允许你将证书的[可分辨名称（DN）]({{site.url}}{{site.baseurl}}/security/configuration/generate-certificates/#add-distinguished-names-to-opensearchyml)添加到允许列表中，以启用任意数量的节点和/或集群之间的通信。例如，在其允许列表中具有 DN `CN=node1.example.com` 的节点接受来自使用该 DN 的任何其他节点或证书的通信。

DN 被索引到[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices)中，只有超级管理员或具有传输层安全（TLS）证书的管理员才能访问。如果你想以编程方式将 DN 添加到允许列表，请使用 [REST API]({{site.url}}{{site.baseurl}}/security/access-control/api/#distinguished-names)。

```yml
---
_meta:
  type: "nodesdn"
  config_version: 2

# 定义 nodesdn 映射名称和相应的值
# cluster1:
#   nodes_dn:
#       - CN=*.example.com
```
