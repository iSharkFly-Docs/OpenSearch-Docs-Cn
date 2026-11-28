---
layout: default
title: JSON Web Token
parent: 身份验证后端
nav_order: 47
redirect_from:
---


# JSON Web Token

JSON Web Token（JWT）是基于 JSON 的访问令牌，用于断言一个或多个声明。它们通常用于实现单点登录（SSO）解决方案，属于基于令牌的身份验证系统类别。JWT 的基本信息传输和身份验证生命周期在以下步骤中描述：

1. 用户通过提供凭据（例如，用户名和密码）登录身份验证服务器。
2. 身份验证服务器验证凭据。
3. 身份验证服务器创建访问令牌并对其签名。
4. 身份验证服务器将令牌返回给用户。
5. 用户存储访问令牌。
6. 用户在每次请求要使用的服务时一起发送访问令牌。
7. 服务验证令牌并授予或拒绝访问。
8. 获得授权后，用户可以访问直到令牌的过期时间。过期时间通常由发行者在令牌的有效负载中设置。

JWT 是自包含的，意味着它携带验证用户所需的所有信息。令牌是 base64 编码的签名 JSON 对象。


## JWT 元素

JWT 由三部分组成：

* 头部
* 有效负载
* 签名


### 头部

头部包含有关正在使用的签名机制的信息，包括用于编码令牌的算法。以下示例显示了头部的典型属性和值：

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

在这种情况下，头部声明消息是使用哈希算法 HMAC-SHA256 签名的。


### 有效负载

JWT 的有效负载包含 [JWT 声明](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-token-claims)。声明是关于令牌用户的一条信息，用作唯一标识符。这使得令牌发行者可以验证身份。声明是名称-值对，有效负载通常包含多个声明。虽然添加声明的选项很多，但最好避免添加太多而使有效负载过大，这会违背 JWT 紧凑的目的。

有三种类型的声明：

* [注册声明](https://www.iana.org/assignments/jwt/jwt.xhtml#claims)由 JWT 规范定义，包含一组具有保留名称的标准声明。这些声明的一些示例包括令牌发行者（iss）、过期时间（exp）和主题（sub）。
* 另一方面，公共声明是由共享令牌的双方自行定义的。它们可以包含任意信息，例如用户名和用户角色。作为预防措施，规范建议要么注册名称，要么至少确保名称与其他声明[不冲突](https://www.rfc-editor.org/rfc/rfc7519#section-4.2)。
* 私有声明提供了另一种将自定义信息分配给有效负载的选项：例如，电子邮件地址。因此，它们也被称为_自定义_声明。共享令牌的双方必须就其使用达成一致，因为它们既不被视为注册声明也不被视为公共声明。

以下示例将这些 JSON 属性显示为名称-值对：

```json
{
  "iss": "example.com",
  "exp": 1300819380,
  "name": "John Doe",
  "roles": "admin, devops"
}
```

### 签名

令牌的发行者通过对 base64 编码的头部和有效负载应用加密哈希函数来生成令牌的签名。接收 JWT 的客户端在传输的最后一步解密并验证此签名。

这三部分——头部、有效负载和签名——使用句点连接形成完整的 JWT：

```
encoded = base64UrlEncode(header) + "." + base64UrlEncode(payload)
signature = HMACSHA256(encoded, 'secretkey');
jwt = encoded + "." + base64UrlEncode(signature)
```

示例：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJsb2dnZWRJbkFzIjoiYWRtaW4iLCJpYXQiOjE0MjI3Nzk2Mzh9.gzSraSYS8EXBxLN_oWnFSRgCzcmJmMjLiuyu5CSpyHI
```


## 配置 JWT

如果你将 JWT 用作唯一的身份验证方法，请通过将 `plugins.security.cache.ttl_minutes` 属性设置为 `0` 来禁用用户缓存。有关此属性的更多信息，请参阅 [opensearch.yml]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#opensearchyml)。
{: .important }

设置身份验证域并选择 `jwt` 作为 HTTP 身份验证类型。由于令牌已经包含验证请求所需的所有信息，`challenge` 必须设置为 `false`，`authentication_backend` 必须设置为 `noop`：

```yml
jwt_auth_domain:
  http_enabled: true
  transport_enabled: true
  order: 0
  http_authenticator:
    type: jwt
    challenge: false
    config:
      signing_key: "base64 encoded key"
      jwt_header: "Authorization"
      jwt_url_parameter: null
      subject_key: null
      roles_key: null
      required_audience: null
      required_issuer: null
      jwt_clock_skew_tolerance_seconds: 20
  authentication_backend:
    type: noop
```

下表列出了配置参数。

名称 | 描述
:--- | :---
`signing_key` | 验证令牌时使用的签名密钥。如果你使用对称密钥算法，它是 base64 编码的共享密钥。如果你使用非对称算法，它包含公钥。
`jwt_header` | 传输令牌的 HTTP 头。这通常是带有 `Bearer` 模式的 `Authorization` 头，`Authorization: Bearer <token>`。默认为 `Authorization`。将此字段替换为 `Authorization` 以外的值会阻止审计日志正确地从审计消息中编辑 JWT 头。建议用户在使用 JWT 进行审计日志记录时仅使用 `Authorization`。
`jwt_url_parameter` | 如果令牌不是在 HTTP 头中传输而是作为 URL 参数传输，请在此处定义参数名称。
`subject_key` | 存储用户名的 JSON 有效负载中的键。如果未设置，则使用[主题](https://tools.ietf.org/html/rfc7519#section-4.1.2)注册声明。
`roles_key` | 存储用户角色的 JSON 有效负载中的键。此键的值必须是以逗号分隔的角色列表。
`required_audience` | JWT 必须指定的受众名称。这对应于 [JWT 的 `aud` 声明](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.3)。
`required_issuer` | 存储在 JSON 有效负载中的 JWT 目标发行者。这对应于 [JWT 的 `iss` 声明](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.1)。
`jwt_clock_skew_tolerance_seconds` | 设置一个时间窗口（以秒为单位），以补偿 JWT 身份验证服务器和 OpenSearch 节点时钟时间之间的任何差异，从而防止由于不对齐而导致的身份验证失败。Security 默认设置为 30 秒。使用此设置应用自定义值。

因为 JWT 是自包含的且用户在 HTTP 级别进行身份验证，所以不需要额外的 `authentication_backend`。将此值设置为 `noop`。


### 对称密钥算法：HMAC

基于哈希的消息身份验证码（HMAC）是一组算法，提供了一种通过共享密钥签署消息的方法。密钥在身份验证服务器和 Security 插件之间共享。它必须作为 base64 编码的值在 `signing_key` 设置中配置：

```yml
jwt_auth_domain:
  ...
    config:
      signing_key: "a3M5MjEwamRqOTAxOTJqZDE="
      ...
```


### 非对称密钥算法：RSA 和 ECDSA

RSA 和 ECDSA 是非对称加密和数字签名算法，使用公钥/私钥对来签署和验证令牌。这意味着它们使用私钥签署令牌，而 Security 插件只需要知道公钥即可验证它。

因为你无法使用公钥发行新令牌——而且你可以对令牌的创建者做出有效假设——RSA 和 ECDSA 被认为比 HMAC 更安全。

要使用 RS256，你只需要在 JWT 配置中将（非 base64 编码的）公共 RSA 密钥配置为 `signing_key`：

```yml
jwt_auth_domain:
  ...
    config:
      signing_key: |-
        -----BEGIN PUBLIC KEY-----
        MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQK...
        -----END PUBLIC KEY-----
      ...
```

Security 插件自动检测算法（RSA/ECDSA）。如有必要，你可以将密钥分成多行。


### HTTP 请求的 Bearer 身份验证

在 HTTP 请求中传输 JWT 最常见的方式是将其作为带有 bearer 身份验证模式的 HTTP 头添加：

```
Authorization: Bearer <JWT>
```

头的默认名称是 `Authorization`。如果你的身份验证服务器或代理需要，你也可以使用 `jwt_header` 配置键使用不同的 HTTP 头名称。

与 HTTP 基本身份验证一样，在 HTTP 请求中传输 JWT 时，你应该使用 HTTPS 而不是 HTTP。


### HTTP 请求的 URL 参数

虽然在 HTTP 请求中传输 JWT 最常见的方式是使用头字段，但 Security 插件也支持参数。使用以下键配置 `GET` 参数的名称：

```yml
    config:
      signing_key: ...
      jwt_url_parameter: "parameter_name"
      subject_key: ...
      roles_key: ...
```

与 HTTP 基本身份验证一样，你应该使用 HTTPS 而不是 HTTP。


### 经过验证的注册声明

以下注册声明会自动验证：

* "iat"（签发时间）声明
* "nbf"（不早于）声明
* "exp"（过期时间）声明


### 支持的格式和算法

Security 插件支持使用所有标准算法进行数字签名的紧凑 JWT：

```
HS256: 使用 SHA-256 的 HMAC
HS384: 使用 SHA-384 的 HMAC
HS512: 使用 SHA-512 的 HMAC
RS256: 使用 SHA-256 的 RSASSA-PKCS-v1_5
RS384: 使用 SHA-384 的 RSASSA-PKCS-v1_5
RS512: 使用 SHA-512 的 RSASSA-PKCS-v1_5
PS256: 使用 SHA-256 和 MGF1 with SHA-256 的 RSASSA-PSS
PS384: 使用 SHA-384 和 MGF1 with SHA-384 的 RSASSA-PSS
PS512: 使用 SHA-512 和 MGF1 with SHA-512 的 RSASSA-PSS
ES256: 使用 P-256 和 SHA-256 的 ECDSA
ES384: 使用 P-384 和 SHA-384 的 ECDSA
ES512: 使用 P-521 和 SHA-512 的 ECDSA
```


## 使用 JWKS 端点验证 JWT

验证签名 JWT 的签名是授予用户访问权限的最后一步。当客户端发送带有 REST 请求的 JWT 时，OpenSearch 验证签名。签名在每个身份验证请求中都会被验证。

不是将用于验证的加密密钥存储在本地 `config.yml` 文件的 `authc` 部分，你可以指定一个 JSON Web Key Set（JWKS）端点从发行者服务器上的位置检索密钥。这种验证 JWT 的方法可以帮助简化公钥和证书的管理。

在 OpenSearch 中，这种验证方法使用 [OpenID Connect 身份验证域配置]({{site.url}}{{site.baseurl}}/security/authentication-backends/openid-connect/#configure-openid-connect-integration)。要指定 JWKS 端点，请将配置中的 `openid_connect_url` 设置替换为 `jwks_uri` 设置，并将 URL 添加到设置中作为其值。如下例所示：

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
      jwks_uri: https://keycloak.example.com:8080/auth/realms/master/.well-known/jwks-keys.json
  authentication_backend:
    type: noop
```

端点应由 JWT 发行者记录。你可以使用它来检索验证签名 JWT 所需的密钥。有关 JSON Web Key 的内容和格式的更多信息，请参阅 [JSON Web Key（JWK）格式](https://datatracker.ietf.org/doc/html/rfc7517#section-4)。


## 常见问题排查

本节详细介绍如何排查安全配置的常见问题。


### 验证正确的声明

确保 JWT 令牌包含正确的 `iat`（签发时间）、`nbf`（不早于）和 `exp`（过期）声明，所有这些声明 OpenSearch 都会自动验证。


### JWT URL 参数

当使用包含默认管理员角色 `all_access` 的 JWT URL 参数时（例如，`curl http://localhost:9200?jwtToken=<jwt-token>`），请求失败并抛出以下错误：

```json
{
   "error":{
      "root_cause":[
         {
            "type":"security_exception",
            "reason":"no permissions for [cluster:monitor/main] and User [name=admin, backend_roles=[all_access], requestedTenant=null]"
         }
      ],
      "type":"security_exception",
      "reason":"no permissions for [cluster:monitor/main] and User [name=admin, backend_roles=[all_access], requestedTenant=null]"
   },
   "status":403
}
```

要更正此问题，请确保角色 `all_access` 直接映射到内部用户而不是后端角色。为此，导航到**安全 > 角色 > all_access** 并选择**已映射用户**选项卡。选择**管理映射**并将"admin"添加到**用户**部分。

用户随后应出现在**已映射用户**选项卡上。


### OpenSearch Dashboards 配置

即使直接查询 OpenSearch 时 JWT URL 参数身份验证有效，但在用于访问 OpenSearch Dashboards 时却失败。

**解决方案：**确保 `opensearch_dashboards.yml` 配置文件中存在以下行：

```yml
opensearch_security.auth.type: "jwt"
opensearch_security.jwt.url_param: <your-param-name-here>
```
