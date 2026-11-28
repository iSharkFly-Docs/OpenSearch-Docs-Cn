---
layout: default
title: 访问控制
nav_order: 75
has_children: true
has_toc: false
redirect_from:
  - /security-plugin/access-control/index/
---

# 访问控制

在你[配置 Security 插件]({{site.url}}{{site.baseurl}}/security/configuration/index/)使用自己的证书和首选身份验证后端后，你可以开始添加用户、创建角色并将角色映射到用户。

本文档部分涵盖了用户在成功身份验证后允许查看和执行的操作。


## 概念

术语 | 描述
:--- | :---
权限 | 单个操作，例如创建索引（如 `indices:admin/create`）。有关完整列表，请参阅[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)。
操作组 | 一组权限。例如，预定义的 `SEARCH` 操作组授权角色使用 `_search` 和 `_msearch` API。
角色 | 安全角色定义权限或操作组的范围：集群、索引、文档或字段。例如，名为 `delivery_analyst` 的角色可能没有集群权限，对所有匹配 `delivery-data-*` 模式的索引具有 `READ` 操作组权限，访问这些索引中的所有文档类型，并访问除 `delivery_driver_name` 之外的所有字段。
后端角色 | （可选）你指定*或*来自外部身份验证系统（例如，LDAP/Active Directory）的任意字符串。后端角色可以帮助简化角色映射过程。与其将角色映射到 100 个单独的用户，不如将角色映射到所有 100 个用户共享的单个后端角色。
用户 | 用户向 OpenSearch 集群发出请求。用户具有凭据（例如，用户名和密码）、零个或多个后端角色以及零个或多个自定义属性。
角色映射 | 用户在成功身份验证后承担角色。角色映射将角色映射到用户（或后端角色）。例如，`kibana_user`（角色）到 `jdoe`（用户）的映射意味着 John Doe 在身份验证后获得 `kibana_user` 的所有权限。同样，`all_access`（角色）到 `admin`（后端角色）的映射意味着任何具有 `admin` 后端角色的用户在身份验证后获得 `all_access` 的所有权限。你可以将每个角色映射到多个用户和/或后端角色。

Security 插件带有许多[预定义操作组]({{site.url}}{{site.baseurl}}/security/access-control/default-action-groups/)、角色、映射和用户。这些实体作为合理的默认值，是如何使用该插件的好例子。
