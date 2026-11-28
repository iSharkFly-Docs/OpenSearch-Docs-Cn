---
layout: default
title: OpenID Connect
parent: 身份验证后端
nav_order: 50
redirect_from:
  - /security-plugin/configuration/openid-connect/
---

# OpenID Connect

Security 插件可以与使用 OpenID Connect 标准的身份提供者集成。此功能启用以下内容：

* 自动配置

  将 Security 插件指向身份提供者（IdP）的元数据，插件将使用该数据进行配置。

* 自动密钥获取

  Security 插件自动从 IdP 的 JSON Web Key Set（JWKS）端点检索用于验证 JSON Web Tokens（JWTs）的公钥。你不必在 `config.yml` 中配置密钥或共享密钥。

* 密钥滚动

  你可以直接在 IdP 中更改用于签署 JWT 的密钥。如果 Security 插件检测到未知密钥，它会尝试从 IdP 检索它。此滚动对用户是透明的。

* OpenSearch Dashboards 作为单点登录或作为 Dashboards 登录窗口中多种身份验证类型之一的选项。


## 配置 OpenID Connect 集成

要与 OpenID IdP 集成，请设置身份验证域并选择 `openid` 作为 HTTP 身份验证类型。JWT 已经包含验证请求所需的所有信息，因此将 `challenge` 设置为 `false`，将 `authentication_backend` 设置为 `noop`。

这是最小配置：

```yml
openid_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 0
  http_authenticator:
    type: openid
    challenge: false
    config:
      subject_key: preferred_username
      roles_key: roles
      openid_connect_url: https://keycloak.example.com:8080/auth/realms/master/.well-known/openid-configuration
  authentication_backend:
    type: noop
```

下表显示了配置参数。

名称 | 描述
:--- | :---
`openid_connect_url` | IdP 的 URL，Security 插件可以在其中找到 OpenID Connect 元数据/配置设置。此 URL 因 IdP 而异。使用 OpenID Connect 作为后端时为必需。
`jwt_header` | 存储令牌的 HTTP 头。通常是带有 `Bearer` 模式的 `Authorization` 头：`Authorization: Bearer <token>`。可选。默认为 `Authorization`。
`jwt_url_parameter` | 如果令牌不是在 HTTP 头中传输，而是作为 URL 参数传输，请在此处定义参数的名称。可选。
`subject_key` | JSON 负载中存储用户名的键。如果未定义，则使用[主题](https://tools.ietf.org/html/rfc7519#section-4.1.2)注册声明。大多数 IdP 提供者使用 `preferred_username` 声明。可选。
`roles_key` | JSON 负载中存储用户角色的键。此键的值必须是逗号分隔的角色列表。仅当你想在 JWT 中使用角色时才需要。


## OpenID Connect URL

OpenID Connect 为集成目的指定了各种端点。最重要的端点是 `well-known`，它列出了 Security 插件的端点和其他配置选项。

URL 因 IdP 而异，但通常以 `/.well-known/openid-configuration` 结尾。

Keycloak 示例：

```
http(s)://<server>:<port>/auth/realms/<realm>/.well-known/openid-configuration
```

Security 插件需要的主要信息是 `jwks_uri`。此 URI 指定 IdP 的 JWKS 格式公钥的位置。例如：

```
jwks_uri: "https://keycloak.example.com:8080/auth/realms/master/protocol/openid-connect/certs"
```

```
{
   keys:[
      {
         kid:"V-diposfUJIk5jDBFi_QRouiVinG5PowskcSWy5EuCo",
         kty:"RSA",
         alg:"RS256",
         use:"sig",
         n:"rI8aUrAcI_auAdF10KUopDOmEFa4qlUUaNoTER90XXWADtKne6VsYoD3ZnHGFXvPkRAQLM5d65ScBzWungcbLwZGWtWf5T2NzQj0wDyquMRwwIAsFDFtAZWkXRfXeXrFY0irYUS9rIJDafyMRvBbSz1FwWG7RTQkILkwiC4B8W1KdS5d9EZ8JPhrXvPMvW509g0GhLlkBSbPBeRSUlAS2Kk6nY5i3m6fi1H9CP3Y_X-TzOjOTsxQA_1pdP5uubXPUh5YfJihXcgewO9XXiqGDuQn6wZ3hrF6HTlhNWGcSyQPKh1gEcmXWQlRENZMvYET-BuJEE7eKyM5vRhjNoYR3w",
         e:"AQAB"
      }
   ]
}
```

有关 IdP 端点的更多信息，请参阅以下内容：

- [Okta](https://developer.okta.com/docs/api/resources/oidc#well-knownopenid-configuration)
- [Keycloak](https://www.keycloak.org/docs/latest/securing_apps/index.html#other-openid-connect-libraries)
- [Auth0](https://auth0.com/docs/protocols/oidc/openid-connect-discovery)
- [Connect2ID](https://connect2id.com/products/server/docs/api/discovery)
- [Salesforce](https://help.salesforce.com/articleView?id=remoteaccess_using_openid_discovery_endpoint.htm&type=5)
- [IBM OpenID Connect](https://www.ibm.com/support/knowledgecenter/en/SSEQTP_8.5.5/com.ibm.websphere.wlp.doc/ae/rwlp_oidc_endpoint_urls.html)


## JWT 验证的时间差补偿

有时你可能会发现身份验证服务器和 OpenSearch 节点之间的时钟时间不完全同步。在这种情况下，即使只有几秒钟的差异，发出或接收 JWT 的系统可能会尝试验证 `nbf`（不早于）和 `exp`（过期）声明，并由于时间差异而无法验证用户身份。

默认情况下，Security 允许 30 秒的窗口来补偿服务器时钟时间之间可能的不对齐。要为此功能设置自定义值并覆盖默认值，你可以在 `config.yml` 中添加 `jwt_clock_skew_tolerance_seconds` 设置：

```yml
http_authenticator:
  type: openid
  challenge: false
  config:
    subject_key: preferred_username
    roles_key: roles
    openid_connect_url: https://keycloak.example.com:8080/auth/realms/master/.well-known/openid-configuration
    jwt_clock_skew_tolerance_seconds: 20
```


## 获取公钥

当 IdP 生成并签署 JWT 时，它必须将密钥的 ID 添加到 JWT 头中。例如：

```
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "V-diposfUJIk5jDBFi_QRouiVinG5PowskcSWy5EuCo"
}
```

根据 [OpenID Connect 规范](https://openid.net/specs/openid-connect-messages-1_0-20.html)，`kid`（密钥 ID）是必需的。如果 IdP 未能将 `kid` 字段添加到 JWT，令牌验证将不起作用。

如果 Security 插件收到带有未知 `kid` 的 JWT，它会访问 IdP 的 `jwks_uri` 并检索所有可用的有效密钥。这些密钥会被使用和缓存，直到通过检索另一个未知密钥 ID 触发刷新。


## 密钥滚动和多个公钥

Security 插件可以同时维护多个有效的公钥。OpenID 规范不允许公钥有有效期，因此密钥在从 IdP 中的有效密钥列表中删除并刷新有效密钥列表之前一直有效。

如果你想在 IdP 中滚动密钥，请遵循以下最佳实践：

- 在 IdP 中创建新的密钥对，并赋予新密钥比当前使用的密钥更高的优先级。

  你的 IdP 将使用此新密钥而不是旧密钥。

- 当新 `kid` 首次出现在 JWT 中时，Security 插件会刷新密钥列表。

  此时，旧密钥和新密钥都是有效的。使用旧密钥签名的令牌也仍然有效。

- 当使用此密钥签名的最后一个 JWT 超时后，可以从 IdP 中删除旧密钥。

如果你必须立即更改公钥，你也可以先删除旧密钥，然后创建新密钥。在这种情况下，所有使用旧密钥签名的 JWT 会立即失效。


## TLS 设置

为了防止中间人攻击，你应该使用 TLS 保护 Security 插件和 IdP 之间的连接。


### 启用 TLS

使用以下参数启用用于连接到 IdP 的 TLS：

```yml
config:
  openid_connect_idp:
    enable_ssl: <true|false>
    verify_hostnames: <true|false>
```

名称 | 描述
:--- | :---
`enable_ssl` | 是否使用 TLS。默认为 false。
`verify_hostnames` | 是否验证 IdP 的 TLS 证书的主机名。默认为 true。


### 证书验证

要验证 IdP 的 TLS 证书，请配置 IdP 根 CA 的路径或根证书的内容：

```yml
config:
  openid_connect_idp:
    enable_ssl: true
    pemtrustedcas_filepath: /full/path/to/trusted_cas.pem
```

```yml
config:
  openid_connect_idp:
    enable_ssl: true
    pemtrustedcas_content: |-
      MIID/jCCAuagAwIBAgIBATANBgkqhkiG9w0BAQUFADCBjzETMBEGCgmSJomT8ixk
      ARkWA2NvbTEXMBUGCgmSJomT8ixkARkWB2V4YW1wbGUxGTAXBgNVBAoMEEV4YW1w
      bGUgQ29tIEluYy4xITAfBgNVBAsMGEV4YW1wbGUgQ29tIEluYy4gUm9vdCBDQTEh
      ...
```


| 名称 | 描述 |
| :--- | :--- |
| `pemtrustedcas_filepath` | 包含 IdP 根 CA 的 PEM 文件的绝对路径。 |
| `pemtrustedcas_content` | IdP 的根 CA 内容。设置 `pemtrustedcas_filepath` 时不能使用。 |


### TLS 客户端身份验证

要使用 TLS 客户端身份验证，请配置 Security 插件应发送用于 TLS 客户端身份验证的 PEM 证书和私钥（或其内容）：

```yml
config:
  openid_connect_idp:
    enable_ssl: true
    pemkey_filepath: /full/path/to/private.key.pem
    pemkey_password: private_key_password
    pemcert_filepath: /full/path/to/certificate.pem
```

```yml
config:
  openid_connect_idp:
    enable_ssl: true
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
`enable_ssl_client_auth` | 是否向 IdP 服务器发送客户端证书。默认为 false。
`pemcert_filepath` | 客户端证书的绝对路径。
`pemcert_content` | 客户端证书的内容。设置 `pemcert_filepath` 时不能使用。
`pemkey_filepath` | 包含客户端证书私钥的文件的绝对路径。
`pemkey_content` | 客户端证书私钥的内容。设置 `pemkey_filepath` 时不能使用。
`pemkey_password` | 私钥的密码（如果有）。


### 启用的密码套件和协议

你可以使用以下密钥限制允许的密码套件和 TLS 协议。

名称 | 描述
:--- | :---
`enabled_ssl_ciphers` | 数组。启用的 TLS 密码套件。仅支持 Java 格式。
`enabled_ssl_protocols` | 数组。启用的 TLS 协议。仅支持 Java 格式。


## （高级）DoS 保护

为了帮助防御拒绝服务（DoS）攻击，Security 插件仅允许在特定时间段内有最大数量的新密钥 ID。如果新密钥 ID 的数量超过此阈值，Security 插件将返回 HTTP 状态码 503（服务不可用）并拒绝查询 IdP。默认情况下，Security 插件不允许在 10 秒内超过 10 个未知密钥 ID。下表显示了如何修改这些设置。

名称 | 描述
:--- | :---
`refresh_rate_limit_count` | 时间范围内未知密钥 ID 的最大数量。默认为 10。
`refresh_rate_limit_time_window_ms` | 检查未知密钥 ID 最大数量时使用的时间范围（以毫秒为单位）。默认为 10000（10 秒）。


## OpenSearch Dashboards 单点登录

通过将以下内容添加到 `opensearch_dashboards.yml` 来激活 OpenID Connect：

```
opensearch_security.auth.type: "openid"
```


### 配置

OpenID Connect 提供者通常以 JSON 格式在*元数据 URL* 下发布其配置。因此，大多数设置可以自动获取，所以 OpenSearch Dashboards 配置变得最小化。最重要的设置如下：

- [Connect URL](#openid-connect-url)
- 客户端 ID

  每个 IdP 可以托管具有不同设置和身份验证协议的多个客户端（有时称为应用程序）。启用 OpenID Connect 时，你应该在 IdP 中为 OpenSearch Dashboards 创建一个新客户端。客户端 ID 唯一标识 OpenSearch Dashboards。

- 客户端密钥

  除了 ID 之外，每个客户端还分配有一个客户端密钥。客户端密钥通常在创建客户端时生成。应用程序只有在提供客户端密钥时才能获取身份令牌。你可以在 IdP 上客户端的设置中找到此密钥。


### 配置设置

名称 | 描述
:--- | :---
`opensearch_security.openid.connect_url` | IdP 发布 OpenID 元数据的 URL。必需。
`opensearch_security.openid.client_id` | 在 IdP 中配置的 OpenID Connect 客户端的 ID。必需。
`opensearch_security.openid.client_secret` | 在 IdP 中配置的 OpenID Connect 客户端的客户端密钥。必需。
`opensearch_security.openid.scope` | IdP 发出的[身份令牌范围](https://openid.net/specs/openid-connect-messages-1_0-20.html#scopes)。可选。默认为 `openid profile email address phone`。
`opensearch_security.openid.header` | JWT 令牌的 HTTP 头名称。可选。默认为 `Authorization`。
`opensearch_security.openid.logout_url` | IdP 的注销 URL。可选。仅当 IdP 未在其元数据中发布注销 URL 时才需要。
`opensearch_security.openid.base_redirect_url` | 将发送到 IdP 的重定向 URL 的基础。可选。仅当 OpenSearch Dashboards 位于反向代理后面时才需要，在这种情况下，它应与 `opensearch_dashboards.yml` 中的 `server.host` 和 `server.port` 不同。
`opensearch_security.openid.trust_dynamic_headers` | 从反向代理 HTTP 头（`X-Forwarded-Host` / `X-Forwarded-Proto`）计算 `base_redirect_url`。可选。默认为 `false`。
`opensearch_security.openid.root_ca` | IdP 证书可以匹配或链接到的根 CA（PEM 格式）的路径。可选。
`opensearch_security.openid.certificate` | 从 IdP 获取端点时用于 mTLS 的证书链（PEM 格式）。可选。
`opensearch_security.openid.private_key` | 从 IdP 获取端点时用于 mTLS 的私钥（PEM 格式）。可选。
`opensearch_security.openid.passphrase` | 用于单个 `private_key` 或 `pfx` 的密码短语。可选。
`opensearch_security.openid.pfx` | 从 IdP 获取端点时用于 mTLS 的 PFX 或 PKCS12 编码的私钥和证书链。是 `certificate` 和 `private_key` 的替代方案。可选。
`opensearch_security.openid.verify_hostnames` | 是否验证 IdP 的 TLS 证书的主机名。默认为 `true`。可选。


### 配置示例

```yml
# 启用 OpenID 身份验证
opensearch_security.auth.type: "openid"

# IdP 元数据端点
opensearch_security.openid.connect_url: "http://keycloak.example.com:8080/auth/realms/master/.well-known/openid-configuration"

# IdP 中 OpenID Connect 客户端的 ID
opensearch_security.openid.client_id: "opensearch-dashboards-sso"

# OpenID Connect 客户端的客户端密钥
opensearch_security.openid.client_secret: "a59c51f5-f052-4740-a3b0-e14ba355b520"

# 从 IdP 获取端点的 mTLS 选项
opensearch_security.openid.root_ca: /usr/share/opensearch-dashboards/config/certs/ca.pem
opensearch_security.openid.certificate: /usr/share/opensearch-dashboards/config/certs/cert.pem
opensearch_security.openid.private_key: /usr/share/opensearch-dashboards/config/certs/key.pem

# 使用 HTTPS 而不是 HTTP
opensearch.url: "https://<hostname>.com:<http port>"

# 配置 OpenSearch Dashboards 内部服务器用户
opensearch.username: "kibanaserver"
opensearch.password: "kibanaserver"

# 使用自签名演示证书时禁用 SSL 验证
opensearch.ssl.verificationMode: none

# 允许列表基本头和多租户头
opensearch.requestHeadersAllowlist: ["Authorization", "security_tenant"]
```

要在 Dashboards 登录窗口中包含 OpenID Connect 与其他身份验证类型，请参阅[配置登录选项]({{site.url}}{{site.baseurl}}/security/configuration/multi-auth/)。
{: .note } 


#### 使用附加 cookie 进行会话管理

为了改进会话管理——特别是对于分配了多个角色的用户——Dashboards 提供了一个选项，可以将 cookie 负载拆分为多个 cookie，然后在接收时重新组合负载。这可以帮助防止较大的 OpenID Connect 断言超过每个 cookie 的大小限制。以下示例中的两个设置允许你为附加 cookie 设置前缀名称并指定它们的数量。它们被添加到 `opensearch_dashboards.yml` 文件中。默认的附加 cookie 数量是三个：

```yml
opensearch_security.openid.extra_storage.cookie_prefix: security_authentication_oidc
opensearch_security.openid.extra_storage.additional_cookies: 3
```

请注意，减少附加 cookie 的数量可能会导致更改前使用的一些 cookie 停止工作。我们建议建立固定数量的附加 cookie，之后不要更改配置。

如果来自 IdP 的 ID 令牌特别大，OpenSearch 可能会抛出服务器日志身份验证错误，表明 HTTP 头太大。在这种情况下，你可以增加 `opensearch.yml` 文件中 `http.max_header_size` 设置的值。
{: .tip }


### OpenSearch 安全配置

由于 OpenSearch Dashboards 要求内部 OpenSearch Dashboards 服务器用户可以通过 HTTP 基本身份验证进行身份验证，因此你必须配置两个身份验证域。对于 OpenID Connect，HTTP 基本域必须放在链中的第一位。确保将 challenge 标志设置为 `false`。

在 `config.yml` 中修改并应用以下示例设置：

```yml
basic_internal_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 0
  http_authenticator:
    type: basic
    challenge: false
  authentication_backend:
    type: internal
openid_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 1
  http_authenticator:
    type: openid
    challenge: false
    config:
      subject_key: preferred_username
      roles_key: roles
      openid_connect_url: https://keycloak.example.com:8080/auth/realms/master/.well-known/openid-configuration
  authentication_backend:
    type: noop
```
