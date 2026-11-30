---
title: OpenID Connect 故障排除
---

# OpenID Connect 故障排除

本页介绍在安全插件中使用 OpenID Connect 时的故障排除步骤。

---

#### 目录
- TOC

---

## 将日志级别设置为 debug

为帮助排查 OpenID Connect 问题，请在 OpenSearch 上将日志级别设置为 `debug`。在 `config/log4j2.properties` 中添加以下内容并重启节点：

```
logger.securityjwt.name = com.amazon.dlic.auth.http.jwt
logger.securityjwt.level = trace
```

此设置会将大量有用的信息输出到日志文件中。如果这些信息仍不够，你还可以将日志级别设置为 `trace`。

## "Failed when trying to obtain the endpoints from your IdP"

此错误表示安全插件无法访问你的身份提供商（IdP）的元数据端点。请在 `opensearch_dashboards.yml` 中检查以下设置：

```
plugins.security.openid.connect_url: "http://keycloak.example.com:8080/auth/realms/master/.well-known/openid-configuration"
```

如果此错误发生在 OpenSearch 上，请检查 `config.yml` 中的以下设置：

```yml
openid_auth_domain:
  enabled: true
  order: 1
  http_authenticator:
    type: "openid"
    ...
    config:
      openid_connect_url: http://keycloak.examplesss.com:8080/auth/realms/master/.well-known/openid-configuration
    ...
```

## "ValidationError: child 'opensearch_security' fails" {#validationerror-child-opensearchsecurity-fails}

这表示缺少一项或多项 OpenSearch Dashboards 配置设置。

请检查 `opensearch_dashboards.yml`，确保已设置以下最小配置：

```yml
plugins.security.openid.connect_url: "..."
plugins.security.openid.client_id: "..."
plugins.security.openid.client_secret: "..."
```

## "Authentication failed. Please provide a new token."

此错误可能由多种根本原因导致。

### 残留的 Cookie 或缓存的凭据

请删除浏览器中的所有缓存数据，或者在浏览器的隐私窗口中重试。

### 客户端密钥错误

要用访问令牌换取身份令牌，大多数 IdP 都要求你提供客户端密钥（client secret）。请检查 `opensearch_dashboards.yml` 中的客户端密钥是否与 IdP 配置中的客户端密钥一致：

```
plugins.security.openid.client_secret: "..."
```

### "Failed to get subject from JWT claims"

此错误记录在 OpenSearch 日志中，表示无法从 ID 令牌中提取用户名。请确保以下设置与你的 IdP 所签发 JWT 中的声明一致：

```
openid_auth_domain:
  enabled: true
  order: 1
  http_authenticator:
    type: "openid"
    ...
    config:
      subject_key: <subject key>
    ...
```

### "Failed to get roles from JWT claims with roles_key" {#failed-to-get-roles-from-jwt-claims-with-roleskey}

此错误表示你在 `config.yml` 中配置的角色键（roles key）在 IdP 签发的 JWT 中不存在。请确保以下设置与你的 IdP 所签发 JWT 中的声明一致：

```
openid_auth_domain:
  enabled: true
  order: 1
  http_authenticator:
    type: "openid"
    ...
    config:
      roles_key: <roles key>
    ...
```
