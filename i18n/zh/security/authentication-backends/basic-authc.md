---
layout: default
title: HTTP 基本身份验证
parent: 身份验证后端
nav_order: 46
redirect_from:
---


# HTTP 基本身份验证

HTTP 基本身份验证提供了一个简单的挑战-响应过程，用于获取对 OpenSearch 及其资源的访问权限，提示你使用用户名和密码登录。你可以在配置的 `http_authenticator` 部分通过将 `type` 指定为 `basic` 来启用 HTTP 基本身份验证，如下例所示：

```yml
authc:
  basic_internal_auth_domain:
    description: "使用 HTTP basic 对内部用户数据库进行身份验证"
    http_enabled: true
    transport_enabled: true
    order: 1
    http_authenticator:
      type: basic
      challenge: true
    authentication_backend:
      type: internal
```

此外，你可以通过将 `internal` 指定为 `authentication_backend` 的类型来将内部用户数据库指定为身份验证后端。有关此后端的信息，请参阅[内部用户数据库](#内部用户数据库)。

一旦为 HTTP 身份验证器类型指定了 `basic` 并为身份验证后端类型指定了 `internal`，就不需要在 `config.yml` 中进行进一步配置，除非你计划将其他身份验证后端与 HTTP 基本身份验证一起使用。继续阅读以了解与此类设置相关的注意事项以及有关 `challenge` 设置的更多信息。


## challenge 设置

在大多数情况下，将 `challenge` 设置为 `true` 对于基本身份验证是合适的。此设置定义了当 HTTP 头中的 `Authorization` 字段未指定时 Security 插件的行为。默认情况下，此设置为 `true`。

当 `challenge` 设置为 `true` 时，Security 插件向客户端发送状态为 `UNAUTHORIZED`（401）的响应。如果客户端使用浏览器访问集群，这会触发身份验证对话框，提示用户输入用户名和密码。当 HTTP 基本身份验证是唯一使用的后端时，这是一种常见配置。

当 `challenge` 设置为 `false` 且请求中未指定 `Authorization` 头时，Security 插件不会向客户端发送 `WWW-Authenticate` 响应，身份验证失败。当你在配置的身份验证域中包含多个挑战式 `http_authenticator` 设置时，通常使用此配置。例如，当你计划同时使用基本身份验证和 SAML 时就是这种情况。有关此配置的示例和更完整的解释，请参阅 SAML 文档中的[运行多个身份验证域]({{site.url}}{{site.baseurl}}/security/authentication-backends/saml/#running-multiple-authentication-domains)。

当你定义多个 HTTP 身份验证器时，请确保首先排序非挑战式身份验证器——例如 `proxy` 和 `clientcert`——并将挑战式 HTTP 身份验证器排在最后。例如，在非挑战式 HTTP 基本身份验证后端与挑战式 SAML 后端配对的配置中，你可以在 HTTP basic `authc` 域中指定 `order: 0`，在 SAML 域中指定 `order: 1`。
{: .note }


## 内部用户数据库

使用 HTTP 基本身份验证时，内部用户数据库存储内部用户，包括他们的哈希密码和其他用户属性，例如角色。用户及其设置保存在 `internal_users.yml` 配置文件中。有关此文件的更多信息，请参阅安全配置文档中的 [internal_users.yml]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#internal_usersyml)。
