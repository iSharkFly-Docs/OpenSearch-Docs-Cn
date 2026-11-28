---
layout: default
title: 匿名身份验证
parent: 访问控制
nav_order: 145
---

# 匿名身份验证

Security 插件支持匿名身份验证，用户无需提供凭据即可访问集群。当你希望很多人能够使用一组通用权限访问你的集群时，这非常有用。

## 配置

要启用匿名身份验证，你需要修改集群的 `opensearch-security` 配置子目录中的 `config.yml` 文件。

在 `config.yml` 文件中，有一个 `http` 部分，其中包含 `anonymous_auth_enabled` 设置：

```yml
http:
  anonymous_auth_enabled: <true|false>
  ...
```

下表描述了 `anonymous_auth_enabled` 设置。有关更多信息，请参阅[配置]({{site.url}}{{site.baseurl}}/security/configuration/configuration/)文件概述。

| 设置 | 描述 |
| :--- |:---|
| `anonymous_auth_enabled` | 启用或禁用匿名身份验证。当你启用匿名身份验证时，所有定义的 HTTP 身份验证器都是非挑战式的。请参阅 [challenge 设置]({{site.url}}{{site.baseurl}}/security/authentication-backends/basic-authc/#the-challenge-setting)。 |

如果禁用匿名身份验证，你必须提供至少一个 `authc` 才能使 Security 插件成功初始化。
{: .important }

## 定义匿名身份验证权限

启用匿名身份验证后，你定义的 HTTP 身份验证器仍会尝试在 HTTP 请求中查找用户凭据。如果找到凭据，用户将被验证身份。如果未找到，用户将作为 `anonymous` 用户进行身份验证。

所有匿名用户的用户名为 `anonymous`，并且有一个名为 `anonymous_backendrole` 的角色。

你可以在 [roles.yml]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/) 文件中配置与 `opendistro_security_anonymous_backendrole` 关联的权限。

我们建议你定义的角色具有非常有限的权限。通常，匿名用户**永远不应**能够写入你的集群。
{: .important}

以下是 `anonymous_users_role` 的示例角色定义。你可以使用此示例作为在 `roles.yml` 文件中定义自己角色的参考：

```yaml
anonymous_users_role:
  reserved: false
  hidden: false
  cluster_permissions:
  - "OPENDISTRO_SECURITY_CLUSTER_COMPOSITE_OPS"
  index_permissions:
  - index_patterns:
    - "public_index_*"
    allowed_actions:
    - "read"
```
{% include copy.html %}

然后，在 `roles_mapping.yml` 文件中，你可以为这个新角色定义适当的映射：

```yaml
anonymous_users_role:
  reserved: false
  hidden: false
  backend_roles: ["opendistro_security_anonymous_backendrole"]
  hosts: []
```
{% include copy.html %}

请注意，该角色映射到 `opendistro_security_anonymous_backendrole`，这意味着所有具有匿名用户后端角色的用户都将拥有这些权限。

或者，你可以使用 REST API 或 OpenSearch Dashboards 完成这些步骤。
