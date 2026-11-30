---
title: SAML 故障排除
---

# SAML 故障排除

本页介绍使用 SAML 进行 OpenSearch Dashboards 身份验证时的故障排除步骤。

---

#### 目录
- TOC

---

## 检查 sp.entity_id {#check-spentityid}

大多数身份提供商（IdP）都允许你为不同的应用程序配置多种身份验证方式。例如，在 Okta 中，这些客户端称为"Applications（应用程序）"；在 Keycloak 中，它们称为"Clients（客户端）"。每个客户端都有自己的实体 ID。请确保配置的 `sp.entity_id` 与这些设置一致：

```yml
saml:
  ...
  http_authenticator:
    type: 'saml'
    challenge: true
    config:
      ...
      sp:
        entity_id: opensearch-dashboards-saml
```

## 检查 SAML 断言消费者服务 URL

登录成功后，你的 IdP 会使用 HTTP POST 将 SAML 响应发送到 OpenSearch Dashboards 的"断言消费者服务 URL（assertion consumer service URL，ACS）"。

OpenSearch Dashboards 安全插件提供的端点是：

```
/_opendistro/_security/saml/acs
```

请确保已在 IdP 中正确配置此端点。有些 IdP 还要求你将其发送请求的所有端点都添加到允许列表中。请确保 ACS 端点已列入其中。

OpenSearch Dashboards 同样要求你将此端点添加到允许列表中。请确保 `opensearch_dashboards.yml` 中包含以下条目：

```
server.xsrf.allowlist: [/_opendistro/_security/saml/acs]
```

## 对所有文档签名

有些 IdP 默认不对 SAML 文档签名。请确保 IdP 对所有文档进行签名。

#### Keycloak

![Keycloak 界面](/images/saml-keycloak-sign-documents.png)

## 角色设置

是否在 SAML 响应中包含用户角色取决于你的 IdP。例如，在 Keycloak 中，此设置位于客户端的 **Mappers** 部分；在 Okta 中，你需要设置组属性声明（group attribute statements）。请确保此项配置正确，并且 SAML 配置中的 `roles_key` 与 SAML 响应中的角色名称一致：

```yml
saml:
  ...
  http_authenticator:
    type: 'saml'
    challenge: true
    config:
      ...
      roles_key: Role
```

## 检查 SAML 响应

如果你不确定 IdP 的 SAML 响应包含哪些内容，以及用户名和角色放在什么位置，可以在 `log4j2.properties` 中启用调试模式：

```
logger.token.name = com.amazon.dlic.auth.http.saml.Token
logger.token.level = debug
```

此设置会将 SAML 响应输出到 OpenSearch 日志文件中，以便你检查和调试。将此日志记录器设置为 `debug` 会生成大量日志语句，因此我们不建议在生产环境中使用。

另一种检查 SAML 响应的方法是在登录 OpenSearch Dashboards 时监控网络流量。IdP 使用 HTTP POST 请求将 Base64 编码的 SAML 响应发送到：

```
/_opendistro/_security/saml/acs
```

检查此 POST 请求的载荷，并使用 [base64decode.org](https://www.base64decode.org/) 之类的工具对其进行解码。

## 检查角色映射

安全插件使用标准的角色映射，将用户或后端角色映射到一个或多个安全角色。

对于用户名，安全插件默认使用 SAML 响应中的 `NameID` 属性。对于某些 IdP，此属性包含的不是预期的用户名，而是某个内部用户 ID。请检查 SAML 响应的内容，找到你要用作用户名的元素，并通过设置 `subject_key` 进行配置：

```yml
saml:
  ...
  http_authenticator:
    type: 'saml'
    challenge: true
    config:
      ...
      subject_key: preferred_username
```

要检查 SAML 响应中是否包含正确的后端角色，请检查其内容，并设置正确的属性名称：

```yml
saml:
  ...
  http_authenticator:
    type: 'saml'
    challenge: true
    config:
      ...
      roles_key: Role
```

## 检查 JWT 令牌

安全插件会将 SAML 响应换成一个更轻量的 JSON Web 令牌（JWT）。JWT 中的用户名和后端角色最终会映射到安全插件中的角色。如果映射存在问题，你可以使用与[检查 SAML 响应](#inspect-the-saml-response)相同的设置来启用令牌调试模式。

此设置会将 JWT 输出到 OpenSearch 日志文件中，以便你使用 [JWT.io](https://jwt.io/) 之类的工具进行检查和调试。
