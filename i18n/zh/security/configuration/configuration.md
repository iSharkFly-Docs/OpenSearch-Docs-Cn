---
layout: default
title: 配置安全后端
parent: 配置
nav_order: 5
redirect_from:
 - /security-plugin/configuration/configuration/
---

# 配置安全后端

设置 Security 插件时的第一步之一是决定使用哪个身份验证后端。后端在身份验证中扮演的角色在[身份验证流程的步骤 2 和 3]({{site.url}}{{site.baseurl}}/security/authentication-backends/authc-index/#authentication-flow) 中有所介绍。该插件有一个内部用户数据库，但许多人更喜欢使用现有的身份验证后端，例如 LDAP 服务器，或两者的某种组合。

用于配置身份验证和授权后端的主要文件是 `config/opensearch-security/config.yml`。此文件定义了 Security 插件如何检索用户凭据、如何验证凭据以及在所选的身份验证和授权后端支持此功能时如何获取额外角色。本主题提供了配置文件及其设置安全性要求的基本概述。有关配置特定后端的信息，请参阅[身份验证后端]({{site.url}}{{site.baseurl}}/security/authentication-backends/authc-index/)。

`config.yml` 文件包含三个主要部分：

```yml
config:
  dynamic:
    http:
      ...
    authc:
      ...
    authz:
      ...
```

以下各节描述了 `config.yml` 文件各部分中的主要元素，并提供了其配置的基本示例。有关更详细的示例，请参阅 [GitHub 上的示例文件](https://github.com/opensearch-project/security/blob/main/config/config.yml)。


## HTTP

`http` 部分包含以下格式：

```yml
http:
  anonymous_auth_enabled: <true|false>
  xff: # 可选部分
    enabled: <true|false>
    internalProxies: <字符串> # 正则表达式模式
    remoteIpHeader: <字符串> # 要查找的头名称。通常为：x-forwarded-for
    proxiesHeader: <字符串>
    trustedProxies: <字符串> # 正则表达式模式
```

此配置中使用的设置在下表中描述。

| 设置 | 描述 |
| :--- |:---|
| `anonymous_auth_enabled` | 启用或禁用匿名身份验证。当为 `true` 时，HTTP 身份验证器会尝试在 HTTP 请求中查找用户凭据。如果找到凭据，则用户通过身份验证。如果未找到，则用户作为_匿名_用户进行身份验证。此用户的用户名为 `anonymous`，角色为 `anonymous_backendrole`。启用匿名身份验证时，所有定义的 HTTP 身份验证器都是非挑战式的。有关更多信息，请参阅[挑战设置]({{site.url}}{{site.baseurl}}/security/authentication-backends/basic-authc/#the-challenge-setting)。 |
| `xff` | 用于配置基于代理的身份验证。有关此后端的更多信息，请参阅[基于代理的身份验证]({{site.url}}{{site.baseurl}}/security/authentication-backends/proxy/)。 |

有关如何配置匿名身份验证的说明，请参阅[匿名身份验证]({{site.url}}{{site.baseurl}}/security/access-control/anonymous-authentication/)。
{: .important }

## 身份验证

`authc` 部分具有以下格式：

```yml
authc:
  <域名>:
    http_enabled: <true|false>
    transport_enabled: <true|false>
    order: <整数>
    http_authenticator:
      ...
    authentication_backend:
      ...
```

`authc` 部分中的条目称为*身份验证域*。它指定从何处获取用户凭据以及应该针对哪个后端验证这些凭据。

你可以使用多个身份验证域。每个身份验证域都有一个名称（例如 `basic_auth_internal`）、用于在 REST 和传输层上启用该域的设置以及一个 `order`。order 使得可以将身份验证域链接在一起。Security 插件按照你提供的顺序使用它们。如果用户成功通过一个域的身份验证，Security 插件将跳过其余的域。

通常在此部分配置中找到的设置包含在下表中。

| 设置 | 描述 |
| :--- | :--- |
| `http_enabled` | 在 REST 层启用或禁用身份验证。默认为 `true`（启用）。 |
| `transport_enabled` | 在传输层启用或禁用身份验证。默认为 `true`（启用）。 |
| `order` | 确定当配置了多个后端组合时，身份验证域接收身份验证请求的顺序。一旦身份验证成功，就不需要查询任何其余的域。其值是整数。 |

`http_authenticator` 定义指定 HTTP 层的身份验证方法。以下示例显示了用于定义 HTTP 身份验证器的语法：

```yml
http_authenticator:
  type: <类型>
  challenge: <true|false>
  config:
    ...
```

`http_authenticator` 的 `type` 设置接受以下值。有关每种身份验证选项的更多信息，请参阅[后续步骤](#后续步骤)中的身份验证后端链接。

| 值 | 描述 |
| :--- | :--- |
| `basic` | HTTP 基本身份验证。有关使用基本身份验证的更多信息，请参阅 HTTP 基本身份验证文档。 |
| `jwt` | JSON Web Token（JWT）身份验证。有关其他配置信息，请参阅 JSON Web Token 文档。 |
| `openid` | OpenID Connect 身份验证。有关其他配置信息，请参阅 OpenID Connect 文档。 |
| `saml` | SAML 身份验证。有关其他配置信息，请参阅 SAML 文档。 |
| `proxy`、`extended-proxy` | 基于代理的身份验证。`extended-proxy` 类型身份验证器允许你传递其他用户属性，以便与文档级安全性一起使用。有关其他配置信息，请参阅基于代理的身份验证文档。 |
| `clientcert` | 通过客户端 TLS 证书进行身份验证。此证书必须受节点信任库中的某个根证书颁发机构（CA）信任。有关其他配置信息，请参阅客户端证书身份验证文档。 |

设置 HTTP 身份验证器后，你必须指定要针对哪个后端系统验证用户：

```yml
authentication_backend:
  type: <类型>
  config:
    ...
```

下表显示了 `authentication_backend` 下 `type` 设置的可能值。

| 值 | 描述 |
| :--- | :--- |
| `noop` | 不针对任何后端系统执行进一步的身份验证。如果 HTTP 身份验证器已经完全验证了用户，例如 JWT 或客户端证书身份验证的情况，请使用 `noop`。 |
| `internal` | 使用 `internal_users.yml` 中定义的用户和角色进行身份验证。 |
| `ldap` | 针对 LDAP 服务器验证用户。此设置需要[其他 LDAP 特定配置设置]({{site.url}}{{site.baseurl}}/security/authentication-backends/ldap/)。 |


## 授权

`authz` 配置用于从 LDAP 实现中提取后端角色。在用户通过身份验证后，Security 插件可以选择从后端系统收集其他角色。授权配置具有以下格式：

```yml
authz:
  <名称>:
    http_enabled: <true|false>
    transport_enabled: <true|false>
    authorization_backend:
      type: <类型>
      config:
        ...
```

你可以在此部分定义多个条目，就像身份验证条目一样。但是，在这种情况下，执行顺序不相关，不使用 `order` 设置。

下表显示了 `authorization_backend` 下 `type` 设置的可能值。

| 值 | 描述 |
| :--- | :--- |
| `noop` | 完全跳过授权配置步骤。 |
| `ldap` | 从 LDAP 服务器获取其他角色。此设置需要[其他 LDAP 特定配置设置]({{site.url}}{{site.baseurl}}/security/authentication-backends/ldap/)。 |


## 后端配置示例

OpenSearch 发行版中包含的默认 `config/opensearch-security/config.yml` 文件包含许多配置示例。使用这些示例作为起点并根据你的需要进行自定义。


## 后续步骤

要了解如何配置身份验证后端，请参阅[身份验证后端]({{site.url}}{{site.baseurl}}/security/authentication-backends/)文档。或者，你可以使用以下主题列表中的链接查看特定后端的文档：

* [HTTP 基本身份验证]({{site.url}}{{site.baseurl}}/security/authentication-backends/basic-authc/)
* [JSON Web Token]({{site.url}}{{site.baseurl}}/security/authentication-backends/jwt/)
* [OpenID Connect]({{site.url}}{{site.baseurl}}/security/authentication-backends/openid-connect/)
* [SAML]({{site.url}}{{site.baseurl}}/security/authentication-backends/saml/)
* [Active Directory 和 LDAP]({{site.url}}{{site.baseurl}}/security/authentication-backends/ldap/)
* [基于代理的身份验证]({{site.url}}{{site.baseurl}}/security/authentication-backends/proxy/)
* [客户端证书身份验证]({{site.url}}{{site.baseurl}}/security/authentication-backends/client-auth/)
