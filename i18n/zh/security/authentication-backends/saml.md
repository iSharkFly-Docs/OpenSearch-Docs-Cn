---
layout: default
title: SAML
parent: 身份验证后端
nav_order: 55
redirect_from:
  - /security/configuration/saml/
  - /security-plugin/configuration/saml/
---

# SAML

Security 插件支持通过 SAML 单点登录进行用户身份验证。Security 插件实现了 SAML 2.0 协议的 Web 浏览器 SSO 配置文件。

此配置文件适用于 Web 浏览器。它不是针对 Security 插件验证用户的通用方式，因此其主要用例是支持 OpenSearch Dashboards 单点登录。


## Docker 示例

我们提供了一个功能齐全的示例，可以帮助你了解如何将 SAML 与 OpenSearch Dashboards 一起使用。

1. 访问 demos 存储库的 [saml-demo 分支](https://github.com/opensearch-project/demos/tree/saml-demo)并将其下载到你选择的文件夹中。如果你不熟悉如何使用 GitHub，请参阅 [OpenSearch 入门指南](https://github.com/opensearch-project/demos/blob/main/ONBOARDING.md)获取说明。

1. 导航到 `demo` 文件夹：
   ```zsh
   $ cd <path-to-demos-folder>/demo
   ```

1. 根据需要查看以下文件：

   * `.env`：
     * 定义要使用的 OpenSearch 和 OpenSearch Dashboards 版本。默认是最新版本（{{site.opensearch_major_minor_version}}）。
     * 定义 2.12 及更高版本所需的 `OPENSEARCH_INITIAL_ADMIN_PASSWORD` 变量。
   * `./custom-config/opensearch_dashboards.yml`：包含默认 `opensearch_dashboards.yml` 文件的 SAML 设置。
   * `./custom-config/config.yml`：配置 SAML 身份验证。
   * `docker-compose.yml`：定义 OpenSearch 服务器节点、OpenSearch Dashboards 服务器节点和 SAML 服务器节点。
   * `./saml/config/authsources.php`：包含可由此 SAML 域验证的用户列表。

1. 从命令行运行：
   ```zsh
   $ docker-compose up.
   ```

1. 在 [http://localhost:5601](http://localhost:5601){:target='\_blank'} 访问 OpenSearch Dashboards。

1. 选择 `Log in with single sign-on`。这将重定向到 SAML 登录页面。

1. 使用 `./saml/config/authsources.php` 中定义的用户登录 OpenSearch Dashboards（例如 `user1`，密码为 `user1pass`）。

1. 登录后，请注意屏幕右上角显示的用户 ID 与 SAML 服务器的 `./saml/config/authsources.php` 中为用户定义的 `NameID` 属性相同（即 `user1` 对应 `saml-test`）。

1. 如果你想检查 SAML 服务器，请运行 `docker ps` 查找其容器 ID，然后运行 `docker exec -it <container-id> /bin/bash`。

   特别是，你可能会发现查看 `/var/www/simplesamlphp/config/` 和 `/var/www/simplesamlphp/metadata/` 目录的内容很有帮助。


## 激活 SAML

要使用 SAML 进行身份验证，你需要在 `config/opensearch-security/config.yml` 的 `authc` 部分配置相应的身份验证域。由于 SAML 仅在 HTTP 层上工作，你不需要任何 `authentication_backend`，可以将其设置为 `noop`。将本章中所有特定于 SAML 的配置选项放在 SAML HTTP 身份验证器的 `config` 部分：

```yml
authc:
  saml_auth_domain:
    http_enabled: true
    transport_enabled: false
    order: 1
    http_authenticator:
      type: saml
      challenge: true
      config:
        idp:
          metadata_file: okta.xml
          ...
    authentication_backend:
      type: noop
```

在 `config.yml` 中配置 SAML 后，你还必须[在 OpenSearch Dashboards 中激活它](#opensearch-dashboards-配置)。


## 运行多个身份验证域

我们建议添加至少一个其他身份验证域（如 LDAP 或内部用户数据库）以支持无需 SAML 即可对 OpenSearch 进行 API 访问。对于 OpenSearch Dashboards 和内部 OpenSearch Dashboards 服务器用户，你还必须添加另一个支持基本身份验证的身份验证域。此身份验证域应放在链中的第一位，并且 `challenge` 标志必须设置为 `false`：

```yml
authc:
  basic_internal_auth_domain:
    http_enabled: true
    transport_enabled: true
    order: 0
    http_authenticator:
      type: basic
      challenge: false
    authentication_backend:
      type: internal
  saml_auth_domain:
    http_enabled: true
    transport_enabled: false
    order: 1
    http_authenticator:
      type: saml
      challenge: true
      config:
        ...
    authentication_backend:
      type: noop
```


## 身份提供者元数据

SAML 身份提供者（IdP）提供描述 IdP 功能和配置的 SAML 2.0 元数据文件。Security 插件可以从 URL 或文件读取 IdP 元数据。你做出的选择取决于你的 IdP 和偏好。SAML 2.0 元数据文件是必需的。

名称 | 描述
:--- | :---
`idp.metadata_file` | IdP 的 SAML 2.0 元数据文件的路径。将元数据文件放在 OpenSearch 的 `config` 目录中。路径必须相对于 `config` 目录指定。如果未设置 `idp.metadata_url`，则为必需。
`idp.metadata_url` | IdP 的 SAML 2.0 元数据 URL。如果未设置 `idp.metadata_file`，则为必需。


## IdP 和服务提供者实体 ID

实体 ID 是 SAML 实体的全局唯一名称，可以是 IdP 或服务提供者（SP）。IdP 实体 ID 通常由你的 IdP 提供。SP 实体 ID 是 IdP 中配置的应用程序或客户端的名称。我们建议为 OpenSearch Dashboards 添加新应用程序，并使用 OpenSearch Dashboards 安装的 URL 作为 SP 实体 ID。

名称 | 描述
:--- | :---
`idp.entity_id` | IdP 的实体 ID。必需。
`sp.entity_id` | 服务提供者的实体 ID。必需。

## JWT 验证的时间差补偿

有时你可能会发现身份验证服务器和 OpenSearch 节点之间的时钟时间不完全同步。在这种情况下，即使只有几秒钟的差异，发出或接收 JSON Web Token（JWT）的系统可能会尝试验证 `nbf`（不早于）和 `exp`（过期）声明，并由于时间差异而无法验证用户身份。

默认情况下，OpenSearch Security 允许 30 秒的窗口来补偿服务器时钟时间之间可能的不对齐。要为此功能设置自定义值并覆盖默认值，你可以在 `config.yml` 中添加 `jwt_clock_skew_tolerance_seconds` 设置。

```yml
http_authenticator:
  type: saml
  challenge: true
  config:
    idp:
      metadata_file: okta.xml
    jwt_clock_skew_tolerance_seconds: 20
```

## OpenSearch Dashboards 设置

Web 浏览器 SSO 配置文件通过 HTTP GET 或 POST 交换信息。例如，在你登录 IdP 后，它会向 OpenSearch Dashboards 发送包含 SAML 响应的 HTTP POST。你必须配置 HTTP 请求发送到的 OpenSearch Dashboards 安装的基本 URL。

名称 | 描述
:--- | :---
`kibana_url` | OpenSearch Dashboards 基本 URL。必需。


## 用户名和角色属性

主题（例如用户名）通常存储在 SAML 响应的 `NameID` 元素中：

```
<saml2:Subject>
  <saml2:NameID>admin</saml2:NameID>
  ...
</saml2:Subject>
```

如果你的 IdP 符合 SAML 2.0 规范，则不需要设置任何特殊内容。如果你的 IdP 使用不同的元素名称，你也可以显式指定其名称。

角色属性是可选的。但是，大多数 IdP 可以配置为在 SAML 断言中添加角色。如果存在，你可以在[角色映射]({{site.url}}{{site.baseurl}}/security/access-control/index/#concepts)中使用这些角色：

```
<saml2:Attribute Name='Role'>
  <saml2:AttributeValue >Everyone</saml2:AttributeValue>
  <saml2:AttributeValue >Admins</saml2:AttributeValue>
</saml2:Attribute>
```

如果你想从 SAML 响应中提取角色，你需要指定包含角色的元素名称。

名称 | 描述
:--- | :---
`subject_key` | SAML 响应中存储主题的属性。可选。如果未配置，则使用 `NameID` 属性。
`roles_key` | SAML 响应中存储角色的属性。可选。如果未配置，则不使用角色。


## 请求签名

从 Security 插件到 IdP 的请求可以选择性地签名。使用以下设置配置请求签名。

名称 | 描述
:--- | :---
`sp.signature_private_key` | 用于签署请求或解码加密断言的私钥。可选。设置 `private_key_filepath` 时不能使用。
`sp.signature_private_key_password` | 私钥的密码（如果有）。
`sp.signature_private_key_filepath` | 私钥的路径。文件必须放在 OpenSearch `config` 目录下，路径必须相对于该目录指定。
`sp.signature_algorithm` | 用于签署请求的算法。有关可能的值，请参阅下表。

私钥必须采用 PKCS#8 格式。如果你想使用加密密钥，它必须使用 PKCS#12 兼容算法（3DES）加密。

Security 插件支持以下签名算法。

算法 | 值
:--- | :---
DSA_SHA1 | http://www.w3.org/2000/09/xmldsig#dsa-sha1;
RSA_SHA1 | http://www.w3.org/2000/09/xmldsig#rsa-sha1;
RSA_SHA256 | http://www.w3.org/2001/04/xmldsig-more#rsa-sha256;
RSA_SHA384 | http://www.w3.org/2001/04/xmldsig-more#rsa-sha384;
RSA_SHA512 | http://www.w3.org/2001/04/xmldsig-more#rsa-sha512;


## 注销

通常，IdP 在其 SAML 2.0 元数据中提供有关其各自注销 URL 的信息。如果是这种情况，Security 插件使用它们在 OpenSearch Dashboards 中呈现正确的注销链接。如果你的 IdP 不支持显式注销，你可以在用户再次访问 OpenSearch Dashboards 时强制重新登录。

名称 | 描述
:--- | :---
`sp.forceAuthn` | 即使用户与 IdP 有活动会话，也强制重新登录。

目前，Security 插件仅支持 `HTTP-Redirect` 注销绑定。确保在你的 IdP 中正确配置。


## 交换密钥设置

与其他协议不同，SAML 不适用于在每个请求中交换用户凭据。Security 插件将 SAML 响应交换为存储已验证用户属性的轻量级 JWT。此令牌由你选择的交换密钥签名。请注意，当你更改此密钥时，所有使用它签名的令牌会立即失效。

名称 | 描述
:--- | :---
`exchange_key` | 用于签署令牌的密钥。算法是 HMACSHA512，因此我们建议使用 64 个字符，例如 `9a2h8ajasdfhsdiydfn7dtd6d5ashsd89a2h8ajasdHhsdiyLfn7dtd6d5ashsdI`。确保为 `exchange_key` 输入值，否则将返回错误。



## TLS 设置

如果你从 URL 加载 IdP 元数据，我们建议使用 SSL/TLS。如果你使用 Okta 或 Auth0 等使用受信任证书的外部 IdP，通常不需要配置任何内容。如果你自己托管 IdP 并使用自己的根 CA，你可以按以下方式自定义 TLS 设置。这些设置仅用于通过 HTTPS 加载 SAML 元数据。

名称 | 描述
:--- | :---
`idp.enable_ssl` | 是否启用自定义 TLS 配置。默认为 false（使用 JDK 设置）。
`idp.verify_hostnames` | 是否验证服务器 TLS 证书的主机名。

示例：

```yml
authc:
  saml_auth_domain:
    http_enabled: true
    transport_enabled: false
    order: 1
    http_authenticator:
      type: saml
      challenge: true
      config:
        idp:
          enable_ssl: true
          verify_hostnames: true
          ...
    authentication_backend:
      type: noop
```


### 证书验证

通过设置以下配置选项**之一**来配置用于验证 IdP TLS 证书的根 CA：

```yml
config:
  idp:
    pemtrustedcas_filepath: path/to/trusted_cas.pem
```

```yml
config:
  idp:
    pemtrustedcas_content: |-
      MIID/jCCAuagAwIBAgIBATANBgkqhkiG9w0BAQUFADCBjzETMBEGCgmSJomT8ixk
      ARkWA2NvbTEXMBUGCgmSJomT8ixkARkWB2V4YW1wbGUxGTAXBgNVBAoMEEV4YW1w
      bGUgQ29tIEluYy4xITAfBgNVBAsMGEV4YW1wbGUgQ29tIEluYy4gUm9vdCBDQTEh
      ...
```

名称 | 描述
:--- | :---
`idp.pemtrustedcas_filepath` | 包含 IdP 根 CA 的 PEM 文件的路径。文件必须放在 OpenSearch `config` 目录下，你必须相对于该目录指定路径。
`idp.pemtrustedcas_content` | IdP 服务器的根 CA 内容。设置 `pemtrustedcas_filepath` 时不能使用。


### 客户端身份验证

Security 插件可以在获取 IdP 元数据时使用 TLS 客户端身份验证。如果启用，Security 插件会为每个元数据请求向 IdP 发送 TLS 客户端证书。使用以下密钥配置客户端身份验证。

名称 | 描述
:--- | :---
`idp.enable_ssl_client_auth` | 是否向 IdP 服务器发送客户端证书。默认为 false。
`idp.pemcert_filepath` | 包含客户端证书的 PEM 文件的路径。文件必须放在 OpenSearch `config` 目录下，路径必须相对于 `config` 目录指定。
`idp.pemcert_content` | 客户端证书的内容。设置 `pemcert_filepath` 时不能使用。
`idp.pemkey_filepath` | 客户端证书私钥的路径。文件必须放在 OpenSearch `config` 目录下，路径必须相对于 `config` 目录指定。
`idp.pemkey_content` | 证书私钥的内容。设置 `pemkey_filepath` 时不能使用。
`idp.pemkey_password` | 私钥的密码（如果有）。


### 启用的密码套件和协议

你可以限制 IdP 连接允许的密码套件和 TLS 协议。例如，你可以只启用强密码套件并将 TLS 版本限制为最新版本。

名称 | 描述
:--- | :---
`idp.enabled_ssl_ciphers` | 启用的 TLS 密码套件数组。仅支持 Java 格式。
`idp.enabled_ssl_protocols` | 启用的 TLS 协议数组。仅支持 Java 格式。


## 最小配置示例
以下示例显示了最小配置：

```yml
authc:
  saml_auth_domain:
    http_enabled: true
    transport_enabled: false
    order: 1
    http_authenticator:
      type: saml
      challenge: true
      config:
        idp:
          metadata_file: metadata.xml
          entity_id: http://idp.example.com/
        sp:
          entity_id: https://opensearch-dashboards.example.com
        kibana_url: https://opensearch-dashboards.example.com:5601/
        roles_key: Role
        exchange_key: 'peuvgOLrjzuhXf ...'
    authentication_backend:
      type: noop
```

## OpenSearch Dashboards 配置

由于大多数特定于 SAML 的配置是在 Security 插件中完成的，只需通过将以下内容添加到 `opensearch_dashboards.yml` 来激活 SAML：

```yml
opensearch_security.auth.type: "saml"
```

此外，你必须将用于验证 SAML 断言的 OpenSearch Dashboards 端点添加到允许列表：

```yml
server.xsrf.allowlist: ["/_opendistro/_security/saml/acs"]
```

如果你使用注销 POST 绑定，你还需要将注销端点添加到允许列表：

```yml
server.xsrf.allowlist: ["/_opendistro/_security/saml/acs", "/_opendistro/_security/saml/logout"]
```

要在 Dashboards 登录窗口中包含 SAML 与其他身份验证类型，请参阅[配置登录选项]({{site.url}}{{site.baseurl}}/security/configuration/multi-auth/)。
{: .note }

#### 使用附加 cookie 进行会话管理

为了改进会话管理——特别是对于分配了多个角色的用户——Dashboards 提供了一个选项，可以将 cookie 负载拆分为多个 cookie，然后在接收时重新组合负载。这可以帮助防止较大的 SAML 断言超过每个 cookie 的大小限制。以下示例中的两个设置允许你为附加 cookie 设置前缀名称并指定它们的数量。它们被添加到 `opensearch_dashboards.yml` 文件中。默认的附加 cookie 数量是三个：

```yml
opensearch_security.saml.extra_storage.cookie_prefix: security_authentication_saml
opensearch_security.saml.extra_storage.additional_cookies: 3
```

请注意，减少附加 cookie 的数量可能会导致更改前使用的一些 cookie 停止工作。我们建议建立固定数量的附加 cookie，之后不要更改配置。

如果来自 IdP 的 ID 令牌特别大，OpenSearch 可能会抛出服务器日志身份验证错误，表明 HTTP 头太大。在这种情况下，你可以增加 `opensearch.yml` 文件中 `http.max_header_size` 设置的值。
{: .tip }

### IdP 发起的 SSO

要使用 IdP 发起的 SSO，请将 IdP 的断言消费者服务端点设置为：

```
/_opendistro/_security/saml/acs/idpinitiated
```

然后将此端点添加到 `opensearch_dashboards.yml` 中的 `server.xsrf.allowlist`：

```yml
server.xsrf.allowlist: ["/_opendistro/_security/saml/acs/idpinitiated", "/_opendistro/_security/saml/acs", "/_opendistro/_security/saml/logout"]
```
