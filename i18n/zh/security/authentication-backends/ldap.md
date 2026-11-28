---
layout: default
title: Active Directory 和 LDAP
parent: 身份验证后端
nav_order: 60
redirect_from:
  - /security/configuration/ldap/
  - /security-plugin/configuration/ldap/
---

# Active Directory 和 LDAP

Active Directory 和 LDAP 可用于身份验证和授权（分别对应配置中的 `authc` 和 `authz` 部分）。身份验证检查用户是否输入了有效的凭据。授权检索用户的任何后端角色。

在大多数情况下，你会想同时配置身份验证和授权。你也可以仅使用身份验证，并将从 LDAP 检索的用户直接映射到 Security 插件角色。


## Docker 示例

我们提供了一个功能齐全的示例，可以帮助你了解如何使用 LDAP 服务器进行身份验证和授权。

1. 下载并解压[示例 zip 文件]({{site.url}}{{site.baseurl}}/assets/examples/ldap-example.zip)。
1. 在命令行运行 `docker-compose up`。
1. 查看文件：

   * `docker-compose.yml` 定义了一个 OpenSearch 节点、一个 LDAP 服务器和一个 LDAP 服务器的 PHP 管理工具。

     你可以在 https://localhost:6443 访问管理工具。确认安全警告并使用 `cn=admin,dc=example,dc=org` 和 `changethis` 登录。

   * `directory.ldif` 使用三个用户和两个组为 LDAP 服务器填充数据。

     `psantos` 在 `Administrator` 和 `Developers` 组中。`jroe` 和 `jdoe` 在 `Developers` 组中。Security 插件将这些组作为后端角色加载。

   * `roles_mapping.yml` 将 `Administrator` 和 `Developers` LDAP 组（作为后端角色）映射到安全角色，以便用户在身份验证后获得适当的权限。

   * `internal_users.yml` 删除除 `administrator` 和 `kibanaserver` 之外的所有默认用户。

   * `config.yml` 包含所有必要的 LDAP 设置。

1. 以 `psantos` 身份索引文档：

   ```bash
   curl -XPUT 'https://localhost:9200/new-index/_doc/1' -H 'Content-Type: application/json' -d '{"title": "Spirited Away"}' -u 'psantos:password' -k
   ```

   如果你以 `jroe` 身份尝试相同的请求，它将失败。`Developers` 组映射到 `readall`、`manage_snapshots` 和 `kibana_user` 角色，没有写入权限。

1. 以 `jroe` 身份搜索文档：

   ```bash
   curl -XGET 'https://localhost:9200/new-index/_search?pretty' -u 'jroe:password' -k
   ```

   此请求成功，因为 `Developers` 组映射到 `readall` 角色。

1. 如果你想检查各种容器的内容，请运行 `docker ps` 查找容器 ID，然后运行 `docker exec -it <container-id> /bin/bash`。


## 连接设置

要启用 LDAP 身份验证和授权，请将以下行添加到 `config/opensearch-security/config.yml`：

```yml
authc:
  ldap:
    http_enabled: true
    transport_enabled: true
    order: 1
    http_authenticator:
      type: basic
      challenge: false
    authentication_backend:
      type: ldap
      config:
        ...
```

```yml
authz:
  ldap:
    http_enabled: true
    transport_enabled: true
    authorization_backend:
      type: ldap
      config:
      ...
```

身份验证和授权的连接设置是相同的，并添加到 `config` 部分。


### 主机名和端口

要配置 Active Directory 服务器的主机名和端口，请使用以下内容：

```yml
config:
  hosts:
    - primary.ldap.example.com:389
    - secondary.ldap.example.com:389
```

你可以在此处配置多个服务器。如果 Security 插件无法连接到第一个服务器，它会尝试按顺序连接到其余服务器。


### 超时

要配置到 Active Directory 服务器的连接和响应超时，请使用以下内容（值以毫秒为单位）：

```yml
config:
  connect_timeout: 5000
  response_timeout: 0
```

如果你的服务器支持双因素身份验证（2FA），默认超时设置可能会导致登录错误。你可以增加 `connect_timeout` 以适应 2FA 过程。将 `response_timeout` 设置为 0（默认值）表示无限期等待。


### 绑定 DN 和密码

要配置 Security 插件在向服务器发出查询时使用的 `bind_dn` 和 `password`，请使用以下内容：

```yml
config:
  bind_dn: cn=admin,dc=example,dc=com
  password: password
```

如果你的服务器支持匿名身份验证，`bind_dn` 和 `password` 都可以设置为 `null`。


### TLS 设置

使用以下参数配置用于连接到服务器的 TLS：

```yml
config:
  enable_ssl: <true|false>
  enable_start_tls: <true|false>
  enable_ssl_client_auth: <true|false>
  verify_hostnames: <true|false>
```

名称 | 描述
:--- | :---
`enable_ssl` | 是否使用 LDAP over SSL（LDAPS）。
`enable_start_tls` | 是否使用 STARTTLS。不能与 LDAPS 结合使用。
`enable_ssl_client_auth` | 是否将客户端证书发送到 LDAP 服务器。
`verify_hostnames` | 是否验证服务器 TLS 证书的主机名。


### 证书验证

默认情况下，Security 插件根据 `opensearch.yml` 中配置的根 CA 验证 LDAP 服务器的 TLS 证书，可以是 PEM 证书或信任库：

```
plugins.security.ssl.transport.pemtrustedcas_filepath: ...
plugins.security.ssl.transport.truststore_filepath: ...
```

如果你的服务器使用由不同 CA 签名的证书，请将此 CA 导入到你的信任库或将其添加到每个节点上的受信任 CA 文件中。

你也可以使用 PEM 格式的单独根 CA。

为 LDAP 配置单独的根 CA 时，请确保将设置包含在 LDAP `config:` 设置的所有实例中，包括配置的 `authc` 和 `authz` 选项。
{: .note}

要配置单独的根 CA，请使用以下配置选项之一：

```yml
config:
  pemtrustedcas_filepath: /full/path/to/trusted_cas.pem
```

```yml
config:
  pemtrustedcas_content: |-
    MIID/jCCAuagAwIBAgIBATANBgkqhkiG9w0BAQUFADCBjzETMBEGCgmSJomT8ixk
    ARkWA2NvbTEXMBUGCgmSJomT8ixkARkWB2V4YW1wbGUxGTAXBgNVBAoMEEV4YW1w
    bGUgQ29tIEluYy4xITAfBgNVBAsMGEV4YW1wbGUgQ29tIEluYy4gUm9vdCBDQTEh
    ...
```


名称 | 描述
:--- | :---
`pemtrustedcas_filepath` | 包含 Active Directory/LDAP 服务器根 CA 的 PEM 文件的绝对路径。
`pemtrustedcas_content` | Active Directory/LDAP 服务器的根 CA 内容。设置 `pemtrustedcas_filepath` 时不能使用。


### 客户端身份验证

如果你使用 TLS 客户端身份验证，Security 插件会发送节点的 PEM 证书，如 `opensearch.yml` 中配置的那样。设置以下配置选项之一：

```yml
config:
  pemkey_filepath: /full/path/to/private.key.pem
  pemkey_password: private_key_password
  pemcert_filepath: /full/path/to/certificate.pem
```

或

```yml
config:
  pemkey_content: |-
    MIID2jCCAsKgAwIBAgIBBTANBgkqhkiG9w0BAQUFADCBlTETMBEGCgmSJomT8ixk
    ARkWA2NvbTEXMBUGCgmSJomT8ixkARkWB2V4YW1wbGUxGTAXBgNVBAoMEEV4YW1w
    bGUgQ29tIEluYy4xJDAiBgNVBAsMG0V4YW1wbGUgQ29tIEluYy4gU2lnbmluZyBD
    ...
  pemkey_password: private_key_password
  pemcert_content: |-
    MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQCHRZwzwGlP2FvL
    oEzNeDu2XnOF+ram7rWPT6fxI+JJr3SDz1mSzixTeHq82P5A7RLdMULfQFMfQPfr
    WXgB4qfisuDSt+CPocZRfUqqhGlMG2l8LgJMr58tn0AHvauvNTeiGlyXy0ShxHbD
    ...
```

名称 | 描述
:--- | :---
`pemkey_filepath` | 包含证书私钥的文件的绝对路径。
`pemkey_content` | 证书私钥的内容。设置 `pemkey_filepath` 时不能使用。
`pemkey_password` | 私钥的密码（如果有）。
`pemcert_filepath` | 客户端证书的绝对路径。
`pemcert_content` | 客户端证书的内容。设置 `pemcert_filepath` 时不能使用。


### 启用的密码套件和协议

你可以限制 LDAP 连接允许的密码套件和 TLS 协议。例如，你可以只允许强密码套件并将 TLS 版本限制为最新版本：

```yml
ldap:
  http_enabled: true
  transport_enabled: true
  ...
  authentication_backend:
    type: ldap
    config:
      enabled_ssl_ciphers:
        - "TLS_DHE_RSA_WITH_AES_256_CBC_SHA"
        - "TLS_DHE_DSS_WITH_AES_128_CBC_SHA256"
      enabled_ssl_protocols:
        - "TLSv1.1"
        - "TLSv1.2"
```

名称 | 描述
:--- | :---
`enabled_ssl_ciphers` | 数组，启用的 TLS 密码套件。仅支持 Java 格式。
`enabled_ssl_protocols` | 数组，启用的 TLS 协议。仅支持 Java 格式。


---

## 使用 Active Directory 和 LDAP 进行身份验证

要使用 Active Directory/LDAP 进行身份验证，首先在 `config/opensearch-security/config.yml` 的 `authc` 部分配置相应的身份验证域：

```yml
authc:
  ldap:
    http_enabled: true
    transport_enabled: true
    order: 1
    http_authenticator:
      type: basic
      challenge: true
    authentication_backend:
      type: ldap
      config:
        ...
```

接下来，将 Active Directory/LDAP 服务器的[连接设置](#连接设置)添加到身份验证域的配置部分：

```yml
config:
  enable_ssl: true
  enable_start_tls: false
  enable_ssl_client_auth: false
  verify_hostnames: true
  hosts:
    - ldap.example.com:8389
  bind_dn: cn=admin,dc=example,dc=com
  password: passw0rd
```

身份验证通过对 LDAP 树的用户子树发出包含用户名的 LDAP 查询来工作。

Security 插件首先获取配置的 LDAP 查询，并将占位符 `{0}` 替换为来自用户凭据的用户名。

```yml
usersearch: '(sAMAccountName={0})'
```

然后它对用户子树发出此查询。目前，将搜索配置的 `userbase` 下的整个子树：

```yml
userbase: 'ou=people,dc=example,dc=com'
```

如果查询成功，Security 插件从 LDAP 条目中检索用户名。你可以指定 Security 插件应使用 LDAP 条目中的哪个属性作为用户名：

```yml
username_attribute: uid
```

如果此键未设置或为 null，则使用 LDAP 条目的可分辨名称（DN）。


### 配置摘要

名称 | 描述
:--- | :---
`userbase` | 指定目录中存储用户信息的子树。
`usersearch` | Security 插件在尝试验证用户时执行的实际 LDAP 查询。变量 {0} 被替换为用户名。
`username_attribute` | Security 插件使用目录条目的此属性来查找用户名。如果设置为 null，则使用 DN（默认）。


### 完整身份验证示例

```yml
ldap:
  http_enabled: true
  transport_enabled: true
  order: 1
  http_authenticator:
    type: basic
    challenge: true
  authentication_backend:
    type: ldap
    config:
      enable_ssl: true
      enable_start_tls: false
      enable_ssl_client_auth: false
      verify_hostnames: true
      hosts:
        - ldap.example.com:636
      bind_dn: cn=admin,dc=example,dc=com
      password: password
      userbase: 'ou=people,dc=example,dc=com'
      usersearch: '(sAMAccountName={0})'
      username_attribute: uid
```


---

## 使用 Active Directory 和 LDAP 进行授权

要使用 Active Directory/LDAP 进行授权，首先在 `config.yml` 的 `authz` 部分配置相应的授权域：

```yml
authz:
  ldap:
    http_enabled: true
    transport_enabled: true
    authorization_backend:
      type: ldap
      config:
      ...
```

授权是从 LDAP 服务器为经过身份验证的用户检索后端角色的过程。这通常是你用于身份验证的相同服务器，但你也可以使用不同的服务器。唯一的要求是你用于获取角色的用户实际存在于 LDAP 服务器上。

因为 Security 插件始终检查用户是否存在于 LDAP 服务器中，所以你还必须在 `authz` 部分配置 `userbase`、`usersearch` 和 `username_attribute`。

授权的工作方式与身份验证类似。Security 插件对 LDAP 树的角色子树发出包含用户名的 LDAP 查询。

作为替代方案，Security 插件还可以获取定义为用户子树中用户条目的直接属性的角色。


### 方法 1：查询角色子树

Security 插件首先获取用于获取角色的 LDAP 查询（"rolesearch"）并替换查询中找到的任何变量。例如，对于标准 Active Directory 安装，你将使用以下角色搜索：

```yml
rolesearch: '(member={0})'
```

你可以使用以下变量：

- `{0}` 被替换为用户的 DN。
- `{1}` 被替换为用户名，由 `username_attribute` 设置定义。
- `{2}` 被替换为经过身份验证的用户的目录条目中的任意属性值。

变量 `{2}` 引用用户目录条目中的属性。你应该使用的属性由 `userroleattribute` 设置指定：

```yml
userroleattribute: myattribute
```

然后 Security 插件对配置的角色子树发出替换后的查询。将搜索 `rolebase` 下的整个子树：

```yml
rolebase: 'ou=groups,dc=example,dc=com'
```

如果你使用嵌套角色（作为其他角色成员的角色），你可以配置 Security 插件来解析它们：

```yml
resolve_nested_roles: false
```

获取所有角色后，Security 插件从角色条目的可配置属性中提取最终角色名称：

```yml
rolename: cn
```

如果未设置，则使用角色条目的 DN。你现在可以使用此角色名称将其映射到一个或多个 Security 插件角色，如 `roles_mapping.yml` 中定义的那样。


### 方法 2：使用用户的属性作为角色名称

如果你将角色作为用户子树中用户条目的直接属性存储，你只需要配置属性名称：

```yml
userrolename: roles
```

你可以配置多个属性名称：

```yml
userrolename: roles, otherroles
```

此方法可以与查询角色子树结合使用。Security 插件从用户的角色属性获取角色，然后执行角色搜索。

如果你不使用或没有角色子树，你可以完全禁用角色搜索：

```yml
rolesearch_enabled: false
```


### （高级）控制 LDAP 用户属性

默认情况下，Security 插件读取所有 LDAP 用户属性，并使它们可用于索引名称变量替换和 DLS 查询变量替换。如果你的 LDAP 条目有很多属性，你可能想控制哪些属性应该可用。属性越少，性能越好。

请注意，此设置在 config.yml 文件的身份验证 `authc` 部分中进行。

名称 | 描述
:--- | :---
`custom_attr_allowlist` | 字符串数组。指定应可用于变量替换的 LDAP 属性。
`custom_attr_maxval_len` | 整数。指定每个属性的最大允许长度。超过此值的所有属性都将被丢弃。值为 `0` 将完全禁用自定义属性。默认为 36。

示例：

```yml
authc:
  ldap:
    http_enabled: true
    transport_enabled: true
    authentication_backend:
      type: ldap
      config:
        custom_attr_allowlist:
          - attribute1
          - attribute2
        custom_attr_maxval_len: 36
      ...
```


### （高级）从角色查找中排除某些用户

如果你使用多种身份验证方法，从 LDAP 角色查找中排除某些用户可能是有意义的。

考虑典型 OpenSearch Dashboards 设置的以下场景：所有 OpenSearch Dashboards 用户都存储在 LDAP/Active Directory 服务器中。

但是，你还有一个 OpenSearch Dashboards 服务器用户。OpenSearch Dashboards 使用此用户来管理存储的对象并执行监控和维护任务。你不想将此用户添加到 Active Directory 安装中，而是将其存储在 Security 插件内部用户数据库中。

在这种情况下，从 LDAP 授权中排除 OpenSearch Dashboards 服务器用户是有意义的，因为我们已经知道没有相应的条目。你可以使用 `skip_users` 配置设置来定义应跳过哪些用户。支持通配符和正则表达式：

```yml
skip_users:
  - kibanaserver
  - 'cn=Jane Doe,ou*people,o=TEST'
  - '/\S*/'
```


### （高级）从嵌套角色查找中排除角色

如果 LDAP 安装中的用户有大量角色，并且你有解析嵌套角色的要求，你可能会遇到性能问题。

然而，在大多数情况下，并非所有用户角色都与 OpenSearch 和 OpenSearch Dashboards 相关。你可能只需要几个角色。在这种情况下，你可以使用嵌套角色过滤功能来定义从用户角色列表中过滤掉的角色列表。支持通配符和正则表达式。

这仅在 `resolve_nested_roles` 为 `true` 时有效：

```yml
nested_role_filter:
  - 'cn=Jane Doe,ou*people,o=TEST'
  - ...
```


### 配置摘要

名称 | 描述
:--- | :---
`rolebase` | 指定目录中存储角色/组信息的子树。
`rolesearch` | Security 插件在尝试确定用户角色时执行的实际 LDAP 查询。你可以在此处使用三个变量（见下文）。
`userroleattribute` | 用于 `{2}` 变量替换的用户条目中的属性。
`userrolename` | 如果用户的角色/组不存储在组子树中，而是作为用户目录条目的属性，请在此处定义此属性名称。
`rolename` | 应用作角色名称的角色条目的属性。
`resolve_nested_roles` | 布尔值。是否解析嵌套角色。默认为 `false`。
`max_nested_depth` | 整数。当 `resolve_nested_roles` 为 `true` 时，这定义了要遍历的最大嵌套角色数。设置较小的值可以减少从 LDAP 检索的数据量并缩短身份验证时间，但代价是无法发现深度嵌套的角色。默认为 `30`。
`skip_users` | 检索角色时应跳过的用户数组。支持通配符和正则表达式。
`exclude_roles` | 检索角色时应排除的角色数组。支持通配符。
`nested_role_filter` | 在解析嵌套角色之前应过滤的角色 DN 数组。支持通配符和正则表达式。
`rolesearch_enabled` | 布尔值。启用或禁用角色搜索。默认为 `true`。
`custom_attr_allowlist` | 字符串数组。指定应可用于变量替换的 LDAP 属性。
`custom_attr_maxval_len` | 整数。指定每个属性的最大允许长度。超过此值的所有属性都将被丢弃。值为 `0` 将完全禁用自定义属性。默认为 36。
`custom_return_attributes` | 字符串数组。指定从 LDAP 服务器请求哪些属性。


### 完整授权示例

```yml
authz:
  ldap:
    http_enabled: true
    transport_enabled: true
    authorization_backend:
      type: ldap
      config:
        enable_ssl: true
        enable_start_tls: false
        enable_ssl_client_auth: false
        verify_hostnames: true
        hosts:
          - ldap.example.com:636
        bind_dn: cn=admin,dc=example,dc=com
        password: password
        userbase: 'ou=people,dc=example,dc=com'
        usersearch: '(uid={0})'
        username_attribute: uid
        rolebase: 'ou=groups,dc=example,dc=com'
        rolesearch: '(member={0})'
        userroleattribute: null
        userrolename: none
        rolename: cn
        resolve_nested_roles: true
        skip_users:
          - kibanaserver
          - 'cn=Jane Doe,ou*people,o=TEST'
          - '/\S*/'
```

### （高级）配置多个用户和角色基础

要在 authc 和/或 authz 部分配置多个用户基础，请使用以下语法：

```yml
        ...
        bind_dn: cn=admin,dc=example,dc=com
        password: password
        users:
          primary-userbase:
             base: 'ou=people,dc=example,dc=com'
             search: '(uid={0})'
          secondary-userbase:
             base: 'cn=users,dc=example,dc=com'
             search: '(uid={0})'
        username_attribute: uid
        ...
```

类似地，使用以下设置在 authz 部分配置多个角色基础：

```yml
        ...
        username_attribute: uid
        roles:
          primary-rolebase:
            base: 'ou=groups,dc=example,dc=com'
            search: '(uniqueMember={0})'
          secondary-rolebase:
            base: 'ou=othergroups,dc=example,dc=com'
            search: '(member={0})'
        userroleattribute: null
        ...
```

### 多用户和角色基础的完整身份验证和授权示例：

```yml
authc:
  ...
  ldap:
    http_enabled: true
    transport_enabled: true
    order: 1
    http_authenticator:
      type: basic
      challenge: true
    authentication_backend:
      type: ldap
      config:
        enable_ssl: true
        enable_start_tls: false
        enable_ssl_client_auth: false
        verify_hostnames: true
        hosts:
          - ldap.example.com:636
        bind_dn: cn=admin,dc=example,dc=com
        password: password
        users:
          primary-userbase:
             base: 'ou=people,dc=example,dc=com'
             search: '(uid={0})'
          secondary-userbase:
             base: 'cn=users,dc=example,dc=com'
             search: '(uid={0})'
        username_attribute: uid
authz:
  ldap:
    http_enabled: true
    transport_enabled: true
    authorization_backend:
      type: ldap
      config:
        enable_ssl: true
        enable_start_tls: false
        enable_ssl_client_auth: false
        verify_hostnames: true
        hosts:
          - ldap.example.com:636
        bind_dn: cn=admin,dc=example,dc=com
        password: password
        users:
          primary-userbase:
             base: 'ou=people,dc=example,dc=com'
             search: '(uid={0})'
          secondary-userbase:
             base: 'cn=users,dc=example,dc=com'
             search: '(uid={0})'
        username_attribute: uid
        roles:
          primary-rolebase:
            base: 'ou=groups,dc=example,dc=com'
            search: '(uniqueMember={0})'
          secondary-rolebase:
            base: 'ou=othergroups,dc=example,dc=com'
            search: '(member={0})'
        userroleattribute: null
        userrolename: none
        rolename: cn
        resolve_nested_roles: true
```
