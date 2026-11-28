---
layout: default
title: 身份验证后端
nav_order: 45
has_children: true
has_toc: false
redirect_from:
  - /security/authentication-backends/
  - /security-plugin/configuration/concepts/
---

# 身份验证后端

身份验证后端配置决定了你用于验证用户身份的方法以及用户传递凭据和登录 OpenSearch 的方式。在开始之前了解基本身份验证流程可以帮助你为所选后端的配置过程。请考虑以下描述中的高级事件序列，然后参考你选择与 OpenSearch 一起使用的身份验证类型的详细配置步骤。

## 身份验证流程

1. 为了识别想要访问集群的用户，Security 插件需要用户的凭据。

   这些凭据因你配置插件的方式而异。例如，如果你使用基本身份验证，凭据是用户名和密码。如果你使用 JSON Web Token，凭据（用户名和角色）存储在令牌本身中。如果你使用 TLS 证书，凭据是证书的可分辨名称（DN）。无论你使用哪种后端，这些凭据都包含在身份验证请求中。请注意，Security 插件在处理标准角色映射时不区分身份提供者。因此，来自两个不同身份提供者的两个同名用户之间只有后端角色不同。

2. Security 插件根据为身份验证提供者配置的后端验证请求。与 OpenSearch 一起使用的一些身份验证提供者示例包括基本身份验证（使用内部用户数据库）、LDAP/Active Directory、JSON Web Token、SAML 或其他身份验证协议。

   该插件支持在 `config/opensearch-security/config.yml` 中链接后端。如果存在多个后端，插件会按顺序尝试根据每个后端验证用户，直到一个成功。一个常见的用例是将 Security 插件的内部用户数据库与 LDAP/Active Directory 结合使用。

3. 后端验证用户凭据后，插件收集任何[后端角色]({{site.url}}{{site.baseurl}}/security/access-control/index/#concepts)。身份验证提供者决定检索这些角色的方式。例如，LDAP 根据其与 OpenSearch 中角色的映射从其目录服务中提取后端角色，而 SAML 将角色存储为属性。使用基本身份验证时，内部用户数据库引用 OpenSearch 中配置的角色映射。

4. 用户身份验证完成并检索到任何后端角色后，Security 插件使用角色映射将安全角色分配给用户。

   如果角色映射不包括用户（或用户的后端角色），用户将成功通过身份验证，但没有任何权限。

5. 用户现在可以执行由映射的安全角色定义的操作。例如，用户可能映射到 `kibana_user` 角色，因此有权访问 OpenSearch Dashboards。
