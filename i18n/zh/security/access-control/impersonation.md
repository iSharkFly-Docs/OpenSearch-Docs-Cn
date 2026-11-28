---
layout: default
title: 用户模拟
parent: 访问控制
nav_order: 100
redirect_from:
 - /security/access-control/impersonation/
 - /security-plugin/access-control/impersonation/
---

# 用户模拟

用户模拟允许具有特殊权限的用户以另一个用户的身份行事，而无需了解或访问被模拟用户的凭据。

模拟对于测试和故障排除，或允许系统服务安全地以用户身份行事非常有用。

模拟可以在 REST 接口或传输层发生。


## REST 接口

要允许一个用户模拟另一个用户，请将以下内容添加到 `opensearch.yml`：

```yml
plugins.security.authcz.rest_impersonation_user:
  <AUTHENTICATED_USER>:
    - <IMPERSONATED_USER_1>
    - <IMPERSONATED_USER_2>
```

被模拟用户字段支持通配符。将其设置为 `*` 允许 `AUTHENTICATED_USER` 模拟任何用户。


## 传输接口

类似地，添加以下内容以启用传输层模拟：

```yml
plugins.security.authcz.impersonation_dn:
  "CN=spock,OU=client,O=client,L=Test,C=DE":
    - worf
```


## 模拟用户

要模拟另一个用户，请向系统提交一个请求，HTTP 头 `opendistro_security_impersonate_as` 设置为要模拟的用户名。一个好的测试是向 `_plugins/_security/authinfo` URI 发出 GET 请求：

```bash
curl -XGET -u 'admin:<custom-admin-password>' -k -H "opendistro_security_impersonate_as: user_1" https://localhost:9200/_plugins/_security/authinfo?pretty
```
